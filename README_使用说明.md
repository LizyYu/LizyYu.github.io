# 个人网站（Quarto 版）使用说明

设计和原来的 index_v3_1.html 完全一样，只是换成了 Quarto 项目：以后加项目页可以直接写 Markdown，甚至放 Python 代码和图表。

## 文件夹里有什么

| 文件 | 作用 |
|---|---|
| `index.qmd` | 首页：简介、Selected work、Independent projects、Research、About |
| `path.qmd` | My Path 和完整的 Research 列表 |
| `projects/coinbase-nowcast.qmd` | Coinbase 项目详情页（Markdown 写的） |
| `_partials/travel-map.md` | About 里的世界地图（一般不用动） |
| `_partials/nav.html`、`nav-sub.html` | 顶部菜单。改菜单两个文件都要改，`nav-sub.html` 给 projects 文件夹里的页面用 |
| `_partials/footer.html` | 页脚 |
| `assets/style.css` | 全站样式（含深色模式和手机版） |
| `_variables.yml` | GitHub 用户名，改一次全站生效 |
| `_quarto.yml` | 网站设置 |
| `docs/` | 生成好的网站，上传 GitHub 用的就是这个文件夹。**不要手动改 docs 里的文件**，每次重新生成都会被覆盖 |

## 第一次使用

1. **安装 Quarto**：到 https://quarto.org/docs/get-started/ 下载 macOS 安装包，双击安装。
2. **打开终端，进入这个文件夹**，运行：
   ```
   quarto preview
   ```
   浏览器会自动打开网站。改任何 .qmd 文件并保存，页面会自动刷新。
3. **填 GitHub 用户名**：
   - `_variables.yml` 里的 `YOUR-USERNAME` 换成你的用户名
   - `_quarto.yml` 里 `site-url` 的 `YOUR-USERNAME` 也换掉
4. **放简历**：把公开版简历（建议去掉电话号码）放进 `assets/`，文件名 `Lizhihan_Yu_Resume.pdf`。

## 发布到 GitHub Pages

1. 运行 `quarto render`，生成最新的 `docs/` 文件夹。
2. 在 GitHub 新建仓库，名字必须是 `LizyYu.github.io`。
3. 把整个文件夹（包括 `docs/`）上传到仓库。
4. 仓库 Settings → Pages → Source 选 “Deploy from a branch”，Branch 选 `main`，文件夹选 `/docs`，保存。
5. 几分钟后网址就是 `https://LizyYu.github.io`。

以后每次改完：`quarto render` → 上传 → 网站自动更新。

## 以后加一个项目

1. 复制 `projects/coinbase-nowcast.qmd`，改文件名和内容。正文用 Markdown 写：`## 标题`、`- 列表`、`**粗体**`。
2. 在 `index.qmd` 的 Independent projects 里，复制一张卡片（`<a class="card work proj" ...>` 到 `</a>`），改链接和文字。
3. 想在页面里直接跑 Python 画图，可以写代码块：
   ````
   ```{{python}}
   import pandas as pd
   ```
   ````
   需要电脑上装好 Python 和 Jupyter。

## 首页文字怎么改

首页和 My Path 是 HTML 写的（为了保留现在的设计）。打开 `index.qmd`，直接找到要改的英文句子替换就行，`<p>`、`<span>` 这些标签不要删。
