# Harness Engineering 实战手册（.NET 10）

> 一套 **7 篇的施工手册**：从空目录开始，亲手搭出一个自带质量门的 ASP.NET Core WebAPI 工程。
> 每一篇都给出**完整文件内容 + 执行命令 + 预期输出**，你不需要任何现成源码。

**这不是源码导读。** 正文不会说「完整代码见示例工程」，而是把每个文件、每条命令都写在你面前；
示例工程只是最后的「答案册」，卡住时用来对照。

---

## 你会搭出什么

```
HarnessLab/
├── AGENTS.md                      # 给 AI / 新同事的地图
├── docs/                          # 6 份互相链接的知识文档
├── scripts/                       # harness / lint / tdd-check / check-docs
├── .github/workflows/harness.yml  # CI 与本地共用同一套门禁
├── src/                           # Domain → Application → Infrastructure → WebApi
└── tests/                         # 4 个分层测试 + 1 个架构测试（共 28 个测试）
```

最终能做到：

```bash
dotnet build HarnessLab.sln
dotnet test HarnessLab.sln                                   # 28 passed
powershell -ExecutionPolicy Bypass -File scripts/harness.ps1 -Stage all
# [GATE: PASSED]
```

> 更重要的是：当你（或 Agent）偷偷越层、写坏味道、新增代码不配测试、文档出现死链时，
> 对应的门禁会**立刻变红**，并告诉你「哪里错了、怎么修」。

---

## 七篇目录

| 篇                                                                  | 你亲手加上的东西                         | 完成后的状态                       | 预计耗时   |
| ------------------------------------------------------------------- | ---------------------------------------- | ---------------------------------- | ---------- |
| [第 1 篇 · 四层骨架](harness-blog/part-01-skeleton.md)              | 8 个工程 + 全部业务代码 + 23 个测试      | `build` / `test` 全绿，HTTP 能跑通 | 40–60 分钟 |
| [第 2 篇 · 地图与文档门禁](harness-blog/part-02-agents-docs.md)     | `AGENTS.md` + `docs/` + `check-docs.ps1` | 文档编目 / 链接 / 引用可机器校验   | 30–40 分钟 |
| [第 3 篇 · 架构测试](harness-blog/part-03-architecture-tests.md)    | `Architecture.Tests` + 5 条测试          | 越层依赖立即变红（共 28 个测试）   | 30–40 分钟 |
| [第 4 篇 · lint](harness-blog/part-04-lint.md)                      | `lint.ps1` + 基线 + 自测                 | 新坏味道被拦，存量不阻塞           | 30–40 分钟 |
| [第 5 篇 · TDD 门禁](harness-blog/part-05-tdd.md)                   | `tdd-check.ps1`                          | 新增生产代码没测试即红             | 30–40 分钟 |
| [第 6 篇 · 一键门禁与 CI](harness-blog/part-06-harness-gate.md)     | `harness.ps1` + CI + 文档同步            | 一条命令决定能否合并               | 30–45 分钟 |
| [第 7 篇 · Review 与熵清理](harness-blog/part-07-review-entropy.md) | Review 分级 + 技术债 / 质量分机制        | 体系能长期运转                     | 25–35 分钟 |

全部做完约 **4–5 小时**。建议一次只做一篇，做完提交一次。

---

## 前置要求

| 项         | 要求                                                                               |
| ---------- | ---------------------------------------------------------------------------------- |
| .NET SDK   | 10.0 或更高（所有工程固定 `net10.0`）                                              |
| git        | 任意版本（TDD 门禁依赖 `git status`）                                              |
| PowerShell | Windows PowerShell 5.1 或 PowerShell 7+                                            |
| 操作系统   | Windows 为主；macOS / Linux 也可，文中标出了需要替换的分隔符与命令                 |
| 编辑器     | VS Code / Visual Studio / JetBrains 任选；建议装一个 AI 编码代理体验「Agent 视角」 |

---

## 怎么跟着做

1. **按顺序做**：第 n+1 篇会使用第 n 篇的产物，跳读会缺文件；
2. **每篇结束提交一次**：`git add -A && git commit -m "..."`。第 5 篇的 TDD 门禁依赖「工作区改动」；
3. **不要直接复制整仓**：自己执行命令、自己踩坑，才知道每个门禁为什么存在；
4. **每个红-绿实验都要做**：门禁的价值不在「全绿」，而在「该红的时候真的会红」；
5. **卡住时对照答案册**：[`harness-blog-sample/`](harness-blog-sample/README.md)，但先看报错信息。

> 答案册与正文的对应关系：每篇的「验收清单」就是该篇结束时仓库应达到的状态。
> 如果答案册和你的仓库不一致，以你刚跑通的验收清单为准。

---

## 这套内容的组织原则

- **自包含**：每个文件都给全文，包括 `.csproj` 里的包版本、PowerShell 脚本、CI YAML；
- **可验证**：每个步骤都有「运行什么 → 期望看到什么」，包括故意制造失败的实验；
- **不虚构**：文档只描述已经存在的实现；未实现的能力明确登记为「演进项」；
- **能迁移**：第 7 篇给出一周落地计划，告诉你如何把这套东西搬进真实项目。

---

## 相关仓库

- 代码仓库（文章 + 示例工程）：<https://github.com/matuan-swordsman/harness-blog>
- 示例工程入口：[`harness-blog-sample/README.md`](harness-blog-sample/README.md)
- 系列总览：[`harness-blog/README.md`](harness-blog/README.md)

发现文章跑不通、命令有误，或想补充某一篇：欢迎在代码仓库提 Issue / PR。
