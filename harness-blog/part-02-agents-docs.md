# 第 2 篇：给 Agent 一张地图（AGENTS.md + docs + 文档门禁）

> 系列导航：[总览](README.md) · [上一篇](part-01-skeleton.md) · [下一篇](part-03-architecture-tests.md)
>
> **本篇起点**：第 1 篇结束时的仓库（能 build / test / run，有 23 个测试）。
> **本篇终点**：仓库根有 `AGENTS.md`，`docs/` 有 6 份互相链接的知识文档，
> `scripts/check-docs.ps1` 能通过；故意制造「孤儿文档」时它会变红并给出修复指引。
> **预计耗时**：30–40 分钟。

---

## 1. 为什么仓库里必须有一张「地图」

AI 编码代理能读到的只有**仓库里存在的东西**：

- 存在聊天记录里的架构约定 → 它看不到；
- 存在老同事脑子里的「这里不能这么写」 → 它看不到；
- 存在一篇没进仓库、或者一进仓库就 300 行的长文档 → 它要么不读，要么读完挤爆上下文。

所以第一件事不是写更多代码，而是把「入口指引」放进它一定会读到的位置，并且**只放稳定、高层的信息**。
社区把它规范化为 `AGENTS.md`：普通 Markdown、放在仓库根，大仓库可以嵌套（离被编辑文件最近的 `AGENTS.md` 优先级最高）。

两条写作原则：

1. **AGENTS.md 是地图，不是操作手册**：只写「去哪看什么、跑什么命令、几条铁律」，细节全部放 `docs/`；
2. **渐进式披露**：先给一个小而稳定的入口，再告诉 Agent「下一步去哪」。

> 反例（会很快过时，还会挤爆上下文）：
>
> ```markdown
> ## 仓储层规范（第 3 章）
>
> - 仓储必须实现 IXxxRepository ...
> - AsNoTracking 的使用前提是 ... -（……还有 300 行）
> ```

---

## 2. 建 `docs/` 知识库（六份文件，全部内容在下面）

目录结构：

```
docs/
├── index.md             # 编目索引（地图的地图）
├── architecture.md      # 分层与依赖矩阵
├── harness.md           # 质量门与 Review 分级
├── CODING_STANDARDS.md  # 编码规范唯一真源
├── TECH_DEBT.md         # 已知技术债
└── QUALITY_SCORE.md     # 文档 / 分层质量分
```

三条约定（本篇末尾用机器校验前两条）：

1. **所有 `docs/*.md` 必须在 `index.md` 编目** —— 防止文档孤岛化；
2. **文档之间互相链接** —— 防止找不到入口；
3. **先文档后代码** —— 涉及架构 / 规范的调整先在 docs 留痕。

> 注意：本篇只创建「当前真实成立」的内容。
> 例如 `architecture.md` 此时还不会声称存在架构测试（那是第 3 篇的事），
> `harness.md` 也只登记当前真正可用的门禁。文档先于实现，但不能虚构实现。

### 2.1 `docs/index.md`

```markdown
# docs — HarnessLab 知识库（记录系统）

> 本目录是仓库的知识库与唯一真相来源：架构、规范、流程都以版本化文档沉淀于此。
> 任何涉及架构、质量门、规范的改动，必须同步更新本文档对应条目。
> `scripts/check-docs.ps1` 会机械校验「编目」与「链接」。

## 目录结构

| 路径                                       | 内容                     |
| ------------------------------------------ | ------------------------ |
| [index.md](index.md)                       | 本索引（内容地图）       |
| [architecture.md](architecture.md)         | 分层与依赖矩阵           |
| [harness.md](harness.md)                   | 质量门与 Review 分级规则 |
| [CODING_STANDARDS.md](CODING_STANDARDS.md) | 编码规范唯一真源         |
| [TECH_DEBT.md](TECH_DEBT.md)               | 已知技术债登记表         |
| [QUALITY_SCORE.md](QUALITY_SCORE.md)       | 分层与文档质量评分       |

## 维护约定

- **新鲜度**：文档与代码同步演进，不允许漂移。
- **先文档后代码**：涉及架构 / 规范的调整先在 docs 留痕，再进实现。
- **交叉链接**：文档互相引用，避免信息孤岛。
- **机械校验**：`[scripts/check-docs.ps1](../scripts/check-docs.ps1)` 强制：所有 `docs/*.md` 已编目、内部链接可解析、`AGENTS.md` 引用路径存在。
```

### 2.2 `docs/architecture.md`

````markdown
# 架构设计

## 概览

```
                       ┌──────────────────────────────┐
      HTTP              │ HarnessLab.WebApi（入口）      │
   ────────────────►    │  - Composition Root（组装 DI） │
                       │  - Controllers（薄）           │
                       └──────────────┬───────────────┘
                                      │ 仅依赖 ↓（禁止反向）
                  ┌───────────────────┴───────────────────┐
                  │  HarnessLab.Application（用例编排）      │
                  │  依赖：HarnessLab.Domain（仅接口/模型） │
                  └───────────────────┬───────────────────┘
                                      │ 仅依赖 ↓
                  ┌───────────────────┴───────────────────┐
                  │  HarnessLab.Infrastructure（EF 实现）   │
                  │  依赖：HarnessLab.Domain                │
                  └───────────────────┬───────────────────┘
                                      │ 仅依赖 ↓
                  ┌───────────────────┴───────────────────┐
                  │  HarnessLab.Domain（领域模型 / 仓储接口）│
                  └───────────────────────────────────────┘
```

## 依赖规则

> 新增工程 / 调整依赖边界时：先改文档并说明理由 → 同步更新依赖矩阵的真源 → 测试通过。

| 工程                        | 允许依赖                                              | 职责                                      |
| --------------------------- | ----------------------------------------------------- | ----------------------------------------- |
| `HarnessLab.Domain`         | （无）                                                | 聚合根、状态机、仓储接口、领域异常        |
| `HarnessLab.Application`    | `HarnessLab.Domain`                                   | 用例编排、DTO 映射；不含 EF / HTTP        |
| `HarnessLab.Infrastructure` | `HarnessLab.Domain`                                   | EF Core DbContext、仓储实现               |
| `HarnessLab.WebApi`         | `HarnessLab.Application`、`HarnessLab.Infrastructure` | 控制器（薄）、DI 组装（Composition Root） |

测试工程依赖矩阵：

| 测试工程                          | 允许引用                                         |
| --------------------------------- | ------------------------------------------------ |
| `HarnessLab.Domain.Tests`         | `HarnessLab.Domain`                              |
| `HarnessLab.Application.Tests`    | `HarnessLab.Application`、`HarnessLab.Domain`    |
| `HarnessLab.Infrastructure.Tests` | `HarnessLab.Infrastructure`、`HarnessLab.Domain` |
| `HarnessLab.WebApi.Tests`         | `HarnessLab.WebApi`                              |

附加约定：

1. 命名空间前缀：src 工程源文件命名空间必须以工程名为前缀（如 `HarnessLab.Domain.Todos`）。
2. 测试工程只引用「被测对象」，禁止跨层测试耦合。
3. Composition Root（`WebApi/Program.cs`）是唯一允许「认识所有层」的进程入口。

## 横切关注点

- **日志**：统一 `ILogger<T>` 结构化日志。
- **数据访问**：EF Core InMemory（示例无真实库）；只读查询用 `AsNoTracking()`；状态字段 `HasConversion<string>`。
- **配置**：`appsettings.json` + 强类型绑定；凭据禁止入仓库。
````

### 2.3 `docs/CODING_STANDARDS.md`

```markdown
# 编码规范（唯一真源）

> 高频铁律常驻 `AGENTS.md`；本文件是完整约定。
> 后续文章会把这里的禁止项变成 lint 规则与测试；**改机械规则时须同步更新本文对应条目**。

## 一、分层与依赖

1. 依赖方向严格遵循 [architecture.md](architecture.md)：入口 → 业务层，禁止跨层 / 反向依赖。
2. 新增 `ProjectReference` 前先确认方向；依赖边界变更属「必须人工 Review」级。
3. 命名空间：src 工程源文件命名空间必须以所属工程名为根前缀。

## 二、异步与并发

1. 所有 IO 使用 `Async` + `CancellationToken` 传播。
2. 禁止 `async void`（事件处理器除外）。
3. 禁止 `Thread.Sleep`，用 `Task.Delay(..., ct)`。

## 三、日志

1. 统一 `ILogger<T>` 结构化日志；禁止 `Console.WriteLine` / `Debug.WriteLine`。
2. 敏感信息（口令 / Token / 手机号）不得进入日志与错误消息。

## 四、数据访问与基础设施

1. 只读查询使用 `AsNoTracking()`。
2. 禁止 `new HttpClient()`，应注入 `IHttpClientFactory`。
3. 基础设施（HttpClient / DbContext / 连接）通过 DI 注入，禁止 `new`。

## 五、可读性

1. 不新增 `#region/#endregion`（Fix：拆分为独立类 / 文件，**删除标记不算修**）。
2. 正确、可维护、对未来的 Agent / 协作者清晰即可；必要时用中文注释说明业务意图。

## 六、测试

1. 新增 / 修改生产代码必须配套测试；豁免用 `// tdd-ignore: <理由>`。
2. 测试工程只引用被测对象。
3. 测试命名：`<被测类型>Tests`。
```

### 2.4 `docs/TECH_DEBT.md`

```markdown
# 已知技术债登记表

> 技术债是一笔高息贷款：**以小额、持续的方式偿还，不要等到积压成山再痛苦清算**。
> 新增偏差 / 暂缓修复时在此登记（附日期 / 影响 / 状态），修复后在状态列标记「已解决」。

| 日期 | 描述         | 影响 | 状态 |
| ---- | ------------ | ---- | ---- |
| —    | （暂无登记） | —    | —    |

> 备注：本示例刻意保持「零债务」状态，作为教学基线。
> 实践中若临时豁免（如 `tdd-ignore`、lint 基线登记），请同步在此记录并安排清偿时间。
```

### 2.5 `docs/QUALITY_SCORE.md`

```markdown
# 质量评分表

> 对文档与分层做「新鲜度 / 一致性」评分，作为第 7 篇熵清理的输入。

## 文档新鲜度

| 文档                | 是否最新 | 最近更新 | 说明           |
| ------------------- | -------- | -------- | -------------- |
| index.md            | ✓        | 第 2 篇  | 编目           |
| architecture.md     | ✓        | 第 2 篇  | 与工程引用一致 |
| harness.md          | ✓        | 第 2 篇  | 质量门与分级   |
| CODING_STANDARDS.md | ✓        | 第 2 篇  | 规范真源       |
| TECH_DEBT.md        | ✓        | 第 2 篇  | 零债务基线     |

> 分层质量表在第 3 篇引入架构测试后补上。
> 若某项文档开始与实际代码漂移，立即修复或登记 [TECH_DEBT.md](TECH_DEBT.md)。
```

### 2.6 `docs/harness.md`

```markdown
# Harness — 质量门与 Review 体系

> 核心思想：**让 Agent（或人）产生代码，让机器决定「能不能合并」；人负责审查规则、架构和高风险变更。**
> 本文件与 `AGENTS.md`「提交与 PR」相互补充：AGENTS.md 只留入口，完整规则在此。

## 1. 质量门清单（随系列逐篇落地）

| 门禁       | 载体                     | 拦截什么                                                             | 状态              |
| ---------- | ------------------------ | -------------------------------------------------------------------- | ----------------- |
| 文档一致性 | `scripts/check-docs.ps1` | 孤儿文档、死链、AGENTS.md 引用失效                                   | 已启用（第 2 篇） |
| 分层依赖   | 架构测试                 | 跨层 / 反向 ProjectReference、命名空间漂移                           | 第 3 篇           |
| 编码规范   | `scripts/lint.ps1`       | Console.WriteLine、Thread.Sleep、new HttpClient、async void、#region | 第 4 篇           |
| TDD 配对   | `scripts/tdd-check.ps1`  | 新增生产代码没有配对测试                                             | 第 5 篇           |
| 一键编排   | `scripts/harness.ps1`    | 以上全部 + build / test / format / security                          | 第 6 篇           |

原则：**能机器化的规则不靠说教**；机器化不了的才写进本文件第 3 / 4 节。

## 2. Review 分级（风险越高，越严格）

| 变更类型                    | 自动测试 | AI Review | 人工 Review |
| --------------------------- | -------- | --------- | ----------- |
| 注释 / 文档 / 脚本          | ✓        | 可选      | 否          |
| 普通业务代码                | ✓        | ✓         | ✓           |
| 新增 API / 接口契约         | ✓        | ✓         | ✓           |
| 依赖方向 / ProjectReference | ✓        | ✓         | **必须**    |
| DB 结构 / EF 映射           | ✓        | ✓         | **必须**    |
| 认证 / 凭据 / 生产配置      | ✓        | ✓         | **必须**    |

## 3. 问题分级：只有 Blocker / Major 阻塞合并

**Blocker**：安全漏洞、数据丢失、API 契约破坏、并发安全、架构依赖违规、凭据硬编码。
**Major**：异常处理缺失、明显性能问题（N+1 / 阻塞调用）、破坏日志 / DI / 配置约定、生产逻辑缺测试且未 `tdd-ignore`。
**Minor（不阻塞）**：命名、注释、可拆分重构建议。

> Review 的目的不是「发现所有问题」，而是**拦截 Blocker / Major**；Minor 不阻塞，避免噪音淹没高风险变更。

## 4. 把经验编码回仓库（新规则流程）

Review 中反复出现某类问题时：

1. 判断能否机器化：架构测试 / lint 规则 / 单元测试 / TDD 门禁 / 新的 harness 阶段；
2. 机器化不了的 → 写进本文档第 2 / 3 节，并注明原因；
3. 规则变更走「必须」级人工 Review。

## 5. 演进方向（未实现，登记为计划）

- `doc-gardener.ps1`：孤儿文档 / 失效引用 / 过期路径的门禁（当前由 check-docs 覆盖编目与链接）。
- 覆盖率门禁：在 CI 中接入 `--collect:"XPlat Code Coverage;Format=cobertura"` + 覆盖率下限。
- 这些属于第 7 篇「熵清理」的增强，见 [QUALITY_SCORE.md](QUALITY_SCORE.md)。
```

> `docs/index.md` 里出现了 `../scripts/check-docs.ps1` 链接——所以脚本必须先建出来，
> 否则文档门禁第一次运行就会因为死链失败。这就是「机械校验」的脾气：它不看你写得多诚恳。

---

## 3. 写一个「地图式」的 `AGENTS.md`

在仓库根创建 `AGENTS.md`，内容如下：

````markdown
# AGENTS.md — HarnessLab

> 本文件是仓库的**地图**（不是操作手册）。详细内容在 `docs/`，入口见 `docs/index.md`。
> 修改代码前先读与本任务相关的文档。

## 项目

- **运行时**：.NET 10 / ASP.NET Core 10，EF Core 10（InMemory Provider，无真实数据库）
- **解决方案**：HarnessLab.sln
- **分层（严格单向）**：`src/HarnessLab.Domain` → `src/HarnessLab.Application` → `src/HarnessLab.Infrastructure`，入口 `src/HarnessLab.WebApi`
- **领域**：Todo 任务（状态机 Pending → InProgress → Done）

## 改码后必跑

```powershell
powershell -ExecutionPolicy Bypass -File scripts/check-docs.ps1
```

## 必读（渐进式披露）

- `docs/index.md` — 知识库索引
- `docs/architecture.md` — 分层与依赖矩阵，改 ProjectReference 前必读
- `docs/CODING_STANDARDS.md` — 编码规范唯一真源
- `docs/TECH_DEBT.md` — 技术债登记

## 铁律（违反即退回）

1. 依赖方向只允许 入口 → 业务层，禁止跨层 / 反向依赖
2. 新增 / 修改生产代码必须配套测试；豁免用 `// tdd-ignore: <理由>`
3. 所有 IO 用 Async + CancellationToken
4. 统一 ILogger<T>，禁止 Console.WriteLine / Debug.WriteLine
5. 随改随文档：改动同步更新 `docs/` 受影响文档
````

> 这里故意**没有**写 `scripts/harness.ps1` 等还不存在的路径：
> `check-docs.ps1` 会校验 AGENTS.md 里所有 `src|tests|docs|scripts` 反引号路径是否真实存在。
> 第 6 篇我们会回来把「一键质量门」补进这张地图。

写完后，打开你装了 AI 编码代理的编辑器，问它两个问题：

1. 这个仓库怎么构建、怎么跑测试？
2. 改代码前必须读哪些文件？有哪些铁律？

如果它答得上来，说明地图合格；如果它开始瞎猜，说明地图里缺了它需要的信息。

---

## 4. 让文档「可被机器检查」：`scripts/check-docs.ps1`

规矩不写进脚本等于没说。创建 `scripts/check-docs.ps1`，完整内容：

```powershell
<#
.SYNOPSIS
    docs/ 知识库一致性检查（文档门禁）。

.DESCRIPTION
    校验：
      1. 每个 docs/*.md 都已编目到 docs/index.md
      2. 文档内的相对 markdown 链接可解析（文件存在）
      3. AGENTS.md 中以反引号引用的 src/tests/docs/scripts 路径存在

    用法：powershell -ExecutionPolicy Bypass -File scripts/check-docs.ps1
    退出码：0 = 通过；1 = 存在问题。
#>
[CmdletBinding()]
param(
    # 注意：PS 5.1 下 $PSScriptRoot 在 param 默认值求值时为空，故默认留空、在函数体解析。
    [string]$Root = ''
)

$ErrorActionPreference = 'Stop'
if (-not $Root) { $Root = Join-Path $PSScriptRoot '..' }
$Root = [System.IO.Path]::GetFullPath($Root)
$docsDir = Join-Path $Root 'docs'
$indexFile = Join-Path $docsDir 'index.md'
$problems = [System.Collections.Generic.List[string]]::new()

if (-not (Test-Path -LiteralPath $docsDir)) {
    Write-Host "docs directory not found: $docsDir" -ForegroundColor Red
    exit 1
}
if (-not (Test-Path -LiteralPath $indexFile)) {
    Write-Host "docs/index.md not found: $indexFile" -ForegroundColor Red
    exit 1
}

$indexContent = [System.IO.File]::ReadAllText($indexFile, [System.Text.Encoding]::UTF8)

# ---- 1. 每个 docs/*.md 都必须在 index.md 中被编目 ----
$allDocs = Get-ChildItem -Path $docsDir -Filter '*.md' | Where-Object { $_.Name -ne 'index.md' }
foreach ($doc in $allDocs) {
    if ($indexContent -notmatch [regex]::Escape($doc.Name)) {
        $problems.Add("uncataloged doc: '$($doc.Name)' - add it to docs/index.md")
    }
}

# ---- 2. 文档内的相对链接可解析 ----
foreach ($doc in Get-ChildItem -Path $docsDir -Filter '*.md') {
    $docDir = Split-Path $doc.FullName -Parent
    foreach ($line in [System.IO.File]::ReadAllLines($doc.FullName, [System.Text.Encoding]::UTF8)) {
        foreach ($match in [regex]::Matches($line, '\[[^\]]*\]\(([^)]+)\)')) {
            $target = $match.Groups[1].Value.Trim()
            if ($target -match '^(https?://|#|mailto:)') { continue }
            $clean = ($target -split '#')[0]
            if (-not $clean) { continue }
            $resolved = Join-Path $docDir $clean
            if (-not (Test-Path -LiteralPath $resolved)) {
                $problems.Add("broken link in '$($doc.Name)': -> '$target'")
            }
        }
    }
}

# ---- 3. AGENTS.md 引用的路径必须存在 ----
$agentsFile = Join-Path $Root 'AGENTS.md'
if (Test-Path -LiteralPath $agentsFile) {
    $agentsContent = [System.IO.File]::ReadAllText($agentsFile, [System.Text.Encoding]::UTF8)
    foreach ($m in [regex]::Matches($agentsContent, '`(?<target>(src|tests|docs|scripts)/[^`\s]+)`')) {
        $target = $m.Groups['target'].Value
        if (-not (Test-Path -LiteralPath (Join-Path $Root $target))) {
            $problems.Add("AGENTS.md references missing path: '$target'")
        }
    }
}

if ($problems.Count -eq 0) {
    Write-Host 'OK: docs are cataloged, links resolve, AGENTS.md references valid.' -ForegroundColor Green
    exit 0
}

Write-Host "$($problems.Count) problem(s):" -ForegroundColor Red
$problems | ForEach-Object { Write-Host "  - $_" }
exit 1
```

先跑一次：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/check-docs.ps1
```

预期：

```
OK: docs are cataloged, links resolve, AGENTS.md references valid.
```

### 4.1 红-绿实验：证明它真的会拦人

**第一步：制造一个孤儿文档。**

创建 `docs/notes.md`：

```markdown
# 临时笔记

这是没有登记到 index.md 的文档。
```

运行门禁：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/check-docs.ps1
```

预期失败（退出码 1）：

```
1 problem(s):
  - uncataloged doc: 'notes.md' - add it to docs/index.md
```

**第二步：按提示修复。** 在 `docs/index.md` 的目录表末尾加一行：

```markdown
| [notes.md](notes.md) | 临时笔记 |
```

再跑一次 → 变绿。

**第三步：清理实验现场。** 删除 `docs/notes.md` 并移除 index 里的那一行，再跑一次确认仍然全绿。

> 注意：如果只删文件、不删 index 里的链接，门禁会改为报 `broken link in 'index.md'`——
> 它同时守住了「文件必须在索引里」和「索引里的文件必须存在」两个方向。

### 4.2 为什么报错文案要写成「给同事的指令」

对比两句报错：

- `ERROR: docs invalid`
- `uncataloged doc: 'notes.md' - add it to docs/index.md`

后者直接告诉 Agent 「哪个文件、缺什么、下一步做什么」。本系列后面所有门禁都会遵守这个原则：
**报错 = 定位 + 原因 + Fix 指引**，而不是一句玄学。

---

## 5. 验收清单

- [ ] 仓库根有 `AGENTS.md`，且它只放「地图 + 铁律」，没有长篇规范
- [ ] `docs/` 下 6 份文档齐全，`index.md` 全部编目
- [ ] `scripts/check-docs.ps1` 通过
- [ ] 故意创建 `docs/notes.md` 会变红；按提示登记后变绿；清理后仍全绿
- [ ] 让 AI 代理只读仓库，能回答「构建命令、依赖方向、改码前该读什么」

---

## 6. 提交

```bash
git add -A
git commit -m "docs: add AGENTS map, docs knowledge base and check-docs gate"
```

下一篇：把 `architecture.md` 里那句「禁止跨层依赖」从文档承诺变成**架构测试**——
谁想偷偷越层，测试立刻红给你看。
