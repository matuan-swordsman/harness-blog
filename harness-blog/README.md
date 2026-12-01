# ASP.NET Core 的 Harness Engineering：7 篇施工手册

> 从空目录开始，把一个普通 WebAPI 一步步武装成「有质量门」的工程。
> 每篇都包含**完整文件内容、执行命令、预期输出**；不需要提前拥有源码。

- **系列入口（总览）**：[`../README.md`](../README.md)
- **配套答案册**：[`../harness-blog-sample/`](../harness-blog-sample/README.md)
- **代码仓库**：<https://github.com/matuan-swordsman/harness-blog>

---

## 系列目录

| 篇                                       | 主题                 | 你亲手加上的东西                           |
| ---------------------------------------- | -------------------- | ------------------------------------------ |
| [第 1 篇](part-01-skeleton.md)           | 从空目录搭出四层骨架 | 8 个工程、全部业务代码、23 个测试          |
| [第 2 篇](part-02-agents-docs.md)        | 给 Agent 一张地图    | `AGENTS.md`、`docs/`、`check-docs.ps1`     |
| [第 3 篇](part-03-architecture-tests.md) | 把分层变成断言       | 架构测试工程、5 条依赖测试（共 28 个测试） |
| [第 4 篇](part-04-lint.md)               | 把坏味道变成红灯     | `lint.ps1`、基线、规则自测                 |
| [第 5 篇](part-05-tdd.md)                | 验证「有没有测试」   | `tdd-check.ps1`、`tdd-ignore` 机制         |
| [第 6 篇](part-06-harness-gate.md)       | 一条命令决定能否合并 | `harness.ps1`、CI、文档同步                |
| [第 7 篇](part-07-review-entropy.md)     | 全绿之后             | Review 分级、技术债、质量分、坑位清单      |

---

## 每篇结束时的「绿色状态」

跟着做的时候，用这张表确认自己没走偏：

| 篇  | 验证命令                                                          | 期望结果                                          |
| --- | ----------------------------------------------------------------- | ------------------------------------------------- |
| 1   | `dotnet test HarnessLab.sln`                                      | 23 passed（7 + 7 + 3 + 6）                        |
| 2   | `powershell -ExecutionPolicy Bypass -File scripts/check-docs.ps1` | `OK: docs are cataloged...`                       |
| 3   | `dotnet test HarnessLab.sln`                                      | 28 passed（新增 5 条架构测试）                    |
| 4   | `... scripts/lint.ps1 -SelfTest` 和 `... scripts/lint.ps1`        | `Self-test OK: 9...` / `OK: no violations found.` |
| 5   | `... scripts/tdd-check.ps1`                                       | 干净工作区：`0 个改动，通过`                      |
| 6   | `... scripts/harness.ps1 -Stage all`                              | `[GATE: PASSED]`                                  |
| 7   | 无新增命令                                                        | 能说清合并规则与熵清理节奏                        |

> 每个门禁都必须做一次「红-绿实验」：故意制造违规 → 看它变红 → 按 Fix 修复 → 恢复绿。
> 只见过它绿，等于没验证过它。

---

## 约定

### 路径

- 所有路径都相对于你的练习根目录 `HarnessLab/`；
- 正文中的 `src/...`、`tests/...`、`scripts/...` 都是相对路径；
- 不要把 `HarnessLab` 建在另一个 git 仓库的子目录里：第 5 篇的 TDD 门禁会因此跳过。

### 命令

- 标为 `bash` 的代码块：在任意 shell 里逐行执行；
- 标为 `powershell` 的代码块：在 PowerShell 中执行；
- 执行 `.ps1` 脚本统一用：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/xxx.ps1
```

### 跨平台

正文以 Windows + PowerShell 为主。macOS / Linux 需要替换：

| Windows                                          | macOS / Linux                         |
| ------------------------------------------------ | ------------------------------------- |
| `powershell -ExecutionPolicy Bypass -File x.ps1` | `pwsh -File x.ps1`                    |
| `curl.exe`                                       | `curl`                                |
| `NUL`                                            | `/dev/null`                           |
| 架构测试里的 `"\\obj\\"` 判断                    | 先 `Replace('\\','/')` 再判断 `/obj/` |

---

## 怎么读

1. **按顺序**：第 n+1 篇使用第 n 篇的产物；
2. **一篇一提交**：每篇末尾都有 `git commit` 命令，保证下一篇的改动基线干净；
3. **先做红-绿实验，再看小结**：门禁的价值在「该红时真的红」；
4. **卡住先读报错**：本系列所有脚本的报错都带定位与 Fix 指引；
5. **最后对照答案册**：先自己跑通验收清单，再和 `harness-blog-sample/` 比对差异。

---

## 环境要求

| 项         | 要求                                       |
| ---------- | ------------------------------------------ |
| .NET SDK   | 10.0 或更高；所有工程固定 `net10.0`        |
| git        | 任意版本                                   |
| PowerShell | 5.1 或 7+                                  |
| 端口       | 第 1 篇的 HTTP 冒烟使用 `5080`，可自行替换 |
| 网络       | 首次 `restore` 需要访问 NuGet              |

---

## 常见问题（按现象查）

| 现象                                                  | 原因                                           | 处理                                                                |
| ----------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------- |
| 新工程目标框架是 `net11.0`                            | SDK 11 模板默认值变了                          | 所有 `dotnet new` 带 `-f net10.0`，或手改 `.csproj`                 |
| 安装 EF Core 10 报 `NU1202`                           | 包版本高于目标框架                             | 固定 `--version 10.0.15`，并确认 TFM 是 `net10.0`                   |
| 解决方案生成成了 `.slnx`                              | SDK 10+ 的 `dotnet new sln` 默认格式           | `dotnet new sln -n HarnessLab --format sln`                         |
| `dotnet run` 端口不是 5080                            | `launchSettings.json` 的 `applicationUrl` 生效 | 显式传 `--urls http://localhost:5080`                               |
| 请求一直 404                                          | 忘了 `app.MapControllers()`                    | 对照第 1 篇 §9.1 的 `Program.cs`                                    |
| 非法流转没有返回 409                                  | 控制器没映射 `InvalidOperationException`       | 对照第 1 篇 §9.2                                                    |
| `check-docs` 报 `uncataloged doc`                     | 新增了文档但没登记                             | 在 `docs/index.md` 加一行                                           |
| `check-docs` 报 `broken link`                         | 相对链接指向不存在的文件                       | 修路径，或删掉链接                                                  |
| `check-docs` 报 `AGENTS.md references missing path`   | 地图里写了还没创建的路径                       | 先创建文件，或推迟到对应篇再写进地图                                |
| 架构测试报「未在依赖矩阵登记」                        | 新建了工程但没登记                             | 在 `DependencyMatrixTests` 白名单 + `docs/architecture.md` 同步登记 |
| 架构测试报「不允许依赖」                              | 出现了跨层 / 反向引用                          | 删掉引用；如果是架构决策，走「必须人工 Review」并同步改文档与白名单 |
| lint 报「新增违规」，但你觉得是误报                   | 规则命中了测试样例 / 特殊情况                  | 优先改代码；确需豁免用 `// lint-ignore: 理由`                       |
| lint 的 `-UpdateBaseline` 后门禁全绿                  | 你把新增违规也塞进了基线                       | 基线只装接入前的存量；恢复基线并修代码                              |
| `tdd-check` 提示「不是 git 仓库」或「位于上级仓库内」 | 练习目录不是独立仓库                           | 在 `HarnessLab` 根目录 `git init`，且不要嵌在别的仓库里             |
| `tdd-check` 总是「0 个改动」                          | 工作区是干净的（已提交）                       | 先改代码 / 新建文件，再跑门禁                                       |
| `tdd-check` 对某个文件误报                            | 测试里没有出现该类型名                         | 补 `XxxTests.cs`，或用 `// tdd-ignore: 理由`                        |
| `harness.ps1` 的 format 阶段红                        | 代码与格式化规则有差异                         | `dotnet format HarnessLab.sln` 后重跑                               |
| `harness.ps1` 的 security 阶段 WARN                   | 漏洞库不可达 / 包已弃用                        | 本地可接受；CI 用 `-Strict`；漏洞本身需解析输出，见第 6 篇          |
| 本地全绿、CI 红                                       | SDK 版本 / 换行符 / 路径分隔符差异             | 锁定 SDK 大版本；`.editorconfig` 统一换行符                         |
| 脚本无法执行                                          | PowerShell 执行策略                            | 统一用 `powershell -ExecutionPolicy Bypass -File ...`               |

---

## 关于答案册

`../harness-blog-sample/` 是同一套步骤完成后的最终状态，用于：

- 对照某个文件到底应该长什么样；
- 确认某个预期输出是否写错；
- 快速查看最终目录结构。

它**不是**前置条件，也不建议直接复制整仓。原因很简单：
这套东西的价值不在文件本身，而在你亲手制造过一次「变红 → 修复 → 变绿」的反馈循环。
跳过这个过程，你只得到一堆脚本，得不到判断力。
