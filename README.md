# Hermes Agent 一键部署包

> 专为扣子云端服务器设计的 Hermes Agent 快速部署方案

## 🎯 适用场景

- 已在扣子云端部署 OpenClaw 龙虾
- 希望在同一服务器上部署 Hermes Agent
- 需要连接 Coze API 和飞书 Bot
- 想要一键复制、快速复现的部署流程

## 📦 包含内容

```
hermes-deploy-guide/
├── README.md              # 本文件
├── SKILL.md              # 完整部署指南
├── scripts/
│   └── install.sh        # 一键安装脚本
└── templates/
    ├── config.yaml       # 配置文件模板
    ├── .env.example      # 环境变量模板
    └── SOUL.md.example   # 人格配置模板
```

## 🚀 快速开始

### 方式一：使用一键脚本（推荐）

```bash
# 1. 克隆或下载本仓库
git clone https://github.com/your-repo/hermes-deploy-guide.git
cd hermes-deploy-guide

# 2. 运行安装脚本
chmod +x scripts/install.sh
./scripts/install.sh

# 3. 配置环境变量
nano /root/.hermes/.env
# 填入你的 Coze API Key 和飞书应用凭证

# 4. 启动 Gateway
hermes gateway run &

# 5. 验证部署
hermes status
hermes doctor
```

### 方式二：手动部署

参考 [SKILL.md](./SKILL.md) 中的详细步骤逐步配置。

## 🔧 配置说明

### 必需配置项

| 配置项 | 说明 | 获取方式 |
|--------|------|----------|
| `OPENAI_API_KEY` | Coze Integration API Key | Coze Bot → 发布 → API → 令牌 |
| `FEISHU_APP_ID` | 飞书应用 ID | 飞书开放平台 → 应用详情 |
| `FEISHU_APP_SECRET` | 飞书应用密钥 | 飞书开放平台 → 应用详情 |

### 可选配置项

- **人格配置**: 编辑 `/root/.hermes/SOUL.md` 自定义 AI 性格
- **模型参数**: 编辑 `/root/.hermes/config.yaml` 调整模型设置
- **记忆设置**: 在 `config.yaml` 中配置记忆功能

## 📁 部署后目录结构

```
/root/.hermes/
├── config.yaml           # 主配置文件
├── .env                  # 环境变量（需手动配置）
├── SOUL.md              # 人格配置
├── hermes-agent/        # Hermes 核心代码
├── skills/              # 技能库
├── memories/            # 记忆数据
├── logs/                # 日志文件
├── cron/                # 定时任务
└── sessions/            # 会话数据
```

## 🛠️ 常用命令

```bash
# 查看状态
hermes status

# 诊断检查
hermes doctor

# 查看日志
hermes logs

# 更新 Hermes
hermes update

# 重启 Gateway
hermes gateway restart

# 停止 Gateway
hermes gateway stop
```

## ⚠️ 注意事项

1. **环境隔离**: Hermes 和 OpenClaw 共享同一服务器但独立运行
2. **端口冲突**: Gateway 默认使用 8080 端口，确保未被占用
3. **权限管理**: `.env` 文件包含敏感信息，已设置 600 权限
4. **持久化运行**: 使用 `hermes gateway run &` 后台运行，或使用 systemd/nohup

## 🔗 相关资源

- [Hermes GitHub](https://github.com/NousResearch/hermes)
- [Coze 扣子](https://www.coze.cn)
- [飞书开放平台](https://open.feishu.cn)

## 📝 更新日志

### v1.0.0 (2026-04-19)
- 初始版本发布
- 支持扣子云端服务器一键部署
- 集成 Coze API 和飞书 Bot

---

**作者**: Earth 🦞  
**许可证**: MIT
