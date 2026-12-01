# 第 6 篇：一条命令决定「能不能合并」（harness.ps1 + CI）

> 系列导航：[总览](README.md) · [上一篇](part-05-tdd.md) · [下一篇](part-07-review-entropy.md)
>
> **本篇起点**：第 5 篇结束时的仓库（build / test / 架构 / lint / TDD / docs 各自可跑）。
> **本篇终点**：`scripts/harness.ps1` 一条命令串联全部门禁；`-Stage all` 覆盖格式与依赖扫描；
> 仓库带一份 GitHub Actions 配置；`AGENTS.md` 与 `docs/harness.md` 同步为一键门禁的真源。
> **预计耗时**：30–45 分钟。

---

## 1. 编排层：不重复实现规则

到这里你已经有四个门禁脚本 / 测试：

```
dotnet build / test
tests/HarnessLab.Architecture.Tests
scripts/lint.ps1
scripts/tdd-check.ps1
scripts/check-docs.ps1
```

人（尤其是 Agent）不应该记五条命令，更不应该「挑着跑」。
`harness.ps1` 的角色是**按阶段串联并聚合退出码**，规则逻辑仍然只在各自脚本里：

| 阶段            | 内容                                                                               | 阻塞性                          |
| --------------- | ---------------------------------------------------------------------------------- | ------------------------------- |
| `quick`（默认） | restore → build → test（TRX 输出到 `test-results/`）→ TDD 门禁 → lint → check-docs | 阻塞                            |
| `format`        | `dotnet format --verify-no-changes`                                                | 阻塞（显式运行该阶段时）        |
| `security`      | `dotnet list package --vulnerable/--deprecated`（含传递依赖）                      | 本地默认 WARN；`-Strict` 时阻塞 |
| `all`           | quick + format + security                                                          | —                               |

```powershell
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1                   # quick
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1 -Stage all        # 提交前
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1 -Stage all -Strict # 严格模式
```

---

## 2. 创建 `scripts/harness.ps1`

完整内容：

```powershell
<#
.SYNOPSIS
    HarnessLab 质量门（Harness Gate）—— Agent 与人工共用的自动化验证入口。

.DESCRIPTION
    Agent 修改代码后必须执行本脚本并全部通过，才允许进入 Review 环节：
        harness.ps1                            # quick（默认）：restore -> build -> test -> TDD门禁 -> lint -> check-docs
        harness.ps1 -Stage format              # 格式检查（dotnet format --verify-no-changes）
        harness.ps1 -Stage security            # 依赖漏洞/弃用扫描
        harness.ps1 -Stage all                 # quick + format + security
        harness.ps1 -Stage all -Strict         # 严格模式：环境性失败（漏洞库不可达等）也阻塞，并传给 TDD 门禁

    本脚本是各验证脚本的编排层：不重复实现规则逻辑，只负责按阶段串联并聚合退出码。
    测试结果以 TRX 输出到 test-results/（不入库），供 Agent 解析失败用例迭代修复。

    退出码：0 = 全部通过；1 = 存在失败（Blocker）。
#>
[CmdletBinding()]
param(
    [Parameter(Position = 0)]
    [ValidateSet('quick', 'format', 'security', 'all')]
    [string]$Stage = 'quick',

    # 严格模式：security 阶段的环境性失败视为 Blocker；并把 -Strict 继续传给 TDD 门禁
    [switch]$Strict
)

$ErrorActionPreference = 'Stop'
$repoRoot = Split-Path -Parent $PSScriptRoot
$solution = Join-Path $repoRoot 'HarnessLab.sln'
$testResultsDir = Join-Path $repoRoot 'test-results'
$scriptsDir = $PSScriptRoot

$script:Failures = [System.Collections.Generic.List[string]]::new()
$script:Warnings = [System.Collections.Generic.List[string]]::new()
$script:Steps = [System.Collections.Generic.List[object]]::new()

function Invoke-Step {
    param(
        [string]$Name,
        [scriptblock]$Body,
        [ValidateSet('Pass', 'Fail', 'Warn')]
        [string]$OutcomeIfThrows = 'Fail'
    )
    Write-Host ''
    Write-Host "==> $Name" -ForegroundColor Cyan
    try {
        & $Body
        $script:Steps.Add([pscustomobject]@{ Name = $Name; Outcome = 'Pass' })
        Write-Host "[PASS] $Name" -ForegroundColor Green
    }
    catch {
        $script:Steps.Add([pscustomobject]@{ Name = $Name; Outcome = $OutcomeIfThrows })
        $detail = $_.Exception.Message
        if ($OutcomeIfThrows -eq 'Warn') {
            $script:Warnings.Add($Name)
            Write-Host "[WARN] $Name（环境性失败，不阻塞）：$detail" -ForegroundColor Yellow
        }
        else {
            $script:Failures.Add($Name)
            Write-Host "[FAIL] $Name" -ForegroundColor Red
            if ($detail) { Write-Host $detail -ForegroundColor DarkRed }
        }
    }
}

function Invoke-External {
    # 运行外部命令并按 $LASTEXITCODE 判失败；stdout/stderr 原样透出（供 Agent 解析）。
    param([scriptblock]$Body)
    & $Body
    if ($LASTEXITCODE -ne 0) { throw "命令失败（exit $LASTEXITCODE）：$($Body.ToString())" }
}

$runQuick = ($Stage -eq 'quick' -or $Stage -eq 'all')
$runFormat = ($Stage -eq 'format' -or $Stage -eq 'all')
$runSecurity = ($Stage -eq 'security' -or $Stage -eq 'all')

if ($runQuick) {
    Invoke-Step '还原依赖（restore）' {
        Invoke-External { dotnet restore $solution --nologo -v q }
    }

    Invoke-Step '编译全部工程（build Debug）' {
        Invoke-External { dotnet build $solution -c Debug --no-restore --nologo -v q }
    }

    Invoke-Step '全部测试（test，TRX -> test-results/）' {
        if (Test-Path $testResultsDir) { Remove-Item $testResultsDir -Recurse -Force }
        dotnet test $solution -c Debug --no-build --nologo `
            --logger "trx;LogFileNamePrefix=harness" `
            --results-directory $testResultsDir
        if ($LASTEXITCODE -ne 0) {
            # 只打印失败用例的摘要（用例名 + 断言消息），不 dump 整个 TRX，省 token 且聚焦根因。
            $summary = [System.Collections.Generic.List[string]]::new()
            Get-ChildItem $testResultsDir -Filter *.trx -ErrorAction SilentlyContinue | ForEach-Object {
                [xml]$xml = Get-Content -LiteralPath $_.FullName
                $ns = New-Object System.Xml.XmlNamespaceManager($xml.NameTable)
                $ns.AddNamespace('x', 'http://microsoft.com/schemas/VisualStudio/TeamTest/2010')
                foreach ($r in $xml.SelectNodes('//x:UnitTestResult[@outcome="Failed"]', $ns)) {
                    $node = $r.SelectSingleNode('x:Output/x:ErrorInfo/x:Message', $ns)
                    $message = if ($node) { $node.InnerText.Trim() } else { '（无断言消息，见 TRX）' }
                    if ($message.Length -gt 500) { $message = $message.Substring(0, 500) + '…' }
                    $summary.Add("  FAIL  $($r.testName)  ::  $message")
                }
            }
            throw ("测试失败（exit {0}）。失败用例摘要：`n{1}" -f $LASTEXITCODE, ($summary -join "`n"))
        }
    }

    Invoke-Step 'TDD 门禁（scripts/tdd-check.ps1）' {
        $tddParams = @{}
        if ($Strict) { $tddParams['Strict'] = $true }
        & (Join-Path $scriptsDir 'tdd-check.ps1') @tddParams
        if ($LASTEXITCODE -ne 0) { throw 'TDD 门禁失败：新增/修改的生产代码缺少配套测试（见上方输出）。' }
    }

    Invoke-Step '规范扫描（scripts/lint.ps1）' {
        & (Join-Path $scriptsDir 'lint.ps1')
        if ($LASTEXITCODE -ne 0) { throw 'lint 扫描发现新增规范违规（见上方输出）。' }
    }

    Invoke-Step '文档一致性检查（scripts/check-docs.ps1）' {
        & (Join-Path $scriptsDir 'check-docs.ps1')
        if ($LASTEXITCODE -ne 0) { throw 'check-docs 发现文档漂移（见上方输出）。' }
    }
}

if ($runFormat) {
    Invoke-Step '格式与代码规范检查（dotnet format --verify-no-changes）' {
        Invoke-External { dotnet format $solution --verify-no-changes --no-restore }
    }
}

if ($runSecurity) {
    # 逐工程扫描依赖漏洞 / 弃用包（含传递依赖）。
    $scanTargets = Get-ChildItem -Path $repoRoot -Recurse -Filter *.csproj |
        Where-Object { $_.FullName.Replace('\', '/') -notmatch '/(obj|bin)/' } |
        Select-Object -ExpandProperty FullName

    Invoke-Step '依赖漏洞扫描（vulnerable，含传递依赖）' {
        foreach ($project in $scanTargets) {
            Write-Host ("  -> {0}" -f (Split-Path -Leaf $project))
            dotnet list $project package --vulnerable --include-transitive
            if ($LASTEXITCODE -ne 0) { throw ("漏洞扫描失败：{0}（exit {1}）。" -f $project, $LASTEXITCODE) }
        }
    } -OutcomeIfThrows $(if ($Strict) { 'Fail' } else { 'Warn' })

    Invoke-Step '弃用依赖扫描（deprecated，含传递依赖）' {
        foreach ($project in $scanTargets) {
            Write-Host ("  -> {0}" -f (Split-Path -Leaf $project))
            dotnet list $project package --deprecated --include-transitive
            if ($LASTEXITCODE -ne 0) { throw ("弃用扫描失败：{0}（exit {1}）。" -f $project, $LASTEXITCODE) }
        }
    } -OutcomeIfThrows $(if ($Strict) { 'Fail' } else { 'Warn' })
}

# ---------- 汇总 ----------
Write-Host ''
Write-Host '==================== Harness Gate 汇总 ====================' -ForegroundColor Cyan
$script:Steps | Format-Table Name, Outcome -AutoSize | Out-String | Write-Host

if ($script:Warnings.Count -gt 0) {
    Write-Host ("警告（不阻塞）：{0}" -f ($script:Warnings -join ', ')) -ForegroundColor Yellow
}

if ($script:Failures.Count -gt 0) {
    Write-Host ''
    Write-Host ("[GATE: BLOCKED] 失败阶段：{0}" -f ($script:Failures -join ', ')) -ForegroundColor Red
    Write-Host 'Agent 迭代路径：分析上方错误 / test-results/*.trx -> 修复代码 -> 重跑 harness.ps1 -> 全绿后进入 Review。' -ForegroundColor Red
    exit 1
}

Write-Host '[GATE: PASSED] 全部阶段通过，可进入 Review 流程（分级规则见 docs/harness.md）。' -ForegroundColor Green
exit 0
```

### 2.1 与前面脚本的衔接

- **`-Strict` 会继续传给 `tdd-check.ps1`**：严格模式下「修改的生产代码没有配对测试」也阻塞；
- `security` 阶段的 `-OutcomeIfThrows` 由 `-Strict` 决定：本地默认 WARN，严格模式 Fail；
- 每个 `Invoke-Step` 内部抛异常都会被捕获并聚合，所以**一次运行能看到所有失败阶段**，不用修一个跑一次。

---

## 3. 跑一次 quick

```powershell
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1
```

预期结尾：

```
==================== Harness Gate 汇总 ====================

Name                                                    Outcome
----                                                    -------
还原依赖（restore）                                     Pass
编译全部工程（build Debug）                             Pass
全部测试（test，TRX -> test-results/）                  Pass
TDD 门禁（scripts/tdd-check.ps1）                       Pass
规范扫描（scripts/lint.ps1）                            Pass
文档一致性检查（scripts/check-docs.ps1）                Pass

[GATE: PASSED] 全部阶段通过，可进入 Review 流程（分级规则见 docs/harness.md）。
```

> 工作区干净时，TDD 门禁会打印「0 个改动」并通过，这是正常的（见第 5 篇 §7.2）。

---

## 4. 跑一次 `-Stage all`

```powershell
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1 -Stage all
```

预期多出三行 `Pass`：format、vulnerable、deprecated。

两个真实世界的注意点：

1. **format 阶段可能第一次就红**：`dotnet format --verify-no-changes` 会对缩进、空行、`using` 排序等提出差异。
   处理方式是让工具自己修：`dotnet format HarnessLab.sln`，然后重跑；
2. **security 阶段是「报告型」的**：`dotnet list package --vulnerable` 即使发现了漏洞，
   进程通常仍返回 0。因此当前实现只能拦住「命令本身失败」（例如漏洞库不可达）。
   要让「发现漏洞」真正阻塞，需要解析命令输出并断言——这是第 7 篇登记的演进项，别假装它已经做到。

---

## 5. 红-绿实验：让测试失败一次，看看反馈形态

质量门的消费方不只是人，还有 Agent。我们故意制造一个失败的断言：

打开 `tests/HarnessLab.WebApi.Tests/TodosControllerTests.cs`，把

```csharp
Assert.Equal("Pending", created.Status);
```

临时改成：

```csharp
Assert.Equal("Done", created.Status);
```

运行：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1
```

预期：

1. `全部测试` 阶段变红；
2. 输出里出现**失败用例名 + 断言消息**（截断到 500 字符），而不是整份 TRX；
3. 后面的 lint / docs 阶段继续执行，最后给出：

```
[GATE: BLOCKED] 失败阶段：全部测试（test，TRX -> test-results/）
Agent 迭代路径：分析上方错误 / test-results/*.trx -> 修复代码 -> 重跑 harness.ps1 -> 全绿后进入 Review。
```

这就是「省 token」的设计：Agent 不需要读 10 万字符的 TRX，就能知道哪个用例、期望什么、实际什么。
完整结果仍然落在 `test-results/`（已在 `.gitignore` 中），需要深入排查时再去读。

**改回 `Pending`**，重跑，恢复全绿。

---

## 6. 接进 CI

在仓库根创建 `.github/workflows/harness.yml`（目录不存在就先建）：

```yaml
name: harness

on:
  pull_request:
  push:
    branches: [main]

jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "10.0.x"

      - name: Run Harness Gate (all, strict)
        shell: pwsh
        run: pwsh -File scripts/harness.ps1 -Stage all -Strict
```

为什么本地脚本能直接在 CI 跑：

- GitHub 的 `ubuntu-latest` 自带 PowerShell Core（`pwsh`），`.ps1` 不需要重写；
- `harness.ps1` 内部只调用 `dotnet` 与同目录脚本，路径都用 `Join-Path`；
- **本地与 CI 共用同一套规则**，避免「本地绿、CI 红」的两套逻辑漂移。

CI 模式的三个现实边界（必须知道，否则会误以为门禁全覆盖）：

1. **TDD 门禁在 CI 里看不到改动**（checkout 后工作区干净），它不会拦截任何东西；
2. **security 的「发现漏洞」不一定让命令失败**，所以它更多是报告；
3. `dotnet format` 在 Linux 与 Windows 上对换行符的处理可能不同（本仓库用 `.editorconfig` 统一，
   但仍建议 CI 与开发机使用同一 SDK 大版本）。

---

## 7. 把地图和文档同步到「一键门禁」

现在 `scripts/harness.ps1` 已经存在，`AGENTS.md` 里的「改码后必跑」必须更新，
否则第 2 篇的 `check-docs.ps1` 不会报错（它只校验路径存在），但人和 Agent 会跑到错误的命令。

### 7.1 更新 `AGENTS.md`

把这一节：

````markdown
## 改码后必跑

```powershell
powershell -ExecutionPolicy Bypass -File scripts/check-docs.ps1
```
````

替换为：

````markdown
## 改码后一键质量门（必跑）

```powershell
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1            # quick：restore→build→test→TDD→lint→check-docs
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1 -Stage all # 提交前：quick + format + security
```

分级规则与说明见 `docs/harness.md`。
````

并在「必读」列表里加一行：

```markdown
- `docs/harness.md` — 质量门与 Review 分级，提交 / Review 前必读
```

### 7.2 用最终版覆盖 `docs/harness.md`

````markdown
# Harness — 质量门与 Review 体系

> 核心思想：**让 Agent（或人）产生代码，让机器决定「能不能合并」；人负责审查规则、架构和高风险变更。**
> 本文件与 `AGENTS.md`「提交与 PR」相互补充：AGENTS.md 只留入口，完整规则在此。

## 1. 一键质量门

```powershell
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1                   # quick（每次改码后必跑）
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1 -Stage format     # 格式检查
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1 -Stage security   # 依赖漏洞 / 弃用扫描
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1 -Stage all        # quick + format + security
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1 -Stage all -Strict # 严格模式（CI）
```

| 阶段     | 内容                                                                              | 阻塞性                                          |
| -------- | --------------------------------------------------------------------------------- | ----------------------------------------------- |
| quick    | restore → build(Debug) → test(TRX→`test-results/`) → TDD 门禁 → lint → check-docs | 阻塞                                            |
| format   | `dotnet format --verify-no-changes`                                               | 阻塞（显式运行该阶段时）                        |
| security | `dotnet list package --vulnerable/--deprecated`                                   | 本地默认 WARN；`-Strict` 时阻塞（仅对命令失败） |

- **Fail 闭环**：失败信息（编译错误 / TRX 失败用例 / 违规列表）就是给 Agent 的结构化反馈，修复后重跑直至全绿。
- **全绿 ≠ 可合并**：全绿只是进入 Review 的门票；最终合并按第 3 节分级。
- **严格模式**：`-Strict` 会把严格模式传给 TDD 门禁（修改未配测也阻塞），并提升 security 的失败等级。

## 2. 各门禁脚本

| 脚本 / 工程                           | 职责                                                                         |
| ------------------------------------- | ---------------------------------------------------------------------------- |
| `scripts/harness.ps1`                 | 编排层：按阶段串联并聚合退出码（不重复实现规则）                             |
| `tests/HarnessLab.Architecture.Tests` | 依赖矩阵、测试工程引用、命名空间前缀                                         |
| `scripts/lint.ps1`                    | 禁止模式扫描（报错带 Fix 指引 + 基线机制，只拦新增）                         |
| `scripts/tdd-check.ps1`               | TDD 配对：新增(A) 阻塞、修改(M) 默认 WARN、`-Strict` 阻塞；`tdd-ignore` 豁免 |
| `scripts/check-docs.ps1`              | 文档门禁：所有 docs 已编目、内部链接可解析、AGENTS.md 引用有效               |

## 3. Review 分级（风险越高，越严格）

| 变更类型                    | 自动测试 | AI Review | 人工 Review |
| --------------------------- | -------- | --------- | ----------- |
| 注释 / 文档 / 脚本          | ✓        | 可选      | 否          |
| 普通业务代码                | ✓        | ✓         | ✓           |
| 新增 API / 接口契约         | ✓        | ✓         | ✓           |
| 依赖方向 / ProjectReference | ✓        | ✓         | **必须**    |
| DB 结构 / EF 映射           | ✓        | ✓         | **必须**    |
| 认证 / 凭据 / 生产配置      | ✓        | ✓         | **必须**    |

## 4. 问题分级：只有 Blocker / Major 阻塞合并

**Blocker**：安全漏洞、数据丢失、API 契约破坏、并发安全、架构依赖违规、凭据硬编码。
**Major**：异常处理缺失、明显性能问题（N+1 / 阻塞调用）、破坏日志 / DI / 配置约定、生产逻辑缺测试且未 `tdd-ignore`。
**Minor（不阻塞）**：命名、注释、可拆分重构建议。

> Review 的目的不是「发现所有问题」，而是**拦截 Blocker / Major**；Minor 不阻塞，避免噪音淹没高风险变更。

## 5. 把经验编码回仓库（新规则流程）

Review 中反复出现某类问题时：

1. 判断能否机器化：架构测试 / lint 规则 / 单元测试 / TDD 门禁 / 新的 harness 阶段；
2. 机器化不了的 → 写进本文档第 3 / 4 节，并注明原因；
3. 规则变更走「必须」级人工 Review。

## 6. 演进方向（未实现，登记为计划）

- `doc-gardener.ps1`：孤儿文档 / 失效引用 / 过期路径的门禁（当前由 check-docs 覆盖编目与链接）。
- 覆盖率门禁：在 CI 中接入 `--collect:"XPlat Code Coverage;Format=cobertura"` + 覆盖率下限。
- 漏洞 / 弃用的真正阻塞：解析 `dotnet list package` 输出并断言为空。
- 这些属于「熵清理」的增强，见 [QUALITY_SCORE.md](QUALITY_SCORE.md)。
````

### 7.3 验证文档门禁

```powershell
powershell -ExecutionPolicy Bypass -File scripts/check-docs.ps1
```

预期全绿：`AGENTS.md` 新增的 `scripts/harness.ps1`、`docs/harness.md` 都真实存在。

最后再跑一次一键门禁：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1 -Stage all
```

应全绿。

---

## 8. 验收清单

- [ ] `scripts/harness.ps1` 已创建，`quick` 全绿
- [ ] `-Stage all` 全绿（或 format 报差异时，`dotnet format` 后全绿）
- [ ] 故意改错一个断言 → `[GATE: BLOCKED]`，且输出包含失败用例摘要；改回后恢复
- [ ] `-Stage all -Strict` 能运行；`-Strict` 已传给 TDD 门禁
- [ ] `.github/workflows/harness.yml` 存在
- [ ] `AGENTS.md` 与 `docs/harness.md` 已同步为一键门禁版本
- [ ] 能说出：security 阶段为什么「发现漏洞也不一定阻塞」

---

## 9. 提交

```bash
git add -A
git commit -m "ci: add harness gate pipeline and sync docs"
```

下一篇处理「机器全绿之后」的事：Review 分级、技术债、质量分，
以及这套体系最容易踩的坑——包括本篇暴露的 CI 边界。
