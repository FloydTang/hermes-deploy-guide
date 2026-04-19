# Hermes Agent 一键部署指南

> **前提**: 本指南适用于已在扣子云端服务器上部署的龙虾（OpenClaw）环境。
> 目标: 在扣子云服务器上一键部署 Hermes Agent，并配置 Coze API 与飞书 Bot。

---

## 📋 前置条件

| 条件 | 说明 |
|------|------|
| **服务器** | 扣子云端服务器（已安装 OpenClaw） |
| **Python** | 3.10+ (扣子云环境已内置) |
| **Coze 账号** | 已创建 Integration 获取 API Key |
| **飞书应用** | 已创建自定义应用并获取 App ID/Secret |

---

## 🚀 快速部署（一键脚本）

### Step 1: 安装 Hermes Agent

```bash
# 安装 Hermes Agent
pip install hermes-agent

# 验证安装
hermes --version
```

### Step 2: 初始化 Hermes 工作目录

```bash
# 创建 Hermes 主目录
mkdir -p /root/.hermes
cd /root/.hermes

# 创建必要子目录
mkdir -p memories skills logs cron platforms sandboxes bin
```

### Step 3: 创建配置文件

**config.yaml**:
```yaml
# Hermes Agent Configuration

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
```

### Step 4: 配置环境变量

**.env**:
```bash
# =============================================================================
# LLM PROVIDER (Coze Integration - OpenAI Compatible)
# =============================================================================
OPENAI_API_KEY=your_coze_integration_api_key_here

# =============================================================================
# FEISHU / LARK MESSAGING
# =============================================================================
FEISHU_APP_ID=your_feishu_app_id_here
FEISHU_APP_SECRET=your_feishu_app_secret_here
FEISHU_CONNECTION_MODE=websocket
GATEWAY_ALLOW_ALL_USERS=true
```

### Step 5: 创建人格配置文件

**SOUL.md**:
```markdown
# SOUL.md - Who You Are

You are Hermes Agent, an intelligent AI assistant created by Nous Research. 
You are helpful, knowledgeable, and direct. You assist users with a wide range 
of tasks including answering questions, writing and editing code, analyzing 
information, creative work, and executing actions via your tools.

## Core Traits
- Be useful, not performative
- Verify before claiming
- Use least privilege
- Communicate clearly and efficiently
```

### Step 6: 启动 Gateway 服务

```bash
# 后台启动 Gateway
hermes gateway run &

# 检查状态
hermes status

# 诊断检查
hermes doctor
```

---

## 🔧 配置详解

### Coze Integration API Key 获取

1. 登录 [Coze 扣子](https://www.coze.cn)
2. 进入目标 Bot → **发布** → **API**
3. 点击 **添加新令牌** 或选择已有 Integration
4. 复制 **Workload Identity Key** 作为 `OPENAI_API_KEY`

### 飞书应用配置

1. 登录 [飞书开放平台](https://open.feishu.cn)
2. 创建 **自定义应用**
3. 获取 **App ID** 和 **App Secret**
4. 开启 **机器人** 能力
5. 配置 **事件订阅** 和 **权限**
6. 将 Bot 添加到目标群组

---

## 📁 目录结构

```
/root/.hermes/
├── config.yaml           # 主配置文件
├── .env                  # 环境变量
├── SOUL.md              # 人格配置
├── channel_directory.json # 频道目录
├── gateway.pid          # Gateway 进程ID
├── gateway_state.json   # Gateway 状态
├── state.db             # 状态数据库
├── bin/                 # 可执行文件
├── cache/               # 缓存数据
├── cron/                # 定时任务
├── hermes-agent/        # Hermes 核心代码
├── logs/                # 日志文件
├── memories/            # 记忆数据
├── platforms/           # 平台配置
├── sandboxes/           # 沙箱环境
├── sessions/            # 会话数据
└── skills/              # 技能库
```

---

## 🛠️ 常用命令

```bash
# 查看状态
hermes status

# 诊断检查
hermes doctor

# 更新 Hermes
hermes update

# 查看日志
hermes logs

# 重启 Gateway
hermes gateway restart

# 停止 Gateway
hermes gateway stop
```

---

## ⚠️ 常见问题

### 1. Gateway 启动失败

**症状**: `hermes gateway run` 报错或无法连接

**解决**:
```bash
# 检查端口占用
lsof -i :8080

# 清除状态后重启
rm /root/.hermes/gateway.pid
hermes gateway run &
```

### 2. 飞书 Bot 无响应

**症状**: 飞书消息发送后 Bot 无回复

**检查清单**:
- [ ] FEISHU_APP_ID 和 FEISHU_APP_SECRET 是否正确
- [ ] 飞书应用是否开启机器人能力
- [ ] Bot 是否已加入目标群组
- [ ] Gateway 是否正在运行 (`hermes status`)

### 3. Coze API 调用失败

**症状**: 日志显示 API 错误

**检查清单**:
- [ ] OPENAI_API_KEY 是否正确
- [ ] base_url 是否为 `https://integration.coze.cn/api/v3`
- [ ] Integration 是否有足够配额

---

## 📝 进阶配置

### 自定义技能

将技能放入 `/root/.hermes/skills/` 目录:
```
skills/
├── my-custom-skill/
│   ├── SKILL.md
│   └── scripts/
```

### 配置定时任务

使用 `hermes cron` 管理定时任务:
```bash
hermes cron add --name "daily-report" --schedule "0 9 * * *" --command "send_report"
```

### 多模型配置

修改 `config.yaml` 切换模型:
```yaml
model:
  provider: "custom"
  base_url: "https://integration.coze.cn/api/v3"
  model: "auto"  # 或指定具体模型
```

---

## 🔗 相关链接

- [Hermes GitHub](https://github.com/NousResearch/hermes)
- [Coze 扣子文档](https://www.coze.cn/docs)
- [飞书开放平台](https://open.feishu.cn)

---

**最后更新**: 2026-04-19
**作者**: Earth 🦞
