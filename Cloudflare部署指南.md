# Cloudflare Pages 部署指南

> 国内访问更快、免费、自动部署、维护方式不变

---

## 一、前置准备

### 1. 注册 GitHub 账号（如果还没有）
- 访问 https://github.com 注册
- 即使国内访问 GitHub 网页偶尔慢，但只需要在部署时用一次，之后访问网站走的是 Cloudflare

### 2. 注册 Cloudflare 账号
- 访问 https://dash.cloudflare.com/sign-up
- 邮箱注册即可，免费

---

## 二、第 1 步：把代码传到 GitHub

> ⚠️ **重要**：Git 仓库已经由 WorkBuddy 在 `portfolio/` 文件夹里初始化好了，
> 23 个文件已提交到 `main` 分支。**不要用 New repository，要用 Add local repository。**

### 用 GitHub Desktop（图形化，最简单）

1. 下载安装 GitHub Desktop：https://desktop.github.com
2. 登录你的 GitHub 账号
3. 点击 **File → Add local repository...**（注意是 Add，不是 New）
4. 路径选择：`D:\KTA个人项目\2026作品集网站\wbd\portfolio`
5. 点击 **Add repository**
6. 此时左侧显示 "No changes"（因为已经提交过了），顶部有蓝色按钮 **Publish repository**
7. 点击 **Publish repository**
8. 在弹出窗口中：
   - Name 保持 `portfolio`
   - **不要勾选** "Keep this code private"（必须公开）
   - 点击 **Publish repository**

等待上传完成（3 个视频文件较大，可能需要 3-5 分钟）。

---

## 三、第 2 步：在 Cloudflare 创建项目

1. 登录 https://dash.cloudflare.com
2. 左侧菜单点击 **Workers & Pages**
3. 点击 **Create application**
4. 选择 **Pages** 标签
5. 点击 **Connect to Git**

### 连接 GitHub

6. 选择 **GitHub**
7. 授权 Cloudflare 访问你的 GitHub：
   - 点击 **Install Cloudflare's GitHub App**
   - 选择你的账号
   - 选择 "Only select repositories"
   - 勾选 `portfolio`
   - 点击 **Install & Authorize**

### 选择仓库

8. 回到 Cloudflare 页面，在仓库列表中点击 `portfolio`
9. 点击 **Begin setup**

### 配置部署

10. **Project name**: `kris-portfolio`（或任意英文名，会成为网址的一部分）
11. **Production branch**: `main`
12. **Build settings**：
    - Framework preset: 选 **None**
    - Build command: **留空**
    - Build output directory: 填 `/`（就是斜杠，表示根目录）
    - Root directory: 留空
13. 点击 **Save and Deploy**

### 等待部署

14. 等待 1-3 分钟，状态变成 **Success**
15. 在页面顶部会显示你的网址：

```
https://kris-portfolio.pages.dev
```

**这就是你的网站地址！** 可以立即在国内访问测试。

---

## 四、后续更新网站（最关键的部分）

更新流程**完全不变**，还是改 `works.js`：

### 方法 A：GitHub 网页直接改（小修改推荐）

1. 打开 https://github.com，进入 `portfolio` 仓库
2. 点击 `works.js`
3. 点铅笔图标 ✏️
4. 改内容
5. 点 **Commit changes**

→ Cloudflare 检测到更新后**自动重新部署**，1-2 分钟后网站更新。

### 方法 B：本地改 + GitHub Desktop（大修改推荐）

1. 本地改文件（或让我帮你改）
2. 打开 GitHub Desktop
3. 左下角填 Summary（如"新增2张作品"）
4. 点 **Commit to main**
5. 点 **Push origin**

→ Cloudflare 自动部署，1-2 分钟后网站更新。

---

## 五、添加新图片/视频的注意事项

### 图片
- 直接放进 `images/` 文件夹
- GitHub Desktop 会自动检测到新文件
- 记得在 `works.js` 里添加对应的作品记录

### 视频
- **单个文件不能超过 25MB**（Cloudflare Pages 建议限制）
- 你的 3 个视频如果都小于 25MB 可以直接传
- 如果超了，有两个选择：
  - **方案 1**：压缩视频（可以用 https://handbrake.fr 免费压缩）
  - **方案 2**：视频传到腾讯云 COS / 阿里云 OSS，把外链填到 `works.js` 的 `video` 字段

---

## 六、自定义域名（可选，进阶）

如果你有自己的域名（如 `kristang.design`）：

1. 在 Cloudflare Pages 项目里点 **Custom domains**
2. 点 **Set up a custom domain**
3. 输入你的域名
4. 按提示在你的域名服务商处添加 CNAME 记录指向 `kris-portfolio.pages.dev`
5. 等待 DNS 生效（几分钟到几小时）

---

## 七、对比总结

| 项目 | GitHub Pages | Cloudflare Pages |
|------|-------------|-----------------|
| 费用 | 免费 | 免费 |
| 国内访问 | 慢/不稳定 | 较快/稳定 |
| 自动部署 | 推送后自动 | 推送后自动 |
| 维护方式 | 改 works.js | 改 works.js（完全一样） |
| 单文件限制 | 100MB | 建议 25MB |
| 自定义域名 | 支持 | 支持 |

---

## 八、常见问题

**Q: GitHub Desktop 打开仓库后看不到待提交文件？**
A: 这是正常的。文件已经提交过了，所以显示 "No changes"。只有你修改文件后，这里才会显示改动。直接点 **Publish repository** 上传即可。

**Q: 部署失败怎么办？**
A: 在 Cloudflare Pages 项目里点 **Deployments** 标签查看日志，通常是 `works.js` 语法错误，检查逗号和引号。

**Q: 国内还是有点慢？**
A: Cloudflare 的免费节点偶尔会波动。如果追求极致速度，需要用国内云服务（腾讯云/阿里云）+ 备案。

**Q: 想同时保留 GitHub Pages 和 Cloudflare？**
A: 可以，两个都开，互为备份。但日常分享用 Cloudflare 的地址。

**Q: 网站改错了能回滚吗？**
A: 能。Cloudflare Pages 的 Deployments 里每个历史版本都能一键回滚。GitHub 也有完整的提交历史。

---

_最后更新：2026-07-05_
