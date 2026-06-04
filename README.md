# Claude Desktop 通过 Gateway 配置钉钉 MCP 服务流程

## 背景

目标：在 Claude Desktop 中通过钉钉 MCP Gateway 使用钉钉文档、钉钉日志、钉钉 AI 表格、钉钉表格等 MCP 服务。

钉钉提供的是 **SSE (Server-Sent Events) 远程端点**，URL 格式为：
```
https://mcp-gw.dingtalk.com/server/{server_id}?key={key}
```

## 成功的配置方式

### 最终方案：使用 `mcp-remote` 作为 SSE 到 stdio 的桥接

Claude Desktop 原生只支持 `command` + `args` 的 stdio 模式启动本地 MCP 服务，不支持远程 SSE。需要通过 `mcp-remote` 工具将远程 SSE 端点转为 stdio 桥接。

**配置文件路径（Windows）：**
```
%APPDATA%\Claude\claude_desktop_config.json
```
或
```
%LOCALAPPDATA%\Claude-3p\claude_desktop_config.json
```

**配置示例：**
```json
{
  "mcpServers": {
    "dingtalk-docs": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp-gw.dingtalk.com/server/{server_id}?key={key}"]
    },
    "dingtalk-logs": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp-gw.dingtalk.com/server/{server_id}?key={key}"]
    },
    "dingtalk-ai-table": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp-gw.dingtalk.com/server/{server_id}?key={key}"]
    },
    "dingtalk-sheet": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp-gw.dingtalk.com/server/{server_id}?key={key}"]
    }
  }
}
```

**核心结构说明：**
- `command`: 固定为 `npx`
- `args`: 第一个参数为 `-y`，第二个参数为 `mcp-remote`（桥接工具包名），第三个参数为完整的 SSE gateway URL
- 每个 server 必须提供 `command` + `args`，不能只提供 `url`

**验证方式：**
1. 修改配置文件后重启 Claude Desktop
2. 如果配置正确，不会弹出 "Some MCP servers could not be loaded" 错误
3. 在对话中可以通过 MCP 工具调用钉钉服务（如 `get_document_content` 读取钉钉文档）

**环境要求：**
- 本地已安装 Node.js（npx 是 npm 的工具）
- 钉钉 gateway URL 中的 key 有效且有对应权限

---

## 测试过程记录

### 第一轮：直接写 URL（不支持）

```json
{
  "mcpServers": {
    "dingtalk-docs": {
      "url": "https://mcp-gw.dingtalk.com/server/..."
    }
  }
}
```
结果：**失败**。Claude Desktop 弹出错误："Some MCP servers could not be loaded"，判定为 invalid MCP server configuration 并跳过。

### 第二轮：URL + transport

```json
{
  "mcpServers": {
    "dingtalk-docs": {
      "url": "https://mcp-gw.dingtalk.com/server/...",
      "transport": "sse"
    }
  }
}
```
结果：**失败**。同样被判定为 invalid 跳过。

### 第三轮：URL + type

```json
{
  "mcpServers": {
    "dingtalk-docs": {
      "url": "https://mcp-gw.dingtalk.com/server/...",
      "type": "sse"
    }
  }
}
```
结果：**失败**。

### 第四轮：URL + headers

```json
{
  "mcpServers": {
    "dingtalk-docs": {
      "url": "https://mcp-gw.dingtalk.com/server/...",
      "headers": {}
    }
  }
}
```
结果：**失败**。

### 第五轮：尝试多种 stdio 桥接工具

将 4 个钉钉服务分别用 4 种不同的 stdio 桥接包名测试：

| Server | 桥接命令 | 结果 |
|--------|----------|------|
| dingtalk-docs | `npx -y mcp-proxy <url>` | Server disconnected |
| dingtalk-logs | `npx -y mcp-remote <url>` | **成功** |
| dingtalk-ai-table | `npx -y @modelcontextprotocol/proxy <url>` | Server disconnected |
| dingtalk-sheet | `npx -y mcp-sse-bridge <url>` | Server disconnected |

### 第六轮：统一使用 mcp-remote

将 4 个 server 全部改用 `mcp-remote`：

```json
{
  "mcpServers": {
    "dingtalk-docs": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp-gw.dingtalk.com/server/..."]
    },
    ...
  }
}
```
结果：**4 个全部成功**。重启后无报错弹窗，所有钉钉 MCP 服务可用。

---

## 关键结论

1. **Claude Desktop 原生不支持 SSE/HTTP 远程 MCP**，只支持 stdio（本地命令）模式
2. **`mcp-remote` 是唯一测试成功的 SSE 桥接工具**，通过 `npx -y mcp-remote <url>` 调用
3. `mcp-proxy`、`@modelcontextprotocol/proxy`、`mcp-sse-bridge` 均未成功
4. CCswitch（API 网关切换工具）的 MCP 配置功能只写入自己的 SQLite 数据库，不会自动同步到 Claude Desktop 的配置文件

---

## 环境信息

- **系统**: Windows
- **Claude Desktop 版本**: 使用 `deploymentMode: "3p"`
- **Node.js**: v24.16.0
- **配置文件**: `%APPDATA%\Claude\claude_desktop_config.json` 和 `%LOCALAPPDATA%\Claude-3p\claude_desktop_config.json`
- **测试时间**: 2026-06-04
