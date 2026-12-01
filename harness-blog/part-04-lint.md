# 第 4 篇：把「坏味道」变成红灯（lint + 基线）

> 系列导航：[总览](README.md) · [上一篇](part-03-architecture-tests.md) · [下一篇](part-05-tdd.md)
>
> **本篇起点**：第 3 篇结束时的仓库（28 个测试，依赖矩阵已被锁死）。
> **本篇终点**：`scripts/lint.ps1` 能扫描 `src/` 下的禁止模式，报错自带 Fix 指引；
> 存量违规走基线，只拦「新增」；规则本身有自测。
> **预计耗时**：30–40 分钟。

---

## 1. 为什么需要 lint：文档是承诺，脚本是执法

第 2 篇我们写了 `docs/CODING_STANDARDS.md`，里面列了「禁止 `Console.WriteLine`」这类条目。
但写了文档不等于会被遵守——Agent 不读，或者读了也会忘。

lint 的思路非常朴素：

```
规则 = (名称, 正则, Fix 指引)
        │
        ├─ 扫 src/**/*.cs 的每一行
        ├─ 命中且不在基线里 → 报错（退出码 1）
        └─ 报错必须包含「怎么修」
```

本篇落地的 5 条规则：

| 规则                      | 正则要点                                   | Fix 指引                                  |
| ------------------------- | ------------------------------------------ | ----------------------------------------- |
| `Console/Debug.WriteLine` | 行首调用 `Console.Write*` / `Debug.Write*` | 用 `ILogger<T>`                           |
| `Thread.Sleep`            | 任意位置 `Thread.Sleep(`                   | 用 `Task.Delay(..., ct)`                  |
| `new HttpClient()`        | 任意位置 `new HttpClient(`                 | 注入 `IHttpClientFactory`                 |
| `async void`              | 单词边界 `async void`                      | 用 `async Task`（事件处理器除外）         |
| `#region/#endregion`      | 行首区域指令                               | 拆分为独立类 / 文件（**删除标记不算修**） |

两个关键设计：

1. **每条都带 `Fix`**：Agent 看到
   `[N] src/.../X.cs:12 new HttpClient() => inject IHttpClientFactory`，就能直接照做；
2. **只扫描 `src/`**：测试里出现 `Thread.Sleep(100)` 这种「样例行」不该算违规。

---

## 2. 创建 `scripts/lint.ps1`

完整内容：

```powershell
<#
.SYNOPSIS
    HarnessLab 轻量规范扫描（lint）—— 把 docs/CODING_STANDARDS.md 的禁止项变成可执行规则。

.DESCRIPTION
    用法：
        lint.ps1                 # 扫描 src 下的禁止模式（新增违规才阻塞）
        lint.ps1 -SelfTest       # 规则自测（反向校验：规范禁止项都必须有 lint 规则）
        lint.ps1 -UpdateBaseline # 用当前违规重写基线文件

    基线机制：存量违规记入 scripts/lint-baseline.txt（= 已知技术债），
    门禁只对"不在基线中的新增违规"返回失败——避免历史债阻塞新代码（小步偿还原则）。

    每条报错自带 Fix 指引（指向 docs/CODING_STANDARDS.md），Agent 据此自我修复。
    退出码：0 = 通过；1 = 发现新增违规（或自测失败）。
#>
[CmdletBinding()]
param(
    # 注意：PS 5.1 下 $PSScriptRoot 在 param 默认值求值时为空，故默认留空、在函数体解析。
    [string]$Root = '',
    [switch]$SelfTest,
    [switch]$UpdateBaseline
)

$ErrorActionPreference = 'Stop'
if (-not $Root) { $Root = Join-Path $PSScriptRoot '..' }
$Root = [System.IO.Path]::GetFullPath($Root)

# 生产代码目录（仅扫描 src；bin/obj 排除）。
$SourceDirs = @((Join-Path $Root 'src'))

# ---- 规则表（扫描 + 自测共用同一真源）----
$Rules = @(
    @{ Name = 'Console/Debug.WriteLine'; Pattern = '^\s*(Console|Debug)\.Write(Line|)\s*\('; Fix = 'use ILogger<T>' }
    @{ Name = 'Thread.Sleep';            Pattern = 'Thread\.Sleep\s*\(';                    Fix = 'use Task.Delay(..., ct)' }
    @{ Name = 'new HttpClient()';        Pattern = 'new\s+HttpClient\s*\(';                 Fix = 'inject IHttpClientFactory' }
    @{ Name = 'async void';              Pattern = '\basync\s+void\b';                      Fix = 'use async Task (event handlers excepted)' }
    @{ Name = '#region/#endregion';      Pattern = '^\s*#region|^\s*#endregion';             Fix = 'split into separate classes/files' }
)

function Test-RuleOnLine {
    param([string]$Line, [hashtable]$Rule)
    return ($Line -match $Rule['Pattern'])
}

function Scan-Sources {
    $violations = [System.Collections.Generic.List[object]]::new()
    $files = Get-ChildItem -Path $SourceDirs -Recurse -Filter '*.cs' -ErrorAction SilentlyContinue |
        Where-Object { $_.FullName.Replace('\', '/') -notmatch '/(bin|obj)/' }

    foreach ($file in $files) {
        $relFile = $file.FullName.Substring($Root.Length).TrimStart('\', '/').Replace('\', '/')
        $suppressNext = $false
        $lineNo = 0
        foreach ($line in (Get-Content -LiteralPath $file.FullName)) {
            $lineNo++
            # 'lint-ignore' 注释抑制"下一条非注释代码行"。
            if ($line -match 'lint-ignore') { $suppressNext = $true; continue }
            if ($line -match '^\s*(//|///|/\*|\*)') { continue }
            if ($suppressNext) { $suppressNext = $false; continue }
            foreach ($rule in $Rules) {
                if (Test-RuleOnLine -Line $line -Rule $rule) {
                    $violations.Add([pscustomobject]@{
                        File = $relFile
                        Line = $lineNo
                        Rule = $rule['Name']
                        Fix  = $rule['Fix']
                    })
                }
            }
        }
    }
    return $violations
}

# ---- 基线文件 ----
$BaselineFile = Join-Path $PSScriptRoot 'lint-baseline.txt'

function Get-BaselineKeys {
    $set = [System.Collections.Generic.HashSet[string]]::new([System.StringComparer]::OrdinalIgnoreCase)
    if (-not (Test-Path -LiteralPath $BaselineFile)) { return $set }
    $text = [System.IO.File]::ReadAllText($BaselineFile, [System.Text.Encoding]::UTF8)
    foreach ($line in ($text -split "`r?`n")) {
        $t = $line.Trim()
        if ($t -eq '' -or $t.StartsWith('#')) { continue }
        [void]$set.Add($t)
    }
    return $set
}

function Get-ViolationKey {
    param([object]$V)
    return ("{0}:{1}:{2}" -f $V.File, $V.Line, $V.Rule)
}

# ---- 反向一致性：CODING_STANDARDS 禁止项必须被 lint 规则覆盖（防"规范加项、规则漏加"）----
$StandardsCoverage = @('WriteLine', 'Thread.Sleep', 'HttpClient', 'async void', '#region')

function Invoke-SelfTest {
    $failures = [System.Collections.Generic.List[string]]::new()

    foreach ($keyword in $StandardsCoverage) {
        $covered = $Rules | Where-Object { $_.Name.Contains($keyword) } | Select-Object -First 1
        if ($null -eq $covered) {
            $failures.Add("CODING_STANDARDS 禁止项 '$keyword' 在 lint 规则中无对应规则")
        }
    }

    $cases = @(
        @{ Rule = 'Console/Debug.WriteLine'; Line = '        Console.WriteLine("hi");';            Expected = $true }
        @{ Rule = 'Console/Debug.WriteLine'; Line = '        logger.LogInformation("hi");';        Expected = $false }
        @{ Rule = 'Thread.Sleep';            Line = '        Thread.Sleep(100);';                  Expected = $true }
        @{ Rule = 'Thread.Sleep';            Line = '        await Task.Delay(100, ct);';          Expected = $false }
        @{ Rule = 'new HttpClient()';        Line = '        var c = new HttpClient();';           Expected = $true }
        @{ Rule = 'new HttpClient()';        Line = '        var c = factory.CreateClient();';     Expected = $false }
        @{ Rule = 'async void';              Line = '        private async void Load();';          Expected = $true }
        @{ Rule = '#region/#endregion';      Line = '    #region Foo';                             Expected = $true }
        @{ Rule = '#region/#endregion';      Line = '    // plain comment';                        Expected = $false }
    )

    foreach ($tc in $cases) {
        $rule = $Rules | Where-Object { $_.Name -eq $tc.Rule } | Select-Object -First 1
        $actual = Test-RuleOnLine -Line $tc.Line -Rule $rule
        if ($actual -ne $tc.Expected) {
            $failures.Add("rule '$($tc.Rule)' on line '$($tc.Line)' expected=$($tc.Expected) got=$actual")
        }
    }

    if ($failures.Count -eq 0) {
        Write-Host "Self-test OK: $($cases.Count) rule assertions passed." -ForegroundColor Green
        exit 0
    }
    Write-Host "$($failures.Count) self-test failure(s):" -ForegroundColor Red
    $failures | ForEach-Object { Write-Host "  - $_" }
    exit 1
}

if ($SelfTest) { Invoke-SelfTest }

$violations = @(Scan-Sources)

if ($UpdateBaseline) {
    $keys = $violations | ForEach-Object { Get-ViolationKey -V $_ } | Sort-Object -Unique
    $content = "# lint baseline - 存量规范违规登记（由 scripts/lint.ps1 -UpdateBaseline 自动生成）`r`n# 格式：文件名:行号:规则名。门禁只拦截不在基线中的新增违规；存量违规为已知债务。`r`n"
    $content += ($keys -join "`r`n")
    if ($keys.Count -gt 0) { $content += "`r`n" }
    [System.IO.File]::WriteAllText($BaselineFile, $content, (New-Object System.Text.UTF8Encoding($true)))
    Write-Host "Baseline updated: $($keys.Count) known violation(s) recorded in lint-baseline.txt" -ForegroundColor Green
    exit 0
}

if ($violations.Count -eq 0) {
    Write-Host 'OK: no violations found.' -ForegroundColor Green
    exit 0
}

$baseline = Get-BaselineKeys
$newViolations = @($violations | Where-Object { -not $baseline.Contains((Get-ViolationKey -V $_)) })
$known = $violations.Count - $newViolations.Count

Write-Host ("{0} violation(s) found（存量/基线 {1}，新增 {2}）:" -f $violations.Count, $known, $newViolations.Count) -ForegroundColor Cyan
foreach ($v in $violations) {
    $tag = if ($baseline.Contains((Get-ViolationKey -V $v))) { 'K' } else { 'N' }
    if ($tag -eq 'N') {
        Write-Host ("  [{0}] {1}:{2} {3} => {4}" -f $tag, $v.File, $v.Line, $v.Rule, $v.Fix) -ForegroundColor Red
    }
    else {
        Write-Host ("  [{0}] {1}:{2} {3}" -f $tag, $v.File, $v.Line, $v.Rule) -ForegroundColor DarkGray
    }
}

if ($newViolations.Count -gt 0) {
    Write-Host ''
    Write-Host ("STRICT: {0} 条新增违规（不在基线中）—— 必须修复后才能进入 Review；修复指引见 docs/CODING_STANDARDS.md。" -f $newViolations.Count) -ForegroundColor Red
    exit 1
}

Write-Host ''
Write-Host ("OK: 无新增违规（存量 {0} 条为已知债务，随改动逐步清零）。" -f $known) -ForegroundColor Green
exit 0
```

再创建基线文件 `scripts/lint-baseline.txt`：

```text
# lint baseline - 存量规范违规登记（由 scripts/lint.ps1 -UpdateBaseline 自动生成）
# 格式：文件名:行号:规则名。门禁只拦截不在基线中的新增违规；存量违规为已知债务。
```

---

## 3. 先跑自测，再跑扫描

### 3.1 规则自测

```powershell
powershell -ExecutionPolicy Bypass -File scripts/lint.ps1 -SelfTest
```

预期：

```
Self-test OK: 9 rule assertions passed.
```

自测做两件事：

1. **正反样例**：每条规则至少有一个「应命中」和一个「不应命中」的行；
2. **反向覆盖校验**：`$StandardsCoverage` 里的每个禁止项，都必须能在 `$Rules` 里找到对应规则。

> 诚实说明：`$StandardsCoverage` 是手工维护的关键词列表，并不会去解析 Markdown。
> 它的作用是「当你新增一条规范禁止项、却忘了补规则时，自测会失败」。
> 想让脚本自动读 `CODING_STANDARDS.md`，属于第 7 篇的演进方向。

### 3.2 扫描现有代码

```powershell
powershell -ExecutionPolicy Bypass -File scripts/lint.ps1
```

预期：

```
OK: no violations found.
```

---

## 4. 红-绿实验一：新增违规必须变红

创建 `src/HarnessLab.Domain/Todos/LegacyHelper.cs`（故意的反面教材）：

```csharp
using System;
using System.Threading;

namespace HarnessLab.Domain.Todos;

// 实验用：故意引入两条规范违规（本篇结束后删除）
public static class LegacyHelper
{
    public static void Wait()
    {
        Console.WriteLine("waiting");
        Thread.Sleep(100);
    }
}
```

运行：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/lint.ps1
```

预期失败（退出码 1，行号以你的文件为准）：

```
2 violation(s) found（存量/基线 0，新增 2）:
  [N] src/HarnessLab.Domain/Todos/LegacyHelper.cs:11 Console/Debug.WriteLine => use ILogger<T>
  [N] src/HarnessLab.Domain/Todos/LegacyHelper.cs:12 Thread.Sleep => use Task.Delay(..., ct)

STRICT: 2 条新增违规（不在基线中）—— 必须修复后才能进入 Review；修复指引见 docs/CODING_STANDARDS.md。
```

这就是给 Agent 的反馈形态：**位置 + 规则 + 怎么修**。
它不需要理解整篇规范，也不需要问人「我该改成什么」。

---

## 5. 红-绿实验二：基线只装「存量」，不装「新增」

假设你接手一个历史仓库，一上来就有 200 条违规。如果 lint 直接全量阻塞，团队第二天就会绕过它。
基线机制解决的是「**第一天就能用**」的问题：把存量登记为已知债务，只拦新增。

用刚才的 `LegacyHelper.cs` 演示：

```powershell
# 1) 把当前 2 条违规写入基线
powershell -ExecutionPolicy Bypass -File scripts/lint.ps1 -UpdateBaseline
# 预期：Baseline updated: 2 known violation(s) recorded in lint-baseline.txt

# 2) 再扫描
powershell -ExecutionPolicy Bypass -File scripts/lint.ps1
# 预期：2 violation(s) found（存量/基线 2，新增 0）
#       ...
#       OK: 无新增违规（存量 2 条为已知债务，随改动逐步清零）。
```

现在「存量不阻塞、新增阻塞」已经生效。你可以验证一下：

- 在 `LegacyHelper.cs` 里再加一条 `Console.WriteLine("second")`，扫描会报新增 1 条并失败；
- 把它删掉，恢复到基线状态，又变绿。

**清理实验现场：**

1. 删除 `src/HarnessLab.Domain/Todos/LegacyHelper.cs`；
2. 重新生成基线（此时应为 0 条）：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/lint.ps1 -UpdateBaseline
powershell -ExecutionPolicy Bypass -File scripts/lint.ps1
```

预期分别输出 `Baseline updated: 0 known violation(s)` 和 `OK: no violations found.`。

> 基线的边界：它只应该装「接入 lint 之前就存在的违规」。
> 新增违规必须修复，或用 `// lint-ignore` 显式豁免并说明理由。
> 把新违规塞进基线，等于把门禁改成了摆设——第 7 篇会把这条列为头号坑。

---

## 6. 规则怎么写才「可修」

以 `#region` 为例。它的 Fix 是「拆分为独立类 / 文件」，不是「删除标记」。
如果有人为了变绿，直接把 `#region` 和 `#endregion` 两行删掉，代码结构问题原封不动——
门禁绿了，债还在。

所以规则设计有三条经验：

1. **Fix 必须是「改变结构」的动作**，不是「让正则不命中」的动作；
2. **报错要能直接执行**：`use ILogger<T>` 比 `bad logging practice` 有用；
3. **只扫生产代码**：测试里的样例字符串、脚本里的示例，不该触发规则。

`lint-ignore` 的用法（确实需要豁免时）：

```csharp
// lint-ignore: 启动横幅必须在控制台输出，日志系统此时尚未初始化
Console.WriteLine("HarnessLab starting...");
```

它是「下一条非注释代码行」的豁免，且要求写明理由。**禁止静默跳过。**

---

## 7. 验收清单

- [ ] `scripts/lint.ps1` 与 `scripts/lint-baseline.txt` 已创建
- [ ] `-SelfTest` 输出 `Self-test OK: 9 rule assertions passed.`
- [ ] 正常扫描输出 `OK: no violations found.`
- [ ] 新增 `LegacyHelper.cs` 时变红，报错包含文件、行号、规则、Fix
- [ ] `-UpdateBaseline` 后存量变 `[K]`、门禁通过；删除实验文件并重建基线后恢复零违规
- [ ] 能解释：为什么 lint 只扫 `src/`，不扫 `tests/`

---

## 8. 提交

```bash
git add -A
git commit -m "feat: add lint gate with fix hints and baseline"
```

下一篇：TDD 门禁。lint 管「代码写得像不像样」，下一篇管「**有没有配套测试**」——
这是机器在无法验证「先写测试」时序的情况下，能验证的最接近的事后不变量。
