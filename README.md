# 🚀 Static Site Template

一个用于快速部署静态网站的 GitHub 模板仓库。通过 GitHub Actions 自动打包静态文件并发布到 Release，然后通知部署服务器自动拉取更新。

## ✨ 特性

- 📦 **自动打包** - 推送代码后自动将 `public/` 目录打包为 zip 文件
- 🏷️ **自动发布** - 自动创建/更新 GitHub Release
- 🔔 **Webhook 通知** - 自动通知部署服务器拉取最新版本
- 🛡️ **模板安全** - 模板仓库本身不会触发部署流程
- 🎯 **简单易用** - 只需将静态文件放入 `public/` 目录即可

## 📋 快速开始

### 1. 从模板创建仓库

点击 GitHub 页面上的 **"Use this template"** 按钮，创建你自己的仓库。

或者使用 GitHub CLI：

```bash
gh repo create my-website --template magicskysword/static-site-template --private
```

### 2. 克隆你的仓库

```bash
git clone https://github.com/your-username/my-website.git
cd my-website
```

### 3. 添加你的静态网站

将你的静态网站文件放入 `public/` 目录：

```
public/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── images/
│   └── logo.png
└── ...
```

> ⚠️ **注意**: `public/` 目录下的所有内容都会被打包。确保 `index.html` 在 `public/` 目录的根目录下。

### 4. 配置 Webhook（可选但推荐）

如果你想在发布后自动通知部署服务器更新，需要配置 GitHub Secrets：

1. 进入你的仓库 **Settings** → **Secrets and variables** → **Actions**
2. 添加以下 Secrets：

| Secret 名称 | 说明 | 示例 |
|------------|------|------|
| `DEPLOY_WEBHOOK_URL` | 部署服务器的 Webhook URL | `https://your-server.com/api/update` |
| `DEPLOY_WEBHOOK_TOKEN` | Webhook 验证 Token | `your-secret-token` |

### 5. 推送代码

```bash
git add .
git commit -m "添加我的网站"
git push origin main
```

推送后，GitHub Actions 会自动：
1. ✅ 检查这不是模板仓库
2. 📦 打包 `public/` 目录为 `site-release.zip`
3. 🏷️ 创建/更新 Release（标签: `site-release`）
4. 🔔 调用 Webhook 通知部署服务器（如已配置）

## 📁 目录结构

```
.
├── .github/
│   └── workflows/
│       └── deploy.yml      # GitHub Actions 工作流
├── public/                  # 你的静态网站文件（必需）
│   └── index.html
├── .gitignore
└── README.md
```

## 🔧 工作流说明

### 触发条件

工作流在以下情况触发：

- 向 `main` 分支推送，且修改了 `public/` 目录下的文件
- 手动触发（workflow_dispatch）

### 模板仓库保护

为了防止模板仓库本身触发部署，工作流会检查仓库名称。如果仓库名称包含 `static-site-template`，将跳过部署步骤。

### 手动触发选项

你可以在 GitHub Actions 页面手动触发工作流，并选择是否跳过 Webhook 通知：

1. 进入 **Actions** 标签页
2. 选择 **Build and Release Static Site** 工作流
3. 点击 **Run workflow**
4. 可选择勾选 "跳过 Webhook 通知"

## 🖥️ 配合部署服务器使用

本模板设计为配合 [Web Deployer](https://github.com/magicskysword/deployer) 使用：

### 部署架构

```
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│                 │  Push   │                 │ Webhook │                 │
│   你的电脑      │ ──────► │   GitHub        │ ──────► │   部署服务器    │
│                 │         │   Actions       │         │   (Deployer)    │
└─────────────────┘         └─────────────────┘         └─────────────────┘
                                    │                           │
                                    │ Release                   │ Download
                                    ▼                           ▼
                            ┌─────────────────┐         ┌─────────────────┐
                            │                 │ ◄────── │                 │
                            │ GitHub Releases │         │   静态网站      │
                            │                 │         │                 │
                            └─────────────────┘         └─────────────────┘
```

### 部署服务器配置

在部署服务器上配置以下环境变量：

```env
# 下载地址（替换为你的仓库地址）
BLOG_ZIP_URL=https://github.com/your-username/my-website/releases/latest/download/site-release.zip

# Webhook Token（需与 GitHub Secrets 中的 DEPLOY_WEBHOOK_TOKEN 一致）
UPDATE_TOKEN=your-secret-token
```

详细部署服务器配置请参考 [Deployer README](https://github.com/magicskysword/deployer)。

## 🔗 下载地址格式

Release 发布后，你可以通过以下地址下载打包文件：

```
https://github.com/{用户名}/{仓库名}/releases/latest/download/site-release.zip
```

例如：
```
https://github.com/magicskysword/my-website/releases/latest/download/site-release.zip
```

## ❓ 常见问题

### Q: 为什么工作流没有运行？

A: 请检查：
1. 是否推送到了 `main` 分支
2. 是否修改了 `public/` 目录下的文件
3. 仓库名称是否包含 `static-site-template`（模板仓库会跳过）

### Q: 如何更改打包文件名？

A: 编辑 `.github/workflows/deploy.yml`，修改 `zip` 命令中的文件名和 Release 配置中的 `files` 字段。

### Q: 可以使用其他分支吗？

A: 可以，编辑 `.github/workflows/deploy.yml` 中的 `branches` 配置：

```yaml
on:
  push:
    branches:
      - main
      - production  # 添加其他分支
```

### Q: 如何禁用 Webhook？

A: 有两种方法：
1. 不配置 `DEPLOY_WEBHOOK_URL` 和 `DEPLOY_WEBHOOK_TOKEN` Secrets
2. 手动触发工作流时勾选 "跳过 Webhook 通知"

## 📄 许可证

MIT License

---

**Happy Deploying! 🎉**
