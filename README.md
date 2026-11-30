# 错题日清 · 报告

一个仓库里的两份报告，发布后各有一个独立链接。

| 报告 | 路径 | 发布后的地址 |
| --- | --- | --- |
| 赛道竞品横评 | `landscape/index.html` | `https://<用户名>.github.io/<仓库名>/landscape/` |
| 用户口碑洞察 | `voc/index.html` | `https://<用户名>.github.io/<仓库名>/voc/` |
| 报告索引 | `index.html` | `https://<用户名>.github.io/<仓库名>/` |

## 发布步骤

1. 在 GitHub 新建一个空仓库，例如 `cuoti-riqing`，不要勾选添加 README。
2. 把本目录下的全部内容推上去：

```bash
cd cuoti-riqing
git init
git add .
git commit -m "错题日清：竞品横评与用户口碑两份报告"
git branch -M main
git remote add origin git@github.com:<用户名>/cuoti-riqing.git
git push -u origin main
```

3. 打开仓库的 Settings → Pages，Source 选择 `Deploy from a branch`，Branch 选择 `main`，文件夹选择 `/ (root)`，保存。
4. 等一两分钟，访问 `https://<用户名>.github.io/cuoti-riqing/` 即可看到索引页，两个子路径分别是两份报告。

仓库根目录已放 `.nojekyll`，避免 GitHub Pages 的 Jekyll 处理把下划线开头的文件忽略掉。两份报告都是单文件 HTML，图表用 CDN 上的 TailwindCSS 与 Chart.js 渲染，打开时需要能访问外网。
