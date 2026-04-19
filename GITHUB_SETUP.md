# GitHub 仓库设置指南

## 方案一：使用 GitHub CLI（推荐）

```bash
# 1. 登录 GitHub
gh auth login

# 2. 创建仓库（公开或私有）
gh repo create hermes-deploy-guide --public --source=. --remote=origin --push

# 或者创建私有仓库
git repo create hermes-deploy-guide --private --source=. --remote=origin --push
```

## 方案二：使用 Git 命令

```bash
# 1. 在 GitHub 网页上创建空仓库
# 访问: https://github.com/new
# 填写仓库名: hermes-deploy-guide
# 选择 Public 或 Private

# 2. 获取仓库地址（替换 YOUR_USERNAME）
# HTTPS: https://github.com/YOUR_USERNAME/hermes-deploy-guide.git
# SSH: git@github.com:YOUR_USERNAME/hermes-deploy-guide.git

# 3. 添加远程仓库
git remote add origin https://github.com/YOUR_USERNAME/hermes-deploy-guide.git

# 4. 推送代码
git push -u origin master
```

## 方案三：直接上传（最简单）

1. 访问 https://github.com/new
2. 填写仓库名: `hermes-deploy-guide`
3. 选择 **Public**（或 Private）
4. 点击 **Create repository**
5. 在 "Quick setup" 页面选择 **Uploading an existing file**
6. 拖拽或选择以下文件上传：
   - README.md
   - SKILL.md
   - PROMPT.md
   - scripts/install.sh
   - templates/config.yaml
   - templates/.env.example
   - templates/SOUL.md.example

## 获取仓库地址

推送后，仓库地址格式为：
```
https://github.com/YOUR_USERNAME/hermes-deploy-guide
```

## 分享给他人

将以下信息分享给需要使用的人：

1. **GitHub 仓库地址**: `https://github.com/YOUR_USERNAME/hermes-deploy-guide`
2. **快速部署命令**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/hermes-deploy-guide.git
   cd hermes-deploy-guide
   chmod +x scripts/install.sh
   ./scripts/install.sh
   ```
3. **或者直接复制 PROMPT.md 中的提示词**

---

**提示**: 确保 `.env` 文件不会被推送到 GitHub（已在 .gitignore 中排除）
