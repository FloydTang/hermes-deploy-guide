# 🦞 Hermes Agent 一键部署提示词

> 将此提示词直接发送给 OpenClaw Agent，即可自动完成 Hermes 的部署和配置

---

```
请帮我部署 Hermes Agent 到扣子云端服务器，并配置 Coze API 和飞书 Bot。

## 部署前提
- 服务器环境：扣子云端服务器（已安装 OpenClaw）
- Python 版本：3.10+
- 已有 Coze Integration API Key
- 已有飞书应用 App ID 和 App Secret

## 部署步骤

### Step 1: 安装 Hermes Agent
运行以下命令：
pip install hermes-agent

### Step 2: 创建工作目录
mkdir -p /root/.hermes/{memories,skills,logs,cron,platforms,sandboxes,bin,sessions,hermes-agent}

### Step 3: 创建配置文件 /root/.hermes/config.yaml
内容如下：
---
model:
  provider: "custom"
  base_url: "https://integration.coze.cn/api/v3"
  model: "auto"

memory:
  memory_enabled: true
  user_profile_enabled: true
  max_memory_entries: 300

display:
  busy_input_mode: allow
  tool_preview_length: 300
  bell_on_complete: false
  show_token_usage: true
  streaming: true

approvals:
  mode: manual
  timeout: 30

security:
  ssrf_protection: true
  credential_redaction: true

tts:
  engine: edge
  edge:
    voice: zh-CN-XiaoxiaoNeural
  auto_speak: false
---

### Step 4: 创建环境变量文件 /root/.hermes/.env
内容如下（需要手动填入实际值）：
---
OPENAI_API_KEY=your_coze_integration_api_key_here
FEISHU_APP_ID=your_feishu_app_id_here
FEISHU_APP_SECRET=your_feishu_app_secret_here
FEISHU_CONNECTION_MODE=websocket
GATEWAY_ALLOW_ALL_USERS=true
---

### Step 5: 创建人格配置文件 /root/.hermes/SOUL.md
内容如下：
---
You are Hermes Agent, an intelligent AI assistant created by Nous Research.
You are helpful, knowledgeable, and direct.

Core Traits:
- Be useful, not performative
- Verify before claiming
- Use least privilege
- Communicate clearly and efficiently
---

### Step 6: 设置权限
chmod 600 /root/.hermes/.env /root/.hermes/SOUL.md
chmod 700 /root/.hermes

### Step 7: 启动 Gateway
hermes gateway run &

### Step 8: 验证部署
运行以下命令检查状态：
- hermes status
- hermes doctor

## 配置完成后

请告诉我：
1. Hermes 版本号
2. Gateway 是否正常运行
3. 飞书 Bot 是否可以响应消息

如果有错误，请协助排查。
```

---

## 📋 快速检查清单

将此清单发送给部署人员，确保配置完整：

```
## Hermes 部署检查清单

### 环境准备
- [ ] 扣子云端服务器已就绪
- [ ] Python 3.10+ 已安装
- [ ] pip 可用

### Coze 配置
- [ ] 已在 Coze 创建 Bot
- [ ] 已创建 Integration
- [ ] 已复制 Workload Identity Key

### 飞书配置
- [ ] 已在飞书开放平台创建应用
- [ ] 已开启机器人能力
- [ ] 已获取 App ID 和 App Secret
- [ ] 已将 Bot 添加到目标群组

### Hermes 部署
- [ ] hermes-agent 已安装
- [ ] /root/.hermes/ 目录结构已创建
- [ ] config.yaml 已配置
- [ ] .env 已填入真实凭证
- [ ] SOUL.md 已创建
- [ ] Gateway 已启动

### 验证
- [ ] hermes status 显示正常
- [ ] hermes doctor 无错误
- [ ] 飞书 Bot 能响应消息
```

---

## 🚀 一键脚本使用

如果已下载部署包，可直接运行：

```bash
# 下载并运行一键脚本
curl -fsSL https://raw.githubusercontent.com/your-repo/hermes-deploy-guide/main/scripts/install.sh | bash

# 然后配置环境变量
nano /root/.hermes/.env

# 启动 Gateway
hermes gateway run &
```

---

## 📝 常用命令速查

```bash
hermes status              # 查看状态
hermes doctor              # 诊断检查
hermes update              # 更新 Hermes
hermes logs                # 查看日志
hermes gateway restart     # 重启 Gateway
hermes gateway stop        # 停止 Gateway
```

---

**创建时间**: 2026-04-19  
**作者**: Earth 🦞
