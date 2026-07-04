# 个人作品集网站 — 使用指南

## 文件结构
```
portfolio/
├── index.html      ← 网站主文件（不需要改动）
├── works.js        ← 作品数据文件（只改这里！）
├── resume.pdf      ← 你的简历（替换为真实文件）
└── README.md       ← 本文件
```

## 如何修改个人信息

打开 `works.js`，修改顶部的 `SITE_CONFIG`：

```js
const SITE_CONFIG = {
  name: "你的名字",               // 显示在导航和Hero
  tagline: "AI Creative · 设计师", // Hero副标题
  bio: "关于我的介绍...",          // 关于我段落
  skills: ["技能1", "技能2"],       // 技能标签
  email: "your@email.com",         // 联系邮箱
  github: "https://github.com/xx", // GitHub链接
  behance: "...",                  // Behance链接
  instagram: "...",                // Instagram链接
  resumeFile: "resume.pdf",        // 简历文件名
  watermarkText: "© 你的名字",     // 水印文字
};
```

## 如何新增作品

在 `works.js` 的 `WORKS` 数组里追加一条记录：

```js
{
  id: 13,                          // 唯一编号（递增）
  title: "作品标题",
  category: "ai-illustration",     // 见下方分类说明
  thumb: "images/work13-thumb.jpg",// 缩略图（建议宽600px）
  full: "images/work13-full.jpg",  // 大图（点击查看）
  desc: "作品描述...",
  tools: ["Midjourney", "PS"],
  year: 2026,
},
```

### 视频作品格式：
```js
{
  id: 14,
  title: "视频作品",
  category: "ai-video",
  thumb: "images/video14-cover.jpg", // 封面图
  video: "videos/work14.mp4",        // 视频文件
  desc: "描述...",
  tools: ["Runway", "PR"],
  year: 2026,
},
```

### 分类代码：
| 分类 | category 值 |
|------|-------------|
| AI 插画 | `ai-illustration` |
| AI 视频 | `ai-video` |
| 原创设计 | `original-design` |

## 如何替换占位图片

1. 在 `portfolio/` 文件夹下新建 `images/` 和 `videos/` 文件夹
2. 把图片/视频放进去
3. 把 `works.js` 里的 `thumb`、`full`、`video` 改成相对路径
4. 建议图片压缩到 < 500KB，视频 < 20MB

## 托管到 GitHub Pages（免费）

1. 在 GitHub 新建一个仓库（如 `portfolio`）
2. 把整个 `portfolio/` 文件夹的内容上传到仓库
3. 进入 Settings → Pages → Branch 选 `main` / 文件夹选 `/root`
4. 等1分钟，访问 `https://你的用户名.github.io/portfolio`

## 自定义域名（可选）

在仓库根目录新建 `CNAME` 文件，内容只填你的域名：
```
yournamedesign.com
```
然后在域名解析添加 CNAME 记录指向 `你的用户名.github.io`

---

> 修改 `works.js` → Git commit + push → 网站自动更新，无需其他操作。
