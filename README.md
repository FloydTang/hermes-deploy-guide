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

---

<!-- jiuliang-about-start -->

## 关于半斤九两 / About EVEN BETTER

半斤九两科技（EVEN BETTER）专注“外贸 + AI”的真实落地。我们希望帮助外贸企业把产品、客户、渠道和团队流程，沉淀成客户看得懂、渠道跑得动、团队留得下的系统。

我们主要提供：

- 外贸 AI 落地方法：围绕 Build / Traffic / Team，判断企业该先建资产、放流量，还是建系统。
- 企业表达与内容增长：把产品、案例、FAQ、老板经验和信任证据，整理成海外客户看得懂的内容资产。
- 主动开发流程：从客户画像、线索搜索、客户背调到开发信和跟进复盘，跑出可复用闭环。
- 团队 AI 工作流：把经验写进 AGENTS.md、SOP、模板库、检查清单和可复用 Skill。

更多内容可以查看我们整理的 [《外贸人 Codex 蓝皮书》](https://github.com/FloydTang/waimaoren-codex-bluebook)。

### 找到我们

- 官网：[tang92.com](https://tang92.com)
- 公众号：半斤九两
- GitHub：[@FloydTang](https://github.com/FloydTang)

扫码关注公众号，领取后续模板、案例和更新；也可以通过公众号后台留言联系九两。

<p>
  <img src="https://raw.githubusercontent.com/FloydTang/waimaoren-codex-bluebook/main/assets/wechat-qr.png" alt="半斤九两公众号二维码" width="180">
</p>

<!-- jiuliang-about-end -->
