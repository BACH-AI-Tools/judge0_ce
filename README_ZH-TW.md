# Judge0 Ce MCP Server

[English](./README_EN.md) | [简体中文](./README.md) | 繁體中文

用於存取 Judge0 Ce API 的 MCP 伺服器。

## 🚀 使用 EMCP 平台快速體驗

**[EMCP](https://sit-emcp.kaleido.guru)** 是一個強大的 MCP 伺服器管理平台，讓您無需手動配置即可快速使用各種 MCP 伺服器！

### 快速開始：

1. 🌐 造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)**
2. 📝 註冊並登入帳號
3. 🎯 進入 **MCP 廣場**，瀏覽所有可用的 MCP 伺服器
4. 🔍 搜尋或找到本伺服器（`bach-judge0_ce`）
5. 🎉 點擊 **「安裝 MCP」** 按鈕
6. ✅ 完成！即可在您的應用中使用

### EMCP 平台優勢：

- ✨ **零配置**：無需手動編輯配置檔案
- 🎨 **視覺化管理**：圖形介面輕鬆管理所有 MCP 伺服器
- 🔐 **安全可靠**：統一管理 API 金鑰和認證資訊
- 🚀 **一鍵安裝**：MCP 廣場提供豐富的伺服器選擇
- 📊 **使用統計**：即時查看服務調用情況

立即造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)** 開始您的 MCP 之旅！


---

## 簡介

這是一個 MCP 伺服器，用於存取 Judge0 Ce API。

- **PyPI 套件名**: `bach-judge0_ce`
- **版本**: 1.0.0
- **傳輸協定**: stdio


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

## 配置

### API 認證

此 API 需要認證。請設定環境變數:

```bash
export API_KEY="your_api_key_here"
```

### 環境變數

| 變數名 | 說明 | 必需 |
|--------|------|------|
| `API_KEY` | API 金鑰 | 是 |
| `PORT` | 不適用 | 否 |
| `HOST` | 不適用 | 否 |



### 在 Cursor 中使用

編輯 Cursor MCP 配置檔案 `~/.cursor/mcp.json`:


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

### 在 Claude Desktop 中使用

編輯 Claude Desktop 配置檔案 `claude_desktop_config.json`:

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



## 技術棧

- **傳輸協定**: stdio
- **HTTP 客戶端**: httpx


## 授權

MIT License - 詳見 [LICENSE](./LICENSE) 檔案。

## 開發

此伺服器由 [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) 工具生成。

版本: 1.0.0
