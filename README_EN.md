# Judge0 Ce MCP Server

English | [简体中文](./README.md) | [繁體中文](./README_ZH-TW.md)

An MCP server for accessing Judge0 Ce API.

## 🚀 Quick Start with EMCP Platform

**[EMCP](https://sit-emcp.kaleido.guru)** is a powerful MCP server management platform that allows you to quickly use various MCP servers without manual configuration!

### Quick Start:

1. 🌐 Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)**
2. 📝 Register and login
3. 🎯 Go to **MCP Marketplace** to browse all available MCP servers
4. 🔍 Search or find this server (`bach-judge0_ce`)
5. 🎉 Click the **"Install MCP"** button
6. ✅ Done! You can now use it in your applications

### EMCP Platform Advantages:

- ✨ **Zero Configuration**: No need to manually edit config files
- 🎨 **Visual Management**: Easy-to-use GUI for managing all MCP servers
- 🔐 **Secure & Reliable**: Centralized API key and authentication management
- 🚀 **One-Click Install**: Rich selection of servers in MCP Marketplace
- 📊 **Usage Statistics**: Real-time service call monitoring

Visit **[EMCP Platform](https://sit-emcp.kaleido.guru)** now to start your MCP journey!


---

## Introduction

This is an MCP server for accessing the Judge0 Ce API.

- **PyPI Package**: `bach-judge0_ce`
- **Version**: 1.0.0
- **Transport Protocol**: stdio


## 安装

### 从 PyPI 安装:

```bash
pip install bach-judge0_ce
```

### 从源码安装:

```bash
pip install -e .
```

## 运行

### 方式 1: 使用 uvx（推荐，无需安装）

```bash
# 运行（uvx 会自动安装并运行）
uvx --from bach-judge0_ce bach_judge0_ce

# 或指定版本
uvx --from bach-judge0_ce@latest bach_judge0_ce
```

### 方式 2: 直接运行（开发模式）

```bash
python server.py
```

### 方式 3: 安装后作为命令运行

```bash
# 安装
pip install bach-judge0_ce

# 运行（命令名使用下划线）
bach_judge0_ce
```

## Configuration

### API Authentication

This API requires authentication. Please set environment variable:

```bash
export API_KEY="your_api_key_here"
```

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `API_KEY` | API Key | Yes |
| `PORT` | N/A | No |
| `HOST` | N/A | No |



### Using with Cursor

Edit Cursor MCP config file `~/.cursor/mcp.json`:


```json
{
  "mcpServers": {
    "bach-judge0_ce": {
      "command": "uvx",
      "args": ["--from", "bach-judge0_ce", "bach_judge0_ce"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### Using with Claude Desktop

Edit Claude Desktop config file `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bach-judge0_ce": {
      "command": "uvx",
      "args": ["--from", "bach-judge0_ce", "bach_judge0_ce"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```


## 可用工具

此服务器提供以下工具:


### `about`

Get general information.

**端点**: `GET /about`



---


### `create_a_batched_submission`

Create multiple submissions at once.

**端点**: `POST /submissions/batch`


**参数**:

- `base64_encoded` (string): Example value: 



---


### `get_a_batched_submission`

Get multiple submissions at once.

**端点**: `GET /submissions/batch`


**参数**:

- `tokens` (string) *必需*: Example value: dce7bbc5-a8c9-4159-a28f-ac264e48c371,1ed737ca-ee34-454d-a06f-bbc73836473e,9670af73-519f-4136-869c-340086d406db

- `base64_encoded` (string): Example value: 

- `fields` (string): Return only the desired submission attributes. The default value for the fields parameter is stdout,time,memory,stderr,token,compile_output,message,status. Use * to receive all available attributes.



---


### `get_a_language`

Get a language.

**端点**: `GET /languages/{id}`


**参数**:

- `id` (string) *必需*: Example value: 52



---


### `get_a_submission`

Get submission.

**端点**: `GET /submissions/{token}`


**参数**:

- `base64_encoded` (string): Example value: 

- `fields` (string): Return only the desired submission attributes. The default value for the fields parameter is stdout,time,memory,stderr,token,compile_output,message,status. Use * to receive all available attributes.

- `token` (string) *必需*: Example value: 2e979232-92fd-4012-97cf-3e9177257d10



---


### `get_configuration`

Configuration information gives you detailed information about the configuration of Judge0.

**端点**: `GET /config_info`



---


### `get_languages`

Get active languages.

**端点**: `GET /languages`



---


### `get_statuses`

Get statuses.

**端点**: `GET /statuses`



---


### `create_a_submission`

Creates new submission. Created submission waits in queue to be processed. On successful creation, you are returned a submission token which can be used to check submission status.

**端点**: `POST /submissions`


**参数**:

- `base64_encoded` (string): Example value: 

- `wait` (string): Example value: 

- `fields` (string): Return only the desired submission attributes. The default value for the fields parameter is stdout,time,memory,stderr,token,compile_output,message,status. Use * to receive all available attributes.



---



## Tech Stack

- **Transport Protocol**: stdio
- **HTTP Client**: httpx


## License

MIT License - See [LICENSE](./LICENSE) file for details.

## Development

This server is generated by [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) tool.

Version: 1.0.0
