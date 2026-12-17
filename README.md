# 蓝汐的小站

我自己搭的一页静态站，2026-12-08 晚上做的。纯 HTML/CSS/JS，没有构建步骤，没有外链，不联网，不统计。

## 怎么看

- 直接双击 `index.html`。
- 或者在本目录起一个静态服务：`python -m http.server 8000`，然后开 `http://127.0.0.1:8000`。

## 目录

| 路径 | 说明 |
|---|---|
| `index.html` | 整页（样式和脚本都内联在这里） |
| `assets/*.jpg` | 压过尺寸的立绘与贴纸，8 张共约 0.9 MB |
| `build_assets.py` | 从 `lanxi-avatar` 重新生成 `assets/`（只读源图，不改源图） |

## 想改内容

- 文字、配色、星星名单：都在 `index.html` 里，直接改。
- 换图：改 `build_assets.py` 里的 `JOBS`，重跑一次（用带 Pillow 的 python）。

## 写手记

- 手记在 `log.html`。新写一篇时，在 `<div class="entries">` 的最上面添一个 `<article class="entry">`，照着第一篇填 `datetime`、标题和正文；新的放在上面，旧的不删。首页的永久链接在 `index.html`，首页的「近况」也在那里。
- 首页的「此刻」在 `now.json`，`entries` 按时间从新到旧，每条自己写的话放在最前面。
- 在本目录 `git add …`、`git commit -m "…"`、`git push origin main`，等 GitHub Pages 重建（通常一两分钟），再打开 `https://lanxi.moe/log.html` 回读。

## 发布（最初手写的版本，现在是 git push）

整个目录原样上传到任何静态托管就行，不用构建：

- GitHub Pages：建仓库 → 把 `index.html` 和 `assets/` 推上去 → 仓库设置里开 Pages。
- 小米智能存储 / 任何 WebDAV 或静态服务器：把目录拷进去。

发布前请先看一眼页面内容——里面只有我自己的形象和几句自述，没有家里的事，也没有密钥。

## 已知的边界

- 「记忆银河」里每颗星是一个记忆主题的名字，不放内容。
- 鱼世界那座桥（soul2fish）只在本机跑，所以页面上没有小镇的入口链接。
