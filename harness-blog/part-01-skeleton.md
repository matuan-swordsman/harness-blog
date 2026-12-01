# 第 1 篇：从空目录搭出一个能跑的四层 WebAPI

> 系列导航：[总览](README.md) · 下一篇：[第 2 篇 · 给 Agent 一张地图](part-02-agents-docs.md)
>
> **本篇起点**：一个空目录。
> **本篇终点**：`dotnet build` 通过、`dotnet test` 通过（23 个测试）、`dotnet run` 后能用 HTTP 走完「创建 → 开始 → 完成」。
> **预计耗时**：40–60 分钟。

---

## 0. 这套博客怎么用

这不是「源码导读」。正文会给出**每一个文件的完整内容**，你只需要新建目录、执行命令、把代码贴进对应文件。
你不需要提前拥有任何源码；配套的 `harness-blog-sample/` 只是**答案册**，卡住时用来对照，不是前置条件。

我们要搭的东西叫 **Harness（支撑结构）**：把「团队希望代码遵守的纪律」从口头约定，变成仓库里机器可执行的测试、脚本和地图。
七篇文章就是一张施工顺序表：

| 篇                                 | 你亲手加上的东西                         | 加完之后仓库的样子                    |
| ---------------------------------- | ---------------------------------------- | ------------------------------------- |
| 1（本篇）                          | 4 个生产工程 + 4 个测试工程 + 23 个测试  | `build` / `test` 全绿，API 能跑       |
| [2](part-02-agents-docs.md)        | `AGENTS.md` + `docs/` + `check-docs.ps1` | 文档编目与链接可被机器检查            |
| [3](part-03-architecture-tests.md) | 架构测试工程                             | 谁越层依赖，测试立刻变红（28 个测试） |
| [4](part-04-lint.md)               | `lint.ps1` + 基线                        | 新的坏味道一出现就被拦                |
| [5](part-05-tdd.md)                | `tdd-check.ps1`                          | 新增生产代码没有配对测试就被拦        |
| [6](part-06-harness-gate.md)       | `harness.ps1` + CI                       | 一条命令给出「能否合并」              |
| [7](part-07-review-entropy.md)     | Review 分级 + 熵清理机制                 | 体系能长期运转，而不是三周后废弃      |

为什么不先把功能写全？因为后面所有门禁都需要一个**能编译、能测试、能运行**的载体。
本篇的 Todo API 只是载体，重点是它的**形状**：分层单向依赖、规则在领域层、入口层只做组装。

---

## 1. 准备环境

### 1.1 检查工具

```bash
dotnet --list-sdks
git --version
```

要求：

- .NET SDK **10.0 或更高**（本篇所有工程的目标框架固定为 `net10.0`）；
- git 任意版本（第 5 篇的 TDD 门禁依赖 `git status`）；
- PowerShell 5.1 或 PowerShell 7+（第 2 篇起会写 `.ps1` 脚本）。

> 如果你装的是 SDK 11：模板默认目标框架会变成 `net11.0`，
> 所以下面每条 `dotnet new` 都带 `-f net10.0`。漏掉它，第 4 步安装 EF Core 10 时会报 `NU1202`。
> SDK 10 默认就是 `net10.0`，显式带上 `-f` 不会有副作用。

### 1.2 创建练习目录

```bash
mkdir HarnessLab
cd HarnessLab
git init
```

> 为什么一开始就 `git init`：第 5 篇的门禁靠 `git status --porcelain` 判断「哪些文件是新增 / 修改」。
> 也不要把 `HarnessLab` 建在另一个 git 仓库的子目录里——脚本检测到根目录不是独立仓库时会主动跳过检查，并打印原因。

---

## 2. 创建解决方案与八个工程

### 2.1 解决方案

```bash
dotnet new sln -n HarnessLab --format sln
```

说明：

- `--format sln` 强制生成经典 `HarnessLab.sln`。SDK 10+ 的 `dotnet new sln` 默认可能是 `.slnx`，后续脚本按 `.sln` 命名；
- `--format` 在 SDK 10+ 均可用；后续脚本按 `HarnessLab.sln` 命名，不要改名。

### 2.2 四个生产工程

```bash
dotnet new classlib -n HarnessLab.Domain -o src/HarnessLab.Domain -f net10.0
dotnet new classlib -n HarnessLab.Application -o src/HarnessLab.Application -f net10.0
dotnet new classlib -n HarnessLab.Infrastructure -o src/HarnessLab.Infrastructure -f net10.0
dotnet new webapi -n HarnessLab.WebApi -o src/HarnessLab.WebApi -f net10.0 --use-controllers --no-https
```

> 模板会顺带生成 Swagger / OpenAPI（不同 SDK 版本可能是 Swashbuckle 或 Microsoft.AspNetCore.OpenApi），
> 并在 `Program.cs` 里引用它。本系列不使用它，但**现在不要删包**——删了 `Program.cs` 会编译不过。
> 第 9 步覆盖 `Program.cs` 之后，再按那里的说明删除这条 `PackageReference`。

四个工程的职责与允许依赖（这张表就是第 3 篇要被架构测试锁死的矩阵）：

| 层       | 工程                        | 职责                   | 允许依赖                        |
| -------- | --------------------------- | ---------------------- | ------------------------------- |
| 领域     | `HarnessLab.Domain`         | 实体、状态机、仓储接口 | 无                              |
| 应用     | `HarnessLab.Application`    | 用例编排、DTO          | `Domain`                        |
| 基础设施 | `HarnessLab.Infrastructure` | EF Core 实现           | `Domain`                        |
| 入口     | `HarnessLab.WebApi`         | DI 组装 + 控制器       | `Application`、`Infrastructure` |

### 2.3 四个测试工程

```bash
dotnet new xunit -n HarnessLab.Domain.Tests -o tests/HarnessLab.Domain.Tests -f net10.0
dotnet new xunit -n HarnessLab.Application.Tests -o tests/HarnessLab.Application.Tests -f net10.0
dotnet new xunit -n HarnessLab.Infrastructure.Tests -o tests/HarnessLab.Infrastructure.Tests -f net10.0
dotnet new xunit -n HarnessLab.WebApi.Tests -o tests/HarnessLab.WebApi.Tests -f net10.0
```

### 2.4 全部加入解决方案

在 `HarnessLab` 根目录执行（PowerShell）：

```powershell
Get-ChildItem -Path src,tests -Recurse -Filter *.csproj | ForEach-Object { dotnet sln add $_.FullName }
```

### 2.5 确认骨架

```bash
dotnet build HarnessLab.sln
```

预期结尾出现 `Build succeeded.`。
此时还没有业务代码，只有模板生成的 `Class1.cs` / `UnitTest1.cs` / `WeatherForecast.cs`。

---

## 3. 按依赖方向加引用

```bash
dotnet add src/HarnessLab.Application reference src/HarnessLab.Domain
dotnet add src/HarnessLab.Infrastructure reference src/HarnessLab.Domain
dotnet add src/HarnessLab.WebApi reference src/HarnessLab.Application src/HarnessLab.Infrastructure
```

测试工程只引用「被测对象」：

```bash
dotnet add tests/HarnessLab.Domain.Tests reference src/HarnessLab.Domain
dotnet add tests/HarnessLab.Application.Tests reference src/HarnessLab.Application src/HarnessLab.Domain
dotnet add tests/HarnessLab.Infrastructure.Tests reference src/HarnessLab.Infrastructure src/HarnessLab.Domain
dotnet add tests/HarnessLab.WebApi.Tests reference src/HarnessLab.WebApi
```

> `Application.Tests` 故意**不引用** `Infrastructure`。它验证的是应用层编排逻辑，
> 应该用测试替身（第 7 步的 `InMemoryTodoRepository`），而不是把 EF 拉进来。
> 这条纪律在第 3 篇会由架构测试机械强制。

---

## 4. 安装两个包（踩坑预警）

```bash
dotnet add src/HarnessLab.Infrastructure package Microsoft.EntityFrameworkCore.InMemory --version 10.0.15
dotnet add tests/HarnessLab.WebApi.Tests package Microsoft.AspNetCore.Mvc.Testing --version 10.0.15
```

两个注意点：

1. **必须给版本号**。`dotnet add package X` 不带版本会装最新版（可能是 11.x），
   而新包往往只支持 `net11.0`，对本篇的 `net10.0` 工程直接报 `NU1202`；
2. 记住这条教训：**包版本要跟随目标框架**。第 6 篇的 `security` 阶段就是要把这类问题机器化。

---

## 5. 清掉模板文件，补上仓库基础设施

```powershell
Remove-Item src/HarnessLab.Domain/Class1.cs
Remove-Item src/HarnessLab.Application/Class1.cs
Remove-Item src/HarnessLab.Infrastructure/Class1.cs
Remove-Item src/HarnessLab.WebApi/WeatherForecast.cs
Remove-Item src/HarnessLab.WebApi/Controllers/WeatherForecastController.cs
Get-ChildItem tests -Recurse -Filter UnitTest1.cs | Remove-Item
```

### 5.1 `HarnessLab/.gitignore`

```gitignore
# ---- .NET 构建产物 ----
bin/
obj/
*.user
*.suo

# ---- 测试结果与覆盖率 ----
test-results/
coverage*.xml

# ---- IDE / 编辑器 ----
.vs/
.vscode/
.idea/

# ---- 日志 / 临时 ----
*.log
*.tmp

# ---- OS ----
Thumbs.db
.DS_Store
```

### 5.2 `HarnessLab/.editorconfig`

```ini
# HarnessLab 示例：最小 .editorconfig（配合第 6 篇的 format 阶段）
root = true

[*.cs]
# CS1591: 缺少公共可见成员 XML 注释 —— 示例工程暂不强制文档注释
dotnet_diagnostic.CS1591.severity = silent
```

---

## 6. 领域层：规则长在最里面

先写规则，再写测试锁住它。这是后面 TDD 门禁能成立的前提：
规则越靠里，测试越小、越快、越不受 HTTP / 数据库细节污染。

### 6.1 `src/HarnessLab.Domain/Todos/TodoStatus.cs`

```csharp
namespace HarnessLab.Domain.Todos;

/// <summary>
/// 任务生命周期状态。
/// 状态机：Pending → InProgress → Done（单向，不可回退）。
/// </summary>
public enum TodoStatus
{
    Pending = 0,
    InProgress = 1,
    Done = 2,
}
```

### 6.2 `src/HarnessLab.Domain/Todos/TodoItem.cs`

```csharp
namespace HarnessLab.Domain.Todos;

/// <summary>
/// 任务聚合根：把"状态流转"的领域规则集中在这里，
/// 而不是散落在 Service / Controller 里（便于用领域测试锁定规则）。
/// </summary>
public sealed class TodoItem
{
    public Guid Id { get; private set; }

    public string Title { get; private set; }

    public TodoStatus Status { get; private set; }

    public DateTimeOffset CreatedAtUtc { get; private set; }

    public DateTimeOffset? CompletedAtUtc { get; private set; }

    // 私有构造：只能通过 Create() / EF 反序列化创建，防止外部绕过不变量。
    private TodoItem()
    {
        Title = string.Empty;
    }

    public static TodoItem Create(string title)
    {
        if (string.IsNullOrWhiteSpace(title))
        {
            throw new ArgumentException("标题不能为空", nameof(title));
        }

        return new TodoItem
        {
            Id = Guid.NewGuid(),
            Title = title.Trim(),
            Status = TodoStatus.Pending,
            CreatedAtUtc = DateTimeOffset.UtcNow,
        };
    }

    public void Start()
    {
        if (Status == TodoStatus.Done)
        {
            throw new InvalidOperationException("已完成的任务不能再次开始");
        }

        if (Status == TodoStatus.InProgress)
        {
            return; // 幂等
        }

        Status = TodoStatus.InProgress;
    }

    public void Complete()
    {
        if (Status == TodoStatus.Done)
        {
            return; // 幂等
        }

        if (Status == TodoStatus.Pending)
        {
            throw new InvalidOperationException("待处理的任务必须先 Start 才能 Complete");
        }

        Status = TodoStatus.Done;
        CompletedAtUtc = DateTimeOffset.UtcNow;
    }
}
```

### 6.3 `src/HarnessLab.Domain/Todos/ITodoRepository.cs`

```csharp
namespace HarnessLab.Domain.Todos;

/// <summary>
/// 仓储接口：属于 Domain 层（依赖倒置），具体实现放 Infrastructure 层。
/// </summary>
public interface ITodoRepository
{
    Task<TodoItem?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);

    Task<IReadOnlyList<TodoItem>> ListAsync(CancellationToken cancellationToken = default);

    Task AddAsync(TodoItem item, CancellationToken cancellationToken = default);

    Task UpdateAsync(TodoItem item, CancellationToken cancellationToken = default);
}
```

### 6.4 `tests/HarnessLab.Domain.Tests/TodoItemTests.cs`

```csharp
using HarnessLab.Domain.Todos;

namespace HarnessLab.Domain.Tests;

public class TodoItemTests
{
    [Fact]
    public void Create_SetsPendingStatus_TrimsTitle_AndGeneratesId()
    {
        var item = TodoItem.Create("  写博客系列  ");

        Assert.Equal("写博客系列", item.Title);
        Assert.Equal(TodoStatus.Pending, item.Status);
        Assert.NotEqual(Guid.Empty, item.Id);
    }

    [Fact]
    public void Create_WithBlankTitle_Throws()
    {
        Assert.Throws<ArgumentException>(() => TodoItem.Create("   "));
    }

    [Fact]
    public void Start_MovesPending_ToInProgress()
    {
        var item = TodoItem.Create("写文章");

        item.Start();

        Assert.Equal(TodoStatus.InProgress, item.Status);
    }

    [Fact]
    public void Complete_WithoutStart_Throws()
    {
        var item = TodoItem.Create("写文章");

        Assert.Throws<InvalidOperationException>(() => item.Complete());
    }

    [Fact]
    public void Complete_AfterStart_MarksDone_AndRecordsCompletedAt()
    {
        var item = TodoItem.Create("写文章");
        item.Start();

        item.Complete();

        Assert.Equal(TodoStatus.Done, item.Status);
        Assert.NotNull(item.CompletedAtUtc);
    }

    [Fact]
    public void Start_OnDone_Throws()
    {
        var item = TodoItem.Create("写文章");
        item.Start();
        item.Complete();

        Assert.Throws<InvalidOperationException>(() => item.Start());
    }

    [Fact]
    public void Start_OnInProgress_IsIdempotent()
    {
        var item = TodoItem.Create("写文章");
        item.Start();

        item.Start();

        Assert.Equal(TodoStatus.InProgress, item.Status);
    }
}
```

### 6.5 验证

```bash
dotnet test tests/HarnessLab.Domain.Tests
```

预期：

```
Passed!  - Failed:     0, Passed:     7, Skipped:     0, Total:     7
```

---

## 7. 应用层：只编排，不碰 EF / HTTP

### 7.1 `src/HarnessLab.Application/Todos/TodoDtos.cs`

```csharp
using HarnessLab.Domain.Todos;

namespace HarnessLab.Application.Todos;

/// <summary>对外输出的任务 DTO（跨层不直接暴露实体）。</summary>
public sealed record TodoDto(
    Guid Id,
    string Title,
    string Status,
    DateTimeOffset CreatedAtUtc,
    DateTimeOffset? CompletedAtUtc)
{
    public static TodoDto From(TodoItem item) =>
        new(item.Id, item.Title, item.Status.ToString(), item.CreatedAtUtc, item.CompletedAtUtc);
}
```

### 7.2 `src/HarnessLab.Application/Todos/TodoService.cs`

```csharp
using HarnessLab.Domain.Todos;

namespace HarnessLab.Application.Todos;

public interface ITodoService
{
    Task<TodoDto> CreateAsync(string title, CancellationToken cancellationToken = default);

    Task<TodoDto> StartAsync(Guid id, CancellationToken cancellationToken = default);

    Task<TodoDto> CompleteAsync(Guid id, CancellationToken cancellationToken = default);

    Task<IReadOnlyList<TodoDto>> ListAsync(CancellationToken cancellationToken = default);

    Task<TodoDto?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);
}

/// <summary>
/// 用例编排层：只依赖 Domain 的接口与模型，不碰 EF / HTTP。
/// </summary>
public sealed class TodoService : ITodoService
{
    private readonly ITodoRepository _repository;

    public TodoService(ITodoRepository repository) => _repository = repository;

    public async Task<TodoDto> CreateAsync(string title, CancellationToken cancellationToken = default)
    {
        var item = TodoItem.Create(title);
        await _repository.AddAsync(item, cancellationToken);
        return TodoDto.From(item);
    }

    public async Task<TodoDto> StartAsync(Guid id, CancellationToken cancellationToken = default)
    {
        var item = await GetOrThrowAsync(id, cancellationToken);
        item.Start();
        await _repository.UpdateAsync(item, cancellationToken);
        return TodoDto.From(item);
    }

    public async Task<TodoDto> CompleteAsync(Guid id, CancellationToken cancellationToken = default)
    {
        var item = await GetOrThrowAsync(id, cancellationToken);
        item.Complete();
        await _repository.UpdateAsync(item, cancellationToken);
        return TodoDto.From(item);
    }

    public async Task<IReadOnlyList<TodoDto>> ListAsync(CancellationToken cancellationToken = default)
    {
        var items = await _repository.ListAsync(cancellationToken);
        return items.Select(TodoDto.From).ToList();
    }

    public async Task<TodoDto?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default)
    {
        var item = await _repository.GetByIdAsync(id, cancellationToken);
        return item is null ? null : TodoDto.From(item);
    }

    private async Task<TodoItem> GetOrThrowAsync(Guid id, CancellationToken cancellationToken) =>
        await _repository.GetByIdAsync(id, cancellationToken)
        ?? throw new KeyNotFoundException($"任务不存在：{id}");
}
```

### 7.3 `tests/HarnessLab.Application.Tests/TestDoubles/InMemoryTodoRepository.cs`

```csharp
using HarnessLab.Domain.Todos;

namespace HarnessLab.Application.Tests.TestDoubles;

/// <summary>测试替身：让应用层测试不依赖 EF，保持"被测对象只依赖接口"的纯度。</summary>
internal sealed class InMemoryTodoRepository : ITodoRepository
{
    private readonly Dictionary<Guid, TodoItem> _items = new();

    public Task<TodoItem?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default) =>
        Task.FromResult(_items.TryGetValue(id, out var item) ? item : null);

    public Task<IReadOnlyList<TodoItem>> ListAsync(CancellationToken cancellationToken = default) =>
        Task.FromResult<IReadOnlyList<TodoItem>>(
            _items.Values.OrderBy(x => x.CreatedAtUtc).ToList());

    public Task AddAsync(TodoItem item, CancellationToken cancellationToken = default)
    {
        _items[item.Id] = item;
        return Task.CompletedTask;
    }

    public Task UpdateAsync(TodoItem item, CancellationToken cancellationToken = default)
    {
        _items[item.Id] = item;
        return Task.CompletedTask;
    }
}
```

### 7.4 `tests/HarnessLab.Application.Tests/TodoServiceTests.cs`

```csharp
using HarnessLab.Application.Tests.TestDoubles;
using HarnessLab.Application.Todos;
using HarnessLab.Domain.Todos;

namespace HarnessLab.Application.Tests;

public class TodoServiceTests
{
    private readonly TodoService _service;
    private readonly InMemoryTodoRepository _repository = new();

    public TodoServiceTests() => _service = new TodoService(_repository);

    [Fact]
    public async Task CreateAsync_PersistsPendingTodo()
    {
        var dto = await _service.CreateAsync(" 买牛奶 ");

        Assert.Equal("买牛奶", dto.Title);
        Assert.Equal(TodoStatus.Pending.ToString(), dto.Status);

        var stored = await _repository.GetByIdAsync(dto.Id);
        Assert.NotNull(stored);
    }

    [Fact]
    public async Task StartAsync_MovesTodoToInProgress()
    {
        var created = await _service.CreateAsync("开始任务");

        var dto = await _service.StartAsync(created.Id);

        Assert.Equal(TodoStatus.InProgress.ToString(), dto.Status);
    }

    [Fact]
    public async Task CompleteAsync_WithoutStart_Throws()
    {
        var created = await _service.CreateAsync("直接完成");

        await Assert.ThrowsAsync<InvalidOperationException>(() => _service.CompleteAsync(created.Id));
    }

    [Fact]
    public async Task StartThenComplete_MarksDone()
    {
        var created = await _service.CreateAsync("正常流程");
        await _service.StartAsync(created.Id);

        var done = await _service.CompleteAsync(created.Id);

        Assert.Equal(TodoStatus.Done.ToString(), done.Status);
        Assert.NotNull(done.CompletedAtUtc);
    }

    [Fact]
    public async Task OperateOnUnknownId_ThrowsKeyNotFound()
    {
        var unknownId = Guid.NewGuid();

        await Assert.ThrowsAsync<KeyNotFoundException>(() => _service.StartAsync(unknownId));
    }

    [Fact]
    public async Task GetByIdAsync_ReturnsExistingTodo()
    {
        var created = await _service.CreateAsync("查询");

        var dto = await _service.GetByIdAsync(created.Id);

        Assert.NotNull(dto);
        Assert.Equal(created.Id, dto.Id);
    }

    [Fact]
    public async Task GetByIdAsync_ForUnknownId_ReturnsNull()
    {
        var dto = await _service.GetByIdAsync(Guid.NewGuid());

        Assert.Null(dto);
    }
}
```

### 7.5 验证

```bash
dotnet test tests/HarnessLab.Application.Tests
```

预期 `Passed: 7`。

---

## 8. 基础设施层：用 EF Core InMemory 兜住数据访问

示例不依赖真实数据库。InMemory Provider 让「HTTP → 应用 → 领域 → 仓储」整条链路都能跑，
同时不引入 docker / 连接字符串这些额外变量。

### 8.1 `src/HarnessLab.Infrastructure/Persistence/HarnessLabDbContext.cs`

```csharp
using HarnessLab.Domain.Todos;
using Microsoft.EntityFrameworkCore;

namespace HarnessLab.Infrastructure.Persistence;

/// <summary>
/// EF Core 数据上下文。示例使用 InMemory provider，无需真实数据库即可跑通全链路。
/// </summary>
public sealed class HarnessLabDbContext : DbContext
{
    public HarnessLabDbContext(DbContextOptions<HarnessLabDbContext> options) : base(options)
    {
    }

    public DbSet<TodoItem> Todos => Set<TodoItem>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<TodoItem>(entity =>
        {
            entity.HasKey(x => x.Id);
            entity.Property(x => x.Title).IsRequired().HasMaxLength(200);
            entity.Property(x => x.Status).HasConversion<string>();
        });

        base.OnModelCreating(modelBuilder);
    }
}
```

### 8.2 `src/HarnessLab.Infrastructure/Persistence/TodoRepository.cs`

```csharp
using HarnessLab.Domain.Todos;
using Microsoft.EntityFrameworkCore;

namespace HarnessLab.Infrastructure.Persistence;

public sealed class TodoRepository : ITodoRepository
{
    private readonly HarnessLabDbContext _db;

    public TodoRepository(HarnessLabDbContext db) => _db = db;

    public Task<TodoItem?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default) =>
        _db.Todos.AsNoTracking().SingleOrDefaultAsync(x => x.Id == id, cancellationToken);

    public async Task<IReadOnlyList<TodoItem>> ListAsync(CancellationToken cancellationToken = default)
    {
        var items = await _db.Todos
            .AsNoTracking()
            .OrderBy(x => x.CreatedAtUtc)
            .ToListAsync(cancellationToken);
        return items;
    }

    public async Task AddAsync(TodoItem item, CancellationToken cancellationToken = default)
    {
        await _db.Todos.AddAsync(item, cancellationToken);
        await _db.SaveChangesAsync(cancellationToken);
    }

    public async Task UpdateAsync(TodoItem item, CancellationToken cancellationToken = default)
    {
        _db.Todos.Update(item);
        await _db.SaveChangesAsync(cancellationToken);
    }
}
```

### 8.3 `tests/HarnessLab.Infrastructure.Tests/TodoRepositoryTests.cs`

```csharp
using HarnessLab.Domain.Todos;
using HarnessLab.Infrastructure.Persistence;
using Microsoft.EntityFrameworkCore;

namespace HarnessLab.Infrastructure.Tests;

public class TodoRepositoryTests
{
    private static HarnessLabDbContext CreateDbContext()
    {
        var options = new DbContextOptionsBuilder<HarnessLabDbContext>()
            .UseInMemoryDatabase($"repo-tests-{Guid.NewGuid():N}")
            .Options;
        return new HarnessLabDbContext(options);
    }

    [Fact]
    public async Task AddAsync_Then_ListAsync_ReturnsPersistedItem()
    {
        await using var db = CreateDbContext();
        var repository = new TodoRepository(db);

        await repository.AddAsync(TodoItem.Create("写博客系列"));

        var items = await repository.ListAsync();
        var item = Assert.Single(items);
        Assert.Equal("写博客系列", item.Title);
        Assert.Equal(TodoStatus.Pending, item.Status);
    }

    [Fact]
    public async Task UpdateAsync_PersistsStateChange()
    {
        await using var db = CreateDbContext();
        var repository = new TodoRepository(db);
        var item = TodoItem.Create("改状态");
        await repository.AddAsync(item);

        item.Start();
        await repository.UpdateAsync(item);

        var reloaded = await repository.GetByIdAsync(item.Id);
        Assert.NotNull(reloaded);
        Assert.Equal(TodoStatus.InProgress, reloaded.Status);
    }

    [Fact]
    public async Task GetByIdAsync_ForUnknownId_ReturnsNull()
    {
        await using var db = CreateDbContext();
        var repository = new TodoRepository(db);

        var item = await repository.GetByIdAsync(Guid.NewGuid());

        Assert.Null(item);
    }
}
```

### 8.4 验证

```bash
dotnet test tests/HarnessLab.Infrastructure.Tests
```

预期 `Passed: 3`。

---

## 9. 入口层：Composition Root + 薄控制器

### 9.1 `src/HarnessLab.WebApi/Program.cs`

用下面的内容**覆盖**模板生成的 `Program.cs`：

```csharp
using HarnessLab.Application.Todos;
using HarnessLab.Domain.Todos;
using HarnessLab.Infrastructure.Persistence;
using Microsoft.EntityFrameworkCore;

// Composition Root：一切依赖在此组装（唯一允许"认识所有层"的地方）。
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddScoped<ITodoService, TodoService>();
builder.Services.AddScoped<ITodoRepository, TodoRepository>();
builder.Services.AddDbContext<HarnessLabDbContext>(options =>
    options.UseInMemoryDatabase("harnesslab-demo"));

var app = builder.Build();

app.MapControllers();

app.Run();

// 供 WebApplicationFactory<Program>（WebApi 集成测试）引用。
public partial class Program
{
}
```

两个容易忽略的点：

- `AddControllers()` 和 `MapControllers()` 缺一不可，否则请求会 404；
- 顶级语句生成的 `Program` 默认是 `internal`，`public partial class Program {}` 是为了让集成测试工程能引用它。

覆盖完成后，模板自带的 Swagger / OpenAPI 配置已经不存在了。此时打开
`src/HarnessLab.WebApi/HarnessLab.WebApi.csproj`，删除 `Swashbuckle.AspNetCore` 或
`Microsoft.AspNetCore.OpenApi` 的 `PackageReference`（如果存在），再继续 9.4 的构建与测试。
**顺序很重要：先覆盖 `Program.cs`，再删包。**

### 9.2 `src/HarnessLab.WebApi/Controllers/TodosController.cs`

```csharp
using HarnessLab.Application.Todos;
using Microsoft.AspNetCore.Mvc;

namespace HarnessLab.WebApi.Controllers;

[ApiController]
[Route("api/todos")]
public sealed class TodosController : ControllerBase
{
    private readonly ITodoService _service;

    public TodosController(ITodoService service) => _service = service;

    [HttpGet]
    public async Task<ActionResult<IReadOnlyList<TodoDto>>> List(CancellationToken cancellationToken) =>
        Ok(await _service.ListAsync(cancellationToken));

    [HttpGet("{id:guid}")]
    public async Task<ActionResult<TodoDto>> GetById(Guid id, CancellationToken cancellationToken)
    {
        var dto = await _service.GetByIdAsync(id, cancellationToken);
        return dto is null ? NotFound() : Ok(dto);
    }

    [HttpPost]
    public async Task<ActionResult<TodoDto>> Create([FromBody] CreateTodoRequest request, CancellationToken cancellationToken)
    {
        var dto = await _service.CreateAsync(request.Title, cancellationToken);
        return CreatedAtAction(nameof(GetById), new { id = dto.Id }, dto);
    }

    [HttpPost("{id:guid}/start")]
    public async Task<IActionResult> Start(Guid id, CancellationToken cancellationToken)
    {
        try
        {
            return Ok(await _service.StartAsync(id, cancellationToken));
        }
        catch (KeyNotFoundException)
        {
            return NotFound();
        }
        catch (InvalidOperationException exception)
        {
            return Conflict(new { message = exception.Message });
        }
    }

    [HttpPost("{id:guid}/complete")]
    public async Task<IActionResult> Complete(Guid id, CancellationToken cancellationToken)
    {
        try
        {
            return Ok(await _service.CompleteAsync(id, cancellationToken));
        }
        catch (KeyNotFoundException)
        {
            return NotFound();
        }
        catch (InvalidOperationException exception)
        {
            return Conflict(new { message = exception.Message });
        }
    }

    public sealed record CreateTodoRequest(string Title);
}
```

> 控制器保持「薄」：只做 HTTP 语义映射（404 / 409），业务规则一律留在领域层。
> 这样同样的规则在单元测试里一条 `Assert.Throws` 就能覆盖，不需要起 HTTP 服务。

### 9.3 `tests/HarnessLab.WebApi.Tests/TodosControllerTests.cs`

```csharp
using System.Net;
using System.Net.Http.Json;
using HarnessLab.Application.Todos;
using Microsoft.AspNetCore.Mvc.Testing;

namespace HarnessLab.WebApi.Tests;

/// <summary>
/// 端到端 HTTP 集成测试：启动真实 Composition Root（Program），走完整请求管线。
/// </summary>
public class TodosControllerTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public TodosControllerTests(WebApplicationFactory<Program> factory) => _client = factory.CreateClient();

    [Fact]
    public async Task Create_Then_List_ReturnsCreatedTodo()
    {
        var created = await CreateTodoAsync("写博客第 1 篇");

        Assert.Equal("写博客第 1 篇", created.Title);
        Assert.Equal("Pending", created.Status);

        var list = await _client.GetFromJsonAsync<List<TodoDto>>("/api/todos");
        Assert.Contains(list!, todo => todo.Id == created.Id);
    }

    [Fact]
    public async Task Complete_Without_Start_Returns_409Conflict()
    {
        var created = await CreateTodoAsync("不能直接完成");

        var response = await _client.PostAsync($"/api/todos/{created.Id}/complete", content: null);

        Assert.Equal(HttpStatusCode.Conflict, response.StatusCode);
    }

    [Fact]
    public async Task Start_Then_Complete_Returns_200()
    {
        var created = await CreateTodoAsync("先开始再完成");

        var started = await PostExpectTodoDtoAsync($"/api/todos/{created.Id}/start");
        Assert.Equal("InProgress", started.Status);

        var completed = await PostExpectTodoDtoAsync($"/api/todos/{created.Id}/complete");
        Assert.Equal("Done", completed.Status);
        Assert.NotNull(completed.CompletedAtUtc);
    }

    [Fact]
    public async Task Start_UnknownId_Returns_404NotFound()
    {
        var response = await _client.PostAsync($"/api/todos/{Guid.NewGuid()}/start", content: null);

        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }

    [Fact]
    public async Task GetById_AfterCreate_ReturnsTodo()
    {
        var created = await CreateTodoAsync("按 id 查询");

        var response = await _client.GetAsync($"/api/todos/{created.Id}");
        response.EnsureSuccessStatusCode();

        var todo = await response.Content.ReadFromJsonAsync<TodoDto>();
        Assert.NotNull(todo);
        Assert.Equal(created.Id, todo.Id);
    }

    [Fact]
    public async Task GetById_UnknownId_Returns_404NotFound()
    {
        var response = await _client.GetAsync($"/api/todos/{Guid.NewGuid()}");

        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }

    private async Task<TodoDto> CreateTodoAsync(string title)
    {
        var response = await _client.PostAsJsonAsync("/api/todos", new { title });
        response.EnsureSuccessStatusCode();
        return (await response.Content.ReadFromJsonAsync<TodoDto>())!;
    }

    private async Task<TodoDto> PostExpectTodoDtoAsync(string url)
    {
        var response = await _client.PostAsync(url, content: null);
        response.EnsureSuccessStatusCode();
        return (await response.Content.ReadFromJsonAsync<TodoDto>())!;
    }
}
```

### 9.4 全量验证

```bash
dotnet build HarnessLab.sln
dotnet test HarnessLab.sln
```

预期四行摘要，合计 **23** 个测试通过：

```
Passed!  - Failed: 0, Passed: 7, Skipped: 0, Total: 7   - HarnessLab.Domain.Tests.dll
Passed!  - Failed: 0, Passed: 7, Skipped: 0, Total: 7   - HarnessLab.Application.Tests.dll
Passed!  - Failed: 0, Passed: 3, Skipped: 0, Total: 3   - HarnessLab.Infrastructure.Tests.dll
Passed!  - Failed: 0, Passed: 6, Skipped: 0, Total: 6   - HarnessLab.WebApi.Tests.dll
```

---

## 10. 跑起来：HTTP 冒烟

启动服务（固定端口，避免每次查 launchSettings）：

```bash
dotnet run --project src/HarnessLab.WebApi --urls http://localhost:5080
```

另开一个终端，用 PowerShell 走一遍状态机：

```powershell
$base = 'http://localhost:5080'

# 1) 创建
$todo = Invoke-RestMethod -Method Post -Uri "$base/api/todos" `
    -ContentType 'application/json' -Body '{"title":"从零搭骨架"}'
$todo | Format-List

# 2) 开始
Invoke-RestMethod -Method Post -Uri "$base/api/todos/$($todo.id)/start" | Format-List

# 3) 完成
Invoke-RestMethod -Method Post -Uri "$base/api/todos/$($todo.id)/complete" | Format-List

# 4) 列表
Invoke-RestMethod -Uri "$base/api/todos" | Format-Table id, title, status
```

再验证一次「非法流转」返回 409：

```powershell
$bad = Invoke-RestMethod -Method Post -Uri "$base/api/todos" `
    -ContentType 'application/json' -Body '{"title":"直接完成"}'
curl.exe -s -o NUL -w "%{http_code}`n" -X POST "$base/api/todos/$($bad.id)/complete"
# 期望输出：409
```

看到 `409`、并且列表里第一条是 `Done`，说明整条链路（HTTP → 应用 → 领域规则 → 仓储）都在工作。
按 `Ctrl+C` 停止服务。

---

## 11. 提交一个干净基线

```bash
git add -A
git commit -m "chore: scaffold four-layer WebAPI with todo state machine"
```

后面的每一篇都会在这个基线上继续加东西。**每篇结束都提交一次**，这样第 5 篇的 TDD 门禁才能准确判断「哪些改动是新的」。

---

## 12. 验收清单与常见问题

### 12.1 验收清单

- [ ] `dotnet build HarnessLab.sln` 通过
- [ ] `dotnet test HarnessLab.sln` 通过，共 23 个测试
- [ ] `src/` 下四个工程，`tests/` 下四个测试工程，引用方向与第 2 节的表一致
- [ ] HTTP 冒烟能走完「创建 → 开始 → 完成」，非法流转返回 409
- [ ] 你能说出：为什么 `Application.Tests` 不引用 `Infrastructure`

### 12.2 常见问题

| 现象                                       | 原因                                             | 处理                                                                       |
| ------------------------------------------ | ------------------------------------------------ | -------------------------------------------------------------------------- |
| `NU1202` / `net11.0` 不兼容                | 包版本高于目标框架，或工程被模板生成成 `net11.0` | 所有 `dotnet new` 带 `-f net10.0`；包版本固定 `10.0.x`                     |
| 生成的解决方案是 `.slnx`                   | SDK 10+ 默认格式变了                             | `dotnet new sln -n HarnessLab --format sln`                                |
| WebApi 工程里多出 Swashbuckle / OpenAPI 包 | WebApi 模板默认带 Swagger                        | 第 9 步覆盖 `Program.cs` 后再删除该 `PackageReference`（提前删会编译失败） |
| 请求 404                                   | 忘了 `app.MapControllers()`                      | 对照 9.1 的 `Program.cs`                                                   |
| `dotnet run` 后端口不是 5080               | launchSettings 的 `applicationUrl` 生效          | 显式传 `--urls http://localhost:5080`                                      |
| 找不到 `Program` 类型                      | 忘了 `public partial class Program {}`           | 对照 9.1                                                                   |
| `git commit` 报「不是仓库」                | 在子目录执行或没 `git init`                      | 回到 `HarnessLab` 根目录执行                                               |

下一篇解决一个更隐蔽的问题：**Agent 打开仓库后，根本不知道该看什么、该跑什么命令**。
我们会用 `AGENTS.md` 和 `docs/` 把「地图」放进仓库，并写第一个门禁脚本 `check-docs.ps1`。
