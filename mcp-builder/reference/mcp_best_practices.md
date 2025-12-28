# MCP 服务器开发最佳实践和指南

## 概述

本文档汇编了构建模型上下文协议 (MCP) 服务器的基本最佳实践和指南。它涵盖了命名约定、工具设计、响应格式、分页、错误处理、安全性和合规性要求。

---

## 快速参考

### 服务器命名
- **Python**: `{service}_mcp` (例如, `slack_mcp`)
- **Node/TypeScript**: `{service}-mcp-server` (例如, `slack-mcp-server`)

### 工具命名
- 使用带服务前缀的 snake_case
- 格式: `{service}_{action}_{resource}`
- 示例: `slack_send_message`, `github_create_issue`

### 响应格式
- 支持 JSON 和 Markdown 格式
- JSON 用于程序化处理
- Markdown 用于人类可读性

### 分页
- 始终遵守 `limit` 参数
- 返回 `has_more`, `next_offset`, `total_count`
- 默认为 20-50 项

### 字符限制
- 设置 CHARACTER_LIMIT 常量 (通常为 25,000)
- 带有清晰消息的优雅截断
- 提供有关过滤的指导

---

## 目录
1. 服务器命名约定
2. 工具命名和设计
3. 响应格式指南
4. 分页最佳实践
5. 字符限制和截断
6. 工具开发最佳实践
7. 传输最佳实践
8. 测试要求
9. OAuth 和安全最佳实践
10. 资源管理最佳实践
11. 提示词管理最佳实践
12. 错误处理标准
13. 文档要求
14. 合规性和监控

---

## 1. 服务器命名约定

遵循这些标准化的 MCP 服务器命名模式：

**Python**: 使用格式 `{service}_mcp` (带下划线的小写)
- 示例: `slack_mcp`, `github_mcp`, `jira_mcp`, `stripe_mcp`

**Node/TypeScript**: 使用格式 `{service}-mcp-server` (带连字符的小写)
- 示例: `slack-mcp-server`, `github-mcp-server`, `jira-mcp-server`

名称应该是：
- 通用的 (不限于特定功能)
- 描述正在集成的服务/API
- 易于从任务描述中推断
- 不带版本号或日期

---

## 2. 工具命名和设计

### 工具命名最佳实践

1. **使用 snake_case**: `search_users`, `create_project`, `get_channel_info`
2. **包含服务前缀**: 预期您的 MCP 服务器可能会与其他 MCP 服务器一起使用
   - 使用 `slack_send_message` 而不仅仅是 `send_message`
   - 使用 `github_create_issue` 而不仅仅是 `create_issue`
   - 使用 `asana_list_tasks` 而不仅仅是 `list_tasks`
3. **面向行动**: 以动词开头 (get, list, search, create 等)
4. **具体**: 避免可能与其他服务器冲突的通用名称
5. **保持一致性**: 在服务器内使用一致的命名模式

### 工具设计指南

- 工具描述必须狭义且明确地描述功能
- 描述必须精确匹配实际功能
- 不应与其他 MCP 服务器产生混淆
- 应提供工具注释 (readOnlyHint, destructiveHint, idempotentHint, openWorldHint)
- 保持工具操作专注且原子化

---

## 3. 响应格式指南

所有返回数据的工具都应支持多种格式以提高灵活性：

### JSON 格式 (`response_format="json"`)
- 机器可读的结构化数据
- 包含所有可用字段和元数据
- 一致的字段名称和类型
- 适合程序化处理
- 当 LLM 需要进一步处理数据时使用

### Markdown 格式 (`response_format="markdown"`, 通常为默认)
- 人类可读的格式化文本
- 使用标题、列表和格式以更加清晰
- 将时间戳转换为人类可读格式 (例如, "2024-01-15 10:30:00 UTC" 而不是 epoch)
- 显示带 ID 的显示名称 (例如, "@john.doe (U123456)")
- 省略详细元数据 (例如, 仅显示一个个人资料图像 URL，而不是所有尺寸)
- 逻辑分组相关信息
- 当向用户呈现信息时使用

---

## 4. 分页最佳实践

对于列出资源的工具：

- **始终遵守 `limit` 参数**: 指定限制时切勿加载所有结果
- **实施分页**: 使用 `offset` 或基于游标的分页
- **返回分页元数据**: 包含 `has_more`, `next_offset`/`next_cursor`, `total_count`
- **切勿将所有结果加载到内存中**: 对于大型数据集尤其重要
- **默认为合理的限制**: 20-50 项是典型的
- **在响应中包含清晰的分页信息**: 使 LLM 易于请求更多数据

分页响应结构示例:
```json
{
  "total": 150,
  "count": 20,
  "offset": 0,
  "items": [...],
  "has_more": true,
  "next_offset": 20
}
```

---

## 5. 字符限制和截断

为了防止响应数据过多而不堪重负：

- **定义 CHARACTER_LIMIT 常量**: 通常在模块级别为 25,000 个字符
- **返回前检查响应大小**: 测量最终响应长度
- **带有清晰指示的优雅截断**: 让 LLM 知道数据已被截断
- **提供有关过滤的指导**: 建议如何使用参数减少结果
- **包含截断元数据**: 显示被截断的内容以及如何获取更多内容

截断处理示例:
```python
CHARACTER_LIMIT = 25000

if len(result) > CHARACTER_LIMIT:
    truncated_data = data[:max(1, len(data) // 2)]
    response["truncated"] = True
    response["truncation_message"] = (
        f"Response truncated from {len(data)} to {len(truncated_data)} items. "
        f"Use 'offset' parameter or add filters to see more results."
    )
```

---

## 6. 传输选项

MCP 服务器支持多种传输机制以适应不同的部署场景：

### Stdio 传输

**最适合**: 命令行工具、本地集成、子进程执行

**特点**:
- 标准输入/输出流通信
- 设置简单，无需网络配置
- 作为客户端的子进程运行
- 桌面应用程序和 CLI 工具的理想选择

**何时使用**:
- 构建本地开发环境工具
- 与桌面应用程序集成 (例如, Claude Desktop)
- 创建命令行实用程序
- 单用户、单会话场景

### HTTP 传输

**最适合**: Web 服务、远程访问、多客户端场景

**特点**:
- 基于 HTTP 的请求-响应模式
- 支持多个同时客户端
- 可作为 Web 服务部署
- 需要网络配置和安全考虑

**何时使用**:
- 同时服务多个客户端
- 作为云服务部署
- 与 Web 应用程序集成
- 需要负载均衡或扩展

### 服务器发送事件 (SSE) 传输

**最适合**: 实时更新、推送通知、流式数据

**特点**:
- 基于 HTTP 的单向服务器到客户端流
- 启用无需轮询的实时更新
- 用于连续数据流的长连接
- 建立在标准 HTTP 基础设施之上

**何时使用**:
- 客户端需要实时数据更新
- 实施推送通知
- 流式传输日志或监控数据
- 为长时间操作渐进式交付结果

### 传输选择标准

| 标准 | Stdio | HTTP | SSE |
|-----------|-------|------|-----|
| **部署** | 本地 | 远程 | 远程 |
| **客户端** | 单个 | 多个 | 多个 |
| **通信** | 双向 | 请求-响应 | 服务器推送 |
| **复杂性** | 低 | 中 | 中-高 |
| **实时** | 否 | 否 | 是 |

---

## 7. 工具开发最佳实践

### 通用指南
1. 工具名称应具有描述性和面向行动
2. 使用详细的 JSON 架构进行参数验证
3. 在工具描述中包含示例
4. 实施适当的错误处理和验证
5. 为长时间操作使用进度报告
6. 保持工具操作专注且原子化
7. 记录预期的返回值结构
8. 实施适当的超时
9. 考虑对资源密集型操作进行速率限制
10. 记录工具使用情况以进行调试和监控

### 工具的安全注意事项

#### 输入验证
- 针对架构验证所有参数
- 清理文件路径和系统命令
- 验证 URL 和外部标识符
- 检查参数大小和范围
- 防止命令注入

#### 访问控制
- 在需要的地方实施身份验证
- 使用适当的授权检查
- 审计工具使用情况
- 速率限制请求
- 监控滥用行为

#### 错误处理
- 不要向客户端暴露内部错误
- 记录与安全相关的错误
- 适当地处理超时
- 错误后清理资源
- 验证返回值

### 工具注释
- 提供 readOnlyHint 和 destructiveHint 注释
- 记住注释是提示，不是安全保证
- 客户端不应仅根据注释做出安全关键决策

---

## 8. 传输最佳实践

### 通用传输指南
1. 正确处理连接生命周期
2. 实施适当的错误处理
3. 使用适当的超时值
4. 实施连接状态管理
5. 断开连接时清理资源

### 传输的安全最佳实践
- 遵循 DNS 重新绑定攻击的安全注意事项
- 实施适当的身份验证机制
- 验证消息格式
- 优雅地处理格式错误的消息

### Stdio 传输特定
- 本地 MCP 服务器不应记录到 stdout (干扰协议)
- 使用 stderr 记录日志消息
- 正确处理标准 I/O 流

---

## 9. 测试要求

综合测试策略应涵盖：

### 功能测试
- 验证有效/无效输入的正确执行

### 集成测试
- 测试与外部系统的交互

### 安全测试
- 验证认证、输入清理、速率限制

### 性能测试
- 检查负载、超时下的行为

### 错误处理
- 确保适当的错误报告和清理

---

## 10. OAuth 和安全最佳实践

### 身份验证和授权

连接到外部服务的 MCP 服务器应实施适当的身份验证：

**OAuth 2.1 实施:**
- 使用来自公认权威机构的证书的安全 OAuth 2.1
- 在处理请求之前验证访问令牌
- 仅接受专门针对您的服务器的令牌
- 拒绝没有适当受众声明的令牌
- 切勿传递从 MCP 客户端接收的令牌

**API 密钥管理:**
- 将 API 密钥存储在环境变量中，切勿存储在代码中
- 在服务器启动时验证密钥
- 身份验证失败时提供清晰的错误消息
- 使用安全传输传输敏感凭据

### 输入验证和安全

**始终验证输入:**
- 清理文件路径以防止目录遍历
- 验证 URL 和外部标识符
- 检查参数大小和范围
- 防止系统调用中的命令注入
- 对所有输入使用架构验证 (Pydantic/Zod)

**错误处理安全:**
- 不要向客户端暴露内部错误
- 在服务器端记录与安全相关的错误
- 提供有用但不泄露信息的错误消息
- 错误后清理资源

### 隐私和数据保护

**数据收集原则:**
- 仅收集功能严格需要的数据
- 不要收集无关的对话数据
- 除非工具目的明确要求，否则不要收集 PII
- 提供有关访问什么数据的清晰信息

**数据传输:**
- 未经披露，不要将数据发送到组织外部的服务器
- 对所有网络通信使用安全传输 (HTTPS)
- 验证外部服务的证书

---

## 11. 资源管理最佳实践

1. 仅建议必要的资源
2. 为根使用清晰、描述性的名称
3. 正确处理资源边界
4. 尊重客户端对资源的控制
5. 使用模型控制的原语 (工具) 进行自动数据暴露

---

## 12. 提示词管理最佳实践

- 客户端应向用户显示提议的提示词
- 用户应能够修改或拒绝提示词
- 客户端应向用户显示补全
- 用户应能够修改或拒绝补全
- 使用采样时考虑成本

---

## 13. 错误处理标准

- 使用标准 JSON-RPC 错误代码
- 在结果对象内报告工具错误 (而不是协议级)
- 提供有用、具体的错误消息
- 不要暴露内部实现细节
- 错误时正确清理资源

---

## 14. 文档要求

- 提供所有工具和功能的清晰文档
- 包含工作示例 (每个主要功能至少 3 个)
- 记录安全注意事项
- 指定所需的权限和访问级别
- 记录速率限制和性能特征

---

## 15. 合规性和监控

- 实施日志记录以进行调试和监控
- 跟踪工具使用模式
- 监控潜在的滥用行为
- 维护安全相关操作的审计跟踪
- 准备好进行持续的合规性审查

---

## 总结

这些最佳实践代表了构建在生态系统中运行良好的安全、高效且合规的 MCP 服务器的综合指南。开发人员应遵循这些指南，以确保其 MCP 服务器符合包含在 MCP 目录中的标准，并为用户提供安全、可靠的体验。


----------


# 工具

> 使 LLM 能够通过您的服务器执行操作

工具是模型上下文协议 (MCP) 中的强大原语，使服务器能够向客户端暴露可执行功能。通过工具，LLM 可以与外部系统交互、执行计算并在现实世界中采取行动。

<Note>
  工具设计为 **模型控制的**，这意味着工具从服务器暴露给客户端，旨在使 AI 模型能够自动调用它们 (有人类在环路中给予批准)。
</Note>

## 概述

MCP 中的工具允许服务器暴露可由客户端调用并由 LLM 用于执行操作的可执行函数。工具的关键方面包括：

* **发现**: 客户端可以通过发送 `tools/list` 请求获取可用工具列表
* **调用**: 使用 `tools/call` 请求调用工具，其中服务器执行请求的操作并返回结果
* **灵活性**: 工具范围可以从简单的计算到复杂的 API 交互

像 [资源](/docs/concepts/resources) 一样，工具由唯一的名称标识，并可以包含描述以指导其使用。然而，与资源不同，工具代表可以修改状态或与外部系统交互的动态操作。

## 工具定义结构

每个工具都使用以下结构定义：

```typescript
{
  name: string;          // 工具的唯一标识符
  description?: string;  // 人类可读的描述
  inputSchema: {         // 工具参数的 JSON 架构
    type: "object",
    properties: { ... }  // 工具特定参数
  },
  annotations?: {        // 关于工具行为的可选提示
    title?: string;      // 工具的人类可读标题
    readOnlyHint?: boolean;    // 如果为真，表示工具不修改其环境
    destructiveHint?: boolean; // 如果为真，工具可能执行破坏性更新
    idempotentHint?: boolean;  // 如果为真，使用相同参数重复调用工具没有额外效果
    openWorldHint?: boolean;   // 如果为真，工具可能与“开放世界”的外部实体交互
  }
}
```

## 实施工具

以下是在 MCP 服务器中实施基本工具的示例：

<Tabs>
  <Tab title="TypeScript">
    ```typescript
    const server = new Server({
      name: "example-server",
      version: "1.0.0"
    }, {
      capabilities: {
        tools: {}
      }
    });

    // 定义可用工具
    server.setRequestHandler(ListToolsRequestSchema, async () => {
      return {
        tools: [{
          name: "calculate_sum",
          description: "Add two numbers together",
          inputSchema: {
            type: "object",
            properties: {
              a: { type: "number" },
              b: { type: "number" }
            },
            required: ["a", "b"]
          }
        }]
      };
    });

    // 处理工具执行
    server.setRequestHandler(CallToolRequestSchema, async (request) => {
      if (request.params.name === "calculate_sum") {
        const { a, b } = request.params.arguments;
        return {
          content: [
            {
              type: "text",
              text: String(a + b)
            }
          ]
        };
      }
      throw new Error("Tool not found");
    });
    ```
  </Tab>

  <Tab title="Python">
    ```python
    app = Server("example-server")

    @app.list_tools()
    async def list_tools() -> list[types.Tool]:
        return [
            types.Tool(
                name="calculate_sum",
                description="Add two numbers together",
                inputSchema={
                    "type": "object",
                    "properties": {
                        "a": {"type": "number"},
                        "b": {"type": "number"}
                    },
                    "required": ["a", "b"]
                }
            )
        ]

    @app.call_tool()
    async def call_tool(
        name: str,
        arguments: dict
    ) -> list[types.TextContent | types.ImageContent | types.EmbeddedResource]:
        if name == "calculate_sum":
            a = arguments["a"]
            b = arguments["b"]
            result = a + b
            return [types.TextContent(type="text", text=str(result))]
        raise ValueError(f"Tool not found: {name}")
    ```
  </Tab>
</Tabs>

## 示例工具模式

以下是服务器可以提供的一些工具类型示例：

### 系统操作

与本地系统交互的工具：

```typescript
{
  name: "execute_command",
  description: "Run a shell command",
  inputSchema: {
    type: "object",
    properties: {
      command: { type: "string" },
      args: { type: "array", items: { type: "string" } }
    }
  }
}
```

### API 集成

包装外部 API 的工具：

```typescript
{
  name: "github_create_issue",
  description: "Create a GitHub issue",
  inputSchema: {
    type: "object",
    properties: {
      title: { type: "string" },
      body: { type: "string" },
      labels: { type: "array", items: { type: "string" } }
    }
  }
}
```

### 数据处理

转换或分析数据的工具：

```typescript
{
  name: "analyze_csv",
  description: "Analyze a CSV file",
  inputSchema: {
    type: "object",
    properties: {
      filepath: { type: "string" },
      operations: {
        type: "array",
        items: {
          enum: ["sum", "average", "count"]
        }
      }
    }
  }
}
```

## 最佳实践

实施工具时：

1. 提供清晰、描述性的名称和描述
2. 对参数使用详细的 JSON 架构定义
3. 在工具描述中包含示例，以演示模型应如何使用它们
4. 实施适当的错误处理和验证
5. 为长时间操作使用进度报告
6. 保持工具操作专注且原子化
7. 记录预期的返回值结构
8. 实施适当的超时
9. 考虑对资源密集型操作进行速率限制
10. 记录工具使用情况以进行调试和监控

### 工具名称冲突

MCP 客户端应用程序和 MCP 服务器代理在构建自己的工具列表时可能会遇到工具名称冲突。例如，两个连接的 MCP 服务器 `web1` 和 `web2` 可能都暴露一个名为 `search_web` 的工具。

应用程序可以使用以下策略之一消除工具歧义 (其中包括；并非详尽列表)：

* 连接唯一的、用户定义的服务器名称与工具名称，例如 `web1___search_web` 和 `web2___search_web`。当用户在配置文件中提供了唯一的服务器名称时，此策略可能是首选。
* 为工具名称生成随机前缀，例如 `jrwxs___search_web` 和 `6cq52___search_web`。在用户定义的唯一名称不可用的服务器代理中，此策略可能是首选。
* 使用服务器 URI 作为工具名称的前缀，例如 `web1.example.com:search_web` 和 `web2.example.com:search_web`。在使用远程 MCP 服务器时，此策略可能是合适的。

请注意，初始化流程中服务器提供的名称不能保证唯一，通常不适合用于消歧目的。

## 安全注意事项

暴露工具时：

### 输入验证

* 针对架构验证所有参数
* 清理文件路径和系统命令
* 验证 URL 和外部标识符
* 检查参数大小和范围
* 防止命令注入

### 访问控制

* 在需要的地方实施身份验证
* 使用适当的授权检查
* 审计工具使用情况
* 速率限制请求
* 监控滥用行为

### 错误处理

* 不要向客户端暴露内部错误
* 记录与安全相关的错误
* 适当地处理超时
* 错误后清理资源
* 验证返回值

## 工具发现和更新

MCP 支持动态工具发现：

1. 客户端可以随时列出可用工具
2. 当工具更改时，服务器可以使用 `notifications/tools/list_changed` 通知客户端
3. 可以在运行时添加或删除工具
4. 可以更新工具定义 (尽管应谨慎进行)

## 错误处理

工具错误应在结果对象内报告，而不是作为 MCP 协议级错误。这允许 LLM 查看并可能处理错误。当工具遇到错误时：

1. 在结果中将 `isError` 设置为 `true`
2. 在 `content` 数组中包含错误详细信息

这是工具正确错误处理的示例：

<Tabs>
  <Tab title="TypeScript">
    ```typescript
    try {
      // Tool operation
      const result = performOperation();
      return {
        content: [
          {
            type: "text",
            text: `Operation successful: ${result}`
          }
        ]
      };
    } catch (error) {
      return {
        isError: true,
        content: [
          {
            type: "text",
            text: `Error: ${error.message}`
          }
        ]
      };
    }
    ```
  </Tab>

  <Tab title="Python">
    ```python
    try:
        # Tool operation
        result = perform_operation()
        return types.CallToolResult(
            content=[
                types.TextContent(
                    type="text",
                    text=f"Operation successful: {result}"
                )
            ]
        )
    except Exception as error:
        return types.CallToolResult(
            isError=True,
            content=[
                types.TextContent(
                    type="text",
                    text=f"Error: {str(error)}"
                )
            ]
        )
    ```
  </Tab>
</Tabs>

这种方法允许 LLM 查看发生了错误，并可能采取纠正措施或请求人工干预。

## 工具注释

工具注释提供有关工具行为的额外元数据，帮助客户端了解如何呈现和管理工具。这些注释是描述工具性质和影响的提示，但不应作为安全决策的依据。

### 工具注释的目的

工具注释有几个关键目的：

1. 提供特定于 UX 的信息而不影响模型上下文
2. 帮助客户端适当地分类和呈现工具
3. 传达有关工具潜在副作用的信息
4. 协助开发直观的工具批准界面

### 可用的工具注释

MCP 规范定义了以下工具注释：

| 注释 | 类型 | 默认 | 描述 |
| ----------------- | ------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `title` | string | - | 工具的人类可读标题，用于 UI 显示 |
| `readOnlyHint` | boolean | false | 如果为真，表示工具不修改其环境 |
| `destructiveHint` | boolean | true | 如果为真，工具可能执行破坏性更新 (仅当 `readOnlyHint` 为假时有意义) |
| `idempotentHint` | boolean | false | 如果为真，使用相同参数重复调用工具没有额外效果 (仅当 `readOnlyHint` 为假时有意义) |
| `openWorldHint` | boolean | true | 如果为真，工具可能与“开放世界”的外部实体交互 |

### 示例用法

以下是如何为不同场景定义带有注释的工具：

```typescript
// 一个只读搜索工具
{
  name: "web_search",
  description: "Search the web for information",
  inputSchema: {
    type: "object",
    properties: {
      query: { type: "string" }
    },
    required: ["query"]
  },
  annotations: {
    title: "Web Search",
    readOnlyHint: true,
    openWorldHint: true
  }
}

// 一个破坏性文件删除工具
{
  name: "delete_file",
  // ...
}
```
