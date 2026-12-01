# 第 3 篇：把分层变成机器可执行的断言（架构测试）

> 系列导航：[总览](README.md) · [上一篇](part-02-agents-docs.md) · [下一篇](part-04-lint.md)
>
> **本篇起点**：第 2 篇结束时的仓库（有 AGENTS.md、docs、check-docs 门禁，23 个测试）。
> **本篇终点**：新增一个不引用任何工程的测试项目 `HarnessLab.Architecture.Tests`，
> 用 5 条测试锁死「谁依赖谁」。全仓测试变成 **28 个**；故意越层时，测试当场变红。
> **预计耗时**：30–40 分钟。

---

## 1. 问题：文档管不住依赖漂移

第 1 篇约定「Application 只能依赖 Domain」，第 2 篇把它写进了 `docs/architecture.md`。
但文档只是承诺，不是执行：

- 某个赶工的晚上，有人给 `Application` 加了 `Infrastructure` 引用，`dotnet build` 照样成功；
- Agent 的默认策略是「哪里方便引哪里」，几周后依赖图就成一团乱麻；
- 等到想重构时，才发现底层被上层反向依赖，牵一发动全身。

对策很直接：**把依赖矩阵写成一个测试**。测试工程本身不引用任何生产工程（避免把自己卷进依赖图），
只用 `System.Xml.Linq` 解析各 `.csproj` 的 `ProjectReference`，再和一份白名单比对。

```
白名单（人维护，与 docs/architecture.md 一一对应）
        │
        ▼
解析 src/**/*.csproj ──► 比对 ──► 有未登记引用？ ──► 测试失败（红）
        ▲
解析 tests/**/*.csproj ──► 比对 ──► 有跨层引用？   ──► 测试失败（红）
```

---

## 2. 创建架构测试工程

```bash
dotnet new xunit -n HarnessLab.Architecture.Tests -o tests/HarnessLab.Architecture.Tests -f net10.0
dotnet sln add tests/HarnessLab.Architecture.Tests/HarnessLab.Architecture.Tests.csproj
```

然后删掉模板测试文件：

```powershell
Remove-Item tests/HarnessLab.Architecture.Tests/UnitTest1.cs
```

**不要**给这个工程添加任何 `ProjectReference`。
它通过读取文件系统上的 `.csproj` 来工作，一旦引用了生产工程，就会把自己也变成依赖图的一部分，
既可能掩盖循环依赖，也会让「测试工程允许引用什么」这条规则出现例外。

---

## 3. 写测试：三件事

新文件 `tests/HarnessLab.Architecture.Tests/DependencyMatrixTests.cs`，完整内容：

```csharp
using System.Text.RegularExpressions;
using System.Xml.Linq;

namespace HarnessLab.Architecture.Tests;

/// <summary>
/// 依赖矩阵机械门禁（真源与 docs/architecture.md 一一对应）。
/// 通过解析各 .csproj 的 ProjectReference，强制"入口 → 业务层"的单向依赖。
/// </summary>
public class DependencyMatrixTests
{
    // src 生产工程：key 工程 -> 允许依赖的生产工程（不含自身）。
    private static readonly IReadOnlyDictionary<string, string[]> SrcAllowed = new Dictionary<string, string[]>
    {
        ["HarnessLab.Domain"] = Array.Empty<string>(),
        ["HarnessLab.Application"] = ["HarnessLab.Domain"],
        ["HarnessLab.Infrastructure"] = ["HarnessLab.Domain"],
        ["HarnessLab.WebApi"] = ["HarnessLab.Application", "HarnessLab.Infrastructure"],
    };

    // tests 测试工程：key 测试工程 -> 允许引用的生产工程。
    // 约定：测试工程只引用"被测对象"对应的生产工程，禁止跨层测试耦合。
    private static readonly IReadOnlyDictionary<string, string[]> TestAllowed = new Dictionary<string, string[]>
    {
        ["HarnessLab.Domain.Tests"] = ["HarnessLab.Domain"],
        ["HarnessLab.Application.Tests"] = ["HarnessLab.Application", "HarnessLab.Domain"],
        ["HarnessLab.Infrastructure.Tests"] = ["HarnessLab.Infrastructure", "HarnessLab.Domain"],
        ["HarnessLab.WebApi.Tests"] = ["HarnessLab.WebApi"],
        ["HarnessLab.Architecture.Tests"] = Array.Empty<string>(),
    };

    private static readonly string RepoRoot = FindRepoRoot();

    [Fact]
    public void EverySrcProject_IsCoveredByMatrix()
    {
        var uncovered = EnumerateProjectsIn(Path.Combine(RepoRoot, "src"))
            .Select(ProjectNameFromFile)
            .Where(name => !SrcAllowed.ContainsKey(name))
            .ToList();

        Assert.True(uncovered.Count == 0,
            "以下生产工程未在依赖矩阵登记（新增工程必须登记，见 docs/architecture.md）：\n" + string.Join("\n", uncovered));
    }

    [Fact]
    public void EveryTestProject_IsCoveredByMatrix()
    {
        var uncovered = EnumerateProjectsIn(Path.Combine(RepoRoot, "tests"))
            .Select(ProjectNameFromFile)
            .Where(name => !TestAllowed.ContainsKey(name))
            .ToList();

        Assert.True(uncovered.Count == 0,
            "以下测试工程未在测试依赖矩阵登记：\n" + string.Join("\n", uncovered));
    }

    [Fact]
    public void EverySrcProjectReference_IsAllowedByMatrix()
    {
        var violations = AssertAllowedReferences(SrcAllowed, Path.Combine(RepoRoot, "src"));

        Assert.True(violations.Count == 0,
            "生产工程存在未登记的 ProjectReference：\n" + string.Join("\n", violations));
    }

    [Fact]
    public void EveryTestProjectReference_IsAllowedByMatrix()
    {
        var violations = AssertAllowedReferences(TestAllowed, Path.Combine(RepoRoot, "tests"));

        Assert.True(violations.Count == 0,
            "测试工程存在跨层/未登记的 ProjectReference：\n" + string.Join("\n", violations));
    }

    [Fact]
    public void SrcNamespaces_MustStartWithProjectName()
    {
        var violations = new List<string>();

        foreach (var projectFile in EnumerateProjectsIn(Path.Combine(RepoRoot, "src")))
        {
            var projectName = ProjectNameFromFile(projectFile);
            var projectDir = Path.GetDirectoryName(projectFile)!;

            foreach (var csFile in Directory.EnumerateFiles(projectDir, "*.cs", SearchOption.AllDirectories))
            {
                if (IsBuildArtifact(csFile))
                {
                    continue;
                }

                var match = Regex.Match(File.ReadAllText(csFile), @"\bnamespace\s+([\w.]+)");
                if (!match.Success)
                {
                    continue;
                }

                var ns = match.Groups[1].Value;
                if (!ns.StartsWith(projectName + ".", StringComparison.Ordinal) && ns != projectName)
                {
                    violations.Add($"{Path.GetFileName(csFile)} 的命名空间 {ns} 必须以工程名 {projectName} 为前缀");
                }
            }
        }

        Assert.True(violations.Count == 0,
            "命名空间前缀违规：\n" + string.Join("\n", violations));
    }

    private static List<string> AssertAllowedReferences(
        IReadOnlyDictionary<string, string[]> allowed,
        string projectsRoot)
    {
        var violations = new List<string>();

        foreach (var projectFile in EnumerateProjectsIn(projectsRoot))
        {
            var projectName = ProjectNameFromFile(projectFile);
            var allowedSet = allowed[projectName];
            var references = ParseProjectReferences(projectFile);

            foreach (var reference in references)
            {
                if (reference == projectName)
                {
                    continue; // 自引用
                }

                if (!allowedSet.Contains(reference))
                {
                    violations.Add($"{projectName} 不允许依赖 {reference}");
                }
            }
        }

        return violations;
    }

    private static IEnumerable<string> EnumerateProjectsIn(string root) =>
        Directory.Exists(root)
            ? Directory.EnumerateFiles(root, "*.csproj", SearchOption.AllDirectories)
                .Where(p => !IsBuildArtifact(p))
            : Enumerable.Empty<string>();

    private static bool IsBuildArtifact(string path)
    {
        var normalized = path.Replace('\\', '/');
        return normalized.Contains("/obj/") || normalized.Contains("/bin/");
    }

    private static string ProjectNameFromFile(string projectFile) =>
        Path.GetFileNameWithoutExtension(projectFile);

    private static IEnumerable<string> ParseProjectReferences(string projectFile)
    {
        var document = XDocument.Load(projectFile);
        return document.Descendants()
            .Where(e => e.Name.LocalName == "ProjectReference")
            .Select(e => Path.GetFileNameWithoutExtension(e.Attribute("Include")!.Value));
    }

    private static string FindRepoRoot()
    {
        var directory = new DirectoryInfo(AppContext.BaseDirectory);
        while (directory is not null)
        {
            if (File.Exists(Path.Combine(directory.FullName, "HarnessLab.sln")))
            {
                return directory.FullName;
            }

            directory = directory.Parent;
        }

        throw new InvalidOperationException("未找到 HarnessLab.sln，无法定位仓库根目录");
    }
}
```

这 5 条测试分别在守什么：

| 测试                                          | 守住的规则                                                         |
| --------------------------------------------- | ------------------------------------------------------------------ |
| `EverySrcProject_IsCoveredByMatrix`           | `src/` 下新建了工程却没登记 → 红                                   |
| `EveryTestProject_IsCoveredByMatrix`          | `tests/` 下新建了工程却没登记 → 红                                 |
| `EverySrcProjectReference_IsAllowedByMatrix`  | 生产工程出现未登记 / 反向 / 跨层引用 → 红                          |
| `EveryTestProjectReference_IsAllowedByMatrix` | 测试工程跨层耦合（如 `Application.Tests` 引 `Infrastructure`）→ 红 |
| `SrcNamespaces_MustStartWithProjectName`      | 命名空间与工程名漂移 → 红                                          |

> 跨平台说明：`IsBuildArtifact` 先把 `\` 统一成 `/`，再判断 `/obj/`、`/bin/`，
> 因此 Windows / macOS / Linux 都能正确排除构建产物。

---

## 4. 运行：全绿

```bash
dotnet test tests/HarnessLab.Architecture.Tests
```

预期：

```
Passed!  - Failed:     0, Passed:     5, Skipped:     0, Total:     5
```

再跑全仓：

```bash
dotnet test HarnessLab.sln
```

现在总计 **28** 个测试通过（23 + 5）。

---

## 5. 红-绿实验：它真的能拦住越层吗

**第一步：制造一次越层。** 让应用层依赖基础设施层（白名单里没有这条）：

```bash
dotnet add src/HarnessLab.Application reference src/HarnessLab.Infrastructure
```

**第二步：跑架构测试。**

```bash
dotnet test tests/HarnessLab.Architecture.Tests
```

预期失败：

```
Failed!  - Failed:     1, Passed:     4, Skipped:     0, Total:     5
```

失败用例 `EverySrcProjectReference_IsAllowedByMatrix` 的消息是：

```
生产工程存在未登记的 ProjectReference：
HarnessLab.Application 不允许依赖 HarnessLab.Infrastructure
```

注意：这次失败发生在**测试断言**里，不是编译错误——因为 Application 并没有真的使用 Infrastructure 的类型。
这正是我们想要的：依赖方向本身是纪律，不取决于「有没有用到」。

**第三步：撤销违规。** 打开 `src/HarnessLab.Application/HarnessLab.Application.csproj`，
删掉这一行（不要用「改白名单」的方式绕过）：

```xml
<ProjectReference Include="..\HarnessLab.Infrastructure\HarnessLab.Infrastructure.csproj" />
```

再跑一次：

```bash
dotnet test tests/HarnessLab.Architecture.Tests
```

恢复 5 个通过。

> 如果此时你想「干脆把这条依赖加进白名单」——可以，但那是架构决策：
> 必须同时改 `docs/architecture.md`、说明理由，并走「必须人工 Review」。
> 门禁不是禁止变更，而是禁止**悄悄**变更。

---

## 6. 同步文档：让矩阵只有一个真相

架构测试的白名单和 `docs/architecture.md` 必须互为镜像。现在补上两份文档的更新。

### 6.1 在 `docs/architecture.md` 中标注真源

把这一节的开头：

```markdown
## 依赖规则

> 新增工程 / 调整依赖边界时：先改文档并说明理由 → 同步更新依赖矩阵的真源 → 测试通过。
```

替换为：

```markdown
## 依赖规则（机械强制）

> 真源实现：[tests/HarnessLab.Architecture.Tests/DependencyMatrixTests.cs](../tests/HarnessLab.Architecture.Tests/DependencyMatrixTests.cs)
> 新增工程 / 调整依赖边界时：先改白名单并说明理由 → 同步更新本文档 → 测试通过。**Agent 无法悄悄越层。**
```

并在「测试工程依赖矩阵」表中补一行：

```markdown
| `HarnessLab.Architecture.Tests` | （无，只解析 csproj） |
```

### 6.2 在 `docs/QUALITY_SCORE.md` 中补上分层质量

在 `## 文档新鲜度` 之前插入：

```markdown
## 分层质量

| 层                        | 依赖合规      | 测试覆盖                      | 备注              |
| ------------------------- | ------------- | ----------------------------- | ----------------- |
| HarnessLab.Domain         | ✓（架构测试） | ✓（Domain.Tests）             | 状态机规则集中    |
| HarnessLab.Application    | ✓（架构测试） | ✓（Application.Tests + 替身） | 不依赖 EF         |
| HarnessLab.Infrastructure | ✓（架构测试） | ✓（Infrastructure.Tests）     | InMemory Provider |
| HarnessLab.WebApi         | ✓（架构测试） | ✓（WebApi.Tests 端到端）      | Composition Root  |
```

### 6.3 验证文档门禁

```powershell
powershell -ExecutionPolicy Bypass -File scripts/check-docs.ps1
```

预期仍然全绿。注意这次新增的链接 `../tests/HarnessLab.Architecture.Tests/DependencyMatrixTests.cs`
是真实存在的文件——如果测试工程还没建就写这条链接，check-docs 会立刻报死链。
**这就是「先有实现、再写文档中的路径」的边界，也是两个门禁互相咬合的地方。**

---

## 7. 验收清单

- [ ] `tests/HarnessLab.Architecture.Tests` 存在，且**没有**任何 ProjectReference
- [ ] `dotnet test HarnessLab.sln` 共 28 个测试通过
- [ ] 亲手制造一次 `Application → Infrastructure` 越层，看到红；删掉引用后恢复绿
- [ ] `docs/architecture.md` 的真源链接有效，`docs/QUALITY_SCORE.md` 有分层质量表
- [ ] `check-docs.ps1` 仍然通过
- [ ] 能解释：为什么架构测试工程不允许引用生产工程

---

## 8. 提交

```bash
git add -A
git commit -m "test: enforce dependency matrix with architecture tests"
```

下一篇：给代码风格装红绿灯——`lint.ps1`。它会把 `CODING_STANDARDS.md` 里的禁止项变成
「一条正则 + 一句 Fix 指引」，并且用基线机制让历史债不阻塞新代码。
