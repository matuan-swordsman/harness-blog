# 第 5 篇：TDD 门禁（机器怎么验证「你写了测试」）

> 系列导航：[总览](README.md) · [上一篇](part-04-lint.md) · [下一篇](part-06-harness-gate.md)
>
> **本篇起点**：第 4 篇结束时的仓库（28 个测试，lint 门禁可用）。
> **本篇终点**：`scripts/tdd-check.ps1` 能根据 `git status` 找出新增 / 修改的生产代码，
> 并断言它在 `tests/` 里有配对测试；新增文件没测试会被阻塞。
> **预计耗时**：30–40 分钟。

---

## 1. 先承认一个事实：时序无法验证

「先写测试，再写实现」是**时序**约束。机器看到最终代码时，无法知道你当初先写了哪一个文件。
所以 TDD 门禁不去验证时序，而是验证两条**事后不变量**：

1. 新增（A）/ 修改（M）的生产代码，在 `tests/` 里能找到配对测试；
2. （进阶）测试覆盖率不低于下限——本篇不做，属于第 7 篇的演进项。

这不能证明你真的「先红后绿」，但它能拦住最常见、也最危险的情况：
**Agent 写了一堆生产代码，一条测试都没有，然后声称完成了。**

### 1.1 配对判定：三级，够用且少误报

```
① tests/**/<源文件名>Tests.cs          —— 精确命名（TodoItem.cs -> TodoItemTests.cs）
② tests/**/<源文件名>*Tests.cs         —— 前缀命名（TodoItem.cs -> TodoItemStateTests.cs）
③ 任一测试文件里出现该源文件的类型名     —— 宽匹配兜底（如 HarnessLabDbContext）
```

优先级从窄到宽。第 ③ 级专门处理「一个源文件里有多个类型」「测试文件按场景命名」这类情况，
例如 `HarnessLabDbContext` 没有同名的 `HarnessLabDbContextTests.cs`，
但它出现在 `TodoRepositoryTests.cs` 里，也算配对。

### 1.2 什么算「生产代码」

- 路径以 `src/` 开头；
- 扩展名 `.cs`；
- 排除 `bin/`、`obj/`；
- 自动豁免生成代码：`*.g.cs`、`*.g.i.cs`、`AssemblyInfo.cs`、`GlobalUsings.cs`；
- 显式豁免：源文件里出现 `tdd-ignore` 注释（必须写理由）。

---

## 2. 创建 `scripts/tdd-check.ps1`

完整内容：

```powershell
<#
.SYNOPSIS
    TDD 门禁：新增 / 修改的生产代码必须配套测试。

.DESCRIPTION
    TDD 的"红-绿-重构"是工作流约束，机器无法验证"是否先写了测试"；
    机械上可验证的是"事后不变量"：新增(A)/修改(M) 的生产 *.cs 在 tests/ 是否有配对测试。
      - 新增文件(A) 无配对测试  -> 阻塞（exit 1）
      - 修改文件(M) 无配对测试  -> 默认 WARN，-Strict 时阻塞
      - 豁免：源文件含 'tdd-ignore' 注释；生成代码 / AssemblyInfo / GlobalUsings

    配对判定三级：① test/**/<名>Tests.cs 精确文件；② <名>*Tests.cs 前缀；③ 任一测试文件引用该类型名。

    注意：需要 HarnessLab 根目录是一个独立的 git 仓库（git init）；非仓库 / 嵌套在上级仓库时跳过并提示。

    用法：
        tdd-check.ps1          # 检查工作区改动
        tdd-check.ps1 -Strict  # 严格模式：修改未配测也阻塞
#>
[CmdletBinding()]
param(
    [string]$Root = '',
    [switch]$Strict
)

$ErrorActionPreference = 'Stop'
if (-not $Root) { $Root = Join-Path $PSScriptRoot '..' }
$Root = [System.IO.Path]::GetFullPath($Root)

function Test-ProductionPath {
    param([string]$Path)
    $p = $Path.Replace('/', '\')
    if ($p -notmatch '\.cs$') { return $false }
    if ($p -notmatch '^src\\') { return $false }
    if ($p -match '\\(bin|obj)\\' ) { return $false }
    return $true
}

function Get-SourceTypes {
    param([string]$FullPath)
    $content = Get-Content -LiteralPath $FullPath -Raw
    $names = [regex]::Matches($content,
        '(?m)^\s*(public|internal)\s+(sealed\s+|static\s+|abstract\s+|partial\s+|readonly\s+)*(class|record|struct|interface)\s+([A-Za-z_]\w*)') |
        ForEach-Object { $_.Groups[4].Value } | Select-Object -Unique
    if ($names.Count -eq 0) { return @([IO.Path]::GetFileNameWithoutExtension($FullPath)) }
    return @($names)
}

function Test-PairedTest {
    param([string]$TestRoot, [string]$FullPath, [string[]]$TypeNames)
    $baseName = [IO.Path]::GetFileNameWithoutExtension($FullPath)
    $allTestFiles = @(Get-ChildItem -Path $TestRoot -Recurse -Filter '*.cs' -ErrorAction SilentlyContinue)

    # ① 精确文件名：test/**/<baseName>Tests.cs
    if ($allTestFiles | Where-Object { $_.Name -eq "$baseName`Tests.cs" } | Select-Object -First 1) { return $true }

    # ② 前缀文件名：test/**/<baseName>*Tests.cs
    $escaped = [regex]::Escape($baseName)
    if ($allTestFiles | Where-Object { $_.Name -match "^$escaped.*Tests\.cs$" } | Select-Object -First 1) { return $true }

    # ③ 内容匹配：任一测试文件引用该类型名（宽匹配，降低误报）
    foreach ($type in $TypeNames) {
        foreach ($testFile in $allTestFiles) {
            if (Select-String -LiteralPath $testFile.FullName -Pattern "\b$([regex]::Escape($type))\b" -Quiet -ErrorAction SilentlyContinue) {
                return $true
            }
        }
    }
    return $false
}

# ---- git 检查：需要 HarnessLab 根目录本身是 git 仓库 ----
$git = Get-Command git -ErrorAction SilentlyContinue
if (-not $git) {
    Write-Host '[TDD] 未找到 git，跳过 TDD 配对检查。' -ForegroundColor Yellow
    exit 0
}

$ErrorActionPreference = 'Continue'
$topLevel = (& git -C $Root rev-parse --show-toplevel 2>$null) | Out-String
$topLevel = $topLevel.Trim()
$gitOk = ($LASTEXITCODE -eq 0 -and $topLevel)
$ErrorActionPreference = 'Stop'

if (-not $gitOk) {
    Write-Host '[TDD] HarnessLab 根目录不是 git 仓库，跳过配对检查（建议 git init 后纳入版本控制再启用）。' -ForegroundColor Yellow
    exit 0
}
if (([System.IO.Path]::GetFullPath($topLevel).TrimEnd('\')) -ne $Root.TrimEnd('\')) {
    Write-Host '[TDD] HarnessLab 位于上级 git 仓库内，配对检查需在 HarnessLab 根目录的独立仓库中运行；已跳过。' -ForegroundColor Yellow
    exit 0
}

# ---- 收集 git 改动（porcelain 覆盖未跟踪/新增/修改/重命名）----
$output = @(& git -C $Root status --porcelain=v1 --untracked-files=all 2>&1)
$diffs = [System.Collections.Generic.List[object]]::new()
foreach ($item in $output) {
    if ($item -is [System.Management.Automation.ErrorRecord]) { continue }
    $line = [string]$item
    if ([string]::IsNullOrWhiteSpace($line)) { continue }
    $x = $line.Substring(0, 1)
    $y = $line.Substring(1, 1)
    $path = $line.Substring(3).Trim()
    if (-not $path) { continue }
    if ($x -eq 'R' -or $x -eq 'C') {
        $arrow = $path.IndexOf(' -> ')
        if ($arrow -ge 0) { $path = $path.Substring($arrow + 4) }
    }
    $isNew = ($x -eq '?' -or $x -eq 'A')
    $isMod = (-not $isNew) -and ($x -eq 'M' -or $y -eq 'M' -or $y -ne ' ')
    if (-not $isNew -and -not $isMod) { continue }
    $diffs.Add([pscustomobject]@{ Status = if ($isNew) { 'A' } else { 'M' }; Path = $path })
}

$testRoot = Join-Path $Root 'tests'
if (-not (Test-Path $testRoot)) {
    Write-Host "[TDD] tests 目录不存在：$testRoot" -ForegroundColor Red
    exit 1
}

$violations = [System.Collections.Generic.List[string]]::new()
$warnings = [System.Collections.Generic.List[string]]::new()
$checked = 0

foreach ($d in $diffs) {
    $path = $d.Path
    if (-not (Test-ProductionPath -Path $path)) { continue }
    $fileName = [IO.Path]::GetFileName($path)

    # 自动豁免：生成代码 / 基础设施类文件。
    if ($fileName -match '\.(g|g\.i)\.cs$' -or $fileName -eq 'AssemblyInfo.cs' -or $fileName -eq 'GlobalUsings.cs') { continue }

    $fullPath = Join-Path $Root $path
    if (-not (Test-Path -LiteralPath $fullPath)) { continue } # 删除/重命名目标可能不存在

    # 显式豁免：源文件含 tdd-ignore 注释（必须注明理由）。
    if ((Get-Content -LiteralPath $fullPath -Raw) -match 'tdd-ignore') { continue }

    $typeNames = Get-SourceTypes -FullPath $fullPath
    $hasTest = Test-PairedTest -TestRoot $testRoot -FullPath $fullPath -TypeNames $typeNames
    $checked++

    if (-not $hasTest) {
        if ($d.Status -eq 'A') {
            $violations.Add("$path => 新增生产代码无配对测试（TDD：先写测试，再写实现）")
        }
        else {
            if ($Strict) {
                $violations.Add("$path => 修改的生产代码无配对测试（-Strict：要求补测）")
            }
            else {
                $warnings.Add("$path => 修改的生产代码无配对测试（建议补测；-Strict 时阻塞）")
            }
        }
    }
}

foreach ($w in $warnings) { Write-Host "  [WARN] $w" -ForegroundColor Yellow }
foreach ($v in $violations) { Write-Host "  [FAIL] $v" -ForegroundColor Red }

Write-Host ("[TDD] 工作区共 {0} 个改动，其中 {1} 个生产代码文件进入配对校验。" -f @($diffs).Count, $checked) -ForegroundColor Cyan

if ($violations.Count -gt 0) {
    Write-Host ''
    Write-Host 'TDD 工作流：红（先写失败测试）-> 绿（最小实现）-> 重构。' -ForegroundColor Yellow
    Write-Host '豁免：在源文件添加注释 "// tdd-ignore: <理由>"。' -ForegroundColor Yellow
    exit 1
}
Write-Host '[TDD] 通过：新增/修改代码均配套测试。' -ForegroundColor Green
exit 0
```

---

## 3. 在干净仓库上跑一次

先确认前面几篇的提交都在：

```bash
git status --porcelain
```

预期没有任何输出（工作区干净）。然后：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/tdd-check.ps1
```

预期：

```
[TDD] 工作区共 0 个改动，其中 0 个生产代码文件进入配对校验。
[TDD] 通过：新增/修改代码均配套测试。
```

这不是「门禁没用」，而是它只看**当前未提交的改动**。
TDD 门禁是给「正在改代码的人 / Agent」用的，不是给历史仓库做审计的。

---

## 4. 红-绿实验：新增生产代码必须带测试

### 4.1 制造违规

创建 `src/HarnessLab.Domain/Todos/TodoReminder.cs`：

```csharp
namespace HarnessLab.Domain.Todos;

public sealed class TodoReminder
{
    public string Message { get; } = "别忘了任务";
}
```

运行门禁：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/tdd-check.ps1
```

预期失败（退出码 1）：

```
  [FAIL] src/HarnessLab.Domain/Todos/TodoReminder.cs => 新增生产代码无配对测试（TDD：先写测试，再写实现）
[TDD] 工作区共 1 个改动，其中 1 个生产代码文件进入配对校验。

TDD 工作流：红（先写失败测试）-> 绿（最小实现）-> 重构。
豁免：在源文件添加注释 "// tdd-ignore: <理由>"。
```

### 4.2 补上配对测试

创建 `tests/HarnessLab.Domain.Tests/TodoReminderTests.cs`：

```csharp
using HarnessLab.Domain.Todos;

namespace HarnessLab.Domain.Tests;

public class TodoReminderTests
{
    [Fact]
    public void Message_IsNotEmpty()
    {
        var reminder = new TodoReminder();

        Assert.False(string.IsNullOrWhiteSpace(reminder.Message));
    }
}
```

再跑门禁：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/tdd-check.ps1
```

预期：

```
[TDD] 工作区共 2 个改动，其中 1 个生产代码文件进入配对校验。
[TDD] 通过：新增/修改代码均配套测试。
```

顺手确认测试真的能跑：

```bash
dotnet test tests/HarnessLab.Domain.Tests
```

### 4.3 清理实验现场

删除这两个实验文件（它们不代表真实需求）：

```powershell
Remove-Item src/HarnessLab.Domain/Todos/TodoReminder.cs
Remove-Item tests/HarnessLab.Domain.Tests/TodoReminderTests.cs
```

再跑一次门禁，应恢复到「0 个改动，通过」。

---

## 5. 显式豁免：`tdd-ignore`

有些文件确实不需要单元测试，例如纯常量表、纯注册代码、生成的映射表。
这时不要「假装没看见」，而要**显式豁免并说明理由**：

```csharp
namespace HarnessLab.Domain.Todos;

// tdd-ignore: 纯常量表，由 WebApi 集成测试覆盖
public static class TodoMessages
{
    public const string EmptyTitle = "标题不能为空";
}
```

创建后运行门禁 → 通过（该文件被跳过）。
实验完删除它，并在真实项目里把这类豁免同步登记到 `docs/TECH_DEBT.md`。

> 为什么要求写理由：豁免是**可审计的纪律**，不是后门。
> 半年后有人问「这个文件为什么没测试」，答案应该在代码里，而不是在某个人的记忆里。

---

## 6. 为什么「新增阻塞、修改只警告」

| 变更            | 默认 | `-Strict` | 理由                                          |
| --------------- | ---- | --------- | --------------------------------------------- |
| 新增（A）无测试 | 阻塞 | 阻塞      | 新代码没有任何借口不配测试                    |
| 修改（M）无测试 | 警告 | 阻塞      | 可能只是改注释 / 重命名；一刀切会制造大量噪音 |

`-Strict` 的意义是「在更严格的环境里提高标准」，适合在提交前或 CI 中显式开启。
第 6 篇会把它接进一键门禁：`harness.ps1 -Strict` 会把严格模式继续传给 `tdd-check.ps1`。

---

## 7. 两个必须知道的边界

### 7.1 它只在独立 git 仓库里工作

脚本会先执行 `git rev-parse --show-toplevel`，然后比较仓库根与 `HarnessLab` 目录：

- 不是 git 仓库 → 提示并跳过（退出码 0）；
- 是父仓库的子目录 → 提示并跳过（退出码 0）。

这是刻意的：在子目录里，`git status` 会混入父仓库的改动，配对判断会失真。
所以第 1 篇就要求 `HarnessLab` 自己 `git init`。

### 7.2 它在 CI 里「看不见」改动

CI 的 flow 是 `checkout → 工作区干净 → 跑脚本`。
此时 `git status` 为空，脚本会打印「0 个改动」并通过——**它不会拦截任何东西**。

所以：

- 本门禁的有效作用域是**本地 / Agent 的改码循环**；
- CI 的兜底职责交给 build / test / lint / check-docs（第 6 篇）；
- 若确实想让 CI 也拦截，需要把对比基准从「工作区」换成「相对目标分支的 diff」
  （例如 `git diff --name-status origin/main...HEAD`），这是一个值得做的练习，
  但要先想清楚合并基准、重命名、submodule 等边界，本篇不展开。

---

## 8. 验收清单

- [ ] `scripts/tdd-check.ps1` 已创建
- [ ] 干净仓库下输出「0 个改动，通过」
- [ ] 新增 `TodoReminder.cs` 时变红，提示「新增生产代码无配对测试」
- [ ] 补 `TodoReminderTests.cs` 后变绿
- [ ] `tdd-ignore` 文件被跳过；你能说清它和「静默忽略」的区别
- [ ] 能解释：为什么这个门禁在 CI 里默认不构成有效拦截

---

## 9. 提交

```bash
git add -A
git commit -m "feat: add TDD pairing gate for production changes"
```

下一篇是编排层：把 build / test / TDD / lint / docs（以及 format / security）串成一条
`harness.ps1`，让「改码 → 一条命令 → 全绿或拿到修复指引」成为默认工作流。
