# Space of Jia

这是一个使用 Jekyll 和 Minima 主题构建、托管在 GitHub Pages 上的博客，并在 Minima 基础上自定义了首页布局和样式。

## 发布文章

1. 在 `_posts` 目录中新建 Markdown 文件，文件名使用 `年-月-日-标题.md` 格式，例如：

   ```text
   _posts/2026-12-29-my-story.md
   ```

2. 在文件开头添加文章信息，然后编写正文：

   ```markdown
   ---
   title: 文章标题
   date: 2026-12-29 12:00
   category: 分类
   ---

   这里开始写文章内容。
   ```

   日期应与文件名中的日期一致。正文支持标准 Markdown。

3. 将改动提交并推送到 `main` 分支：

   ```bash
   git add _posts/2026-12-29-my-story.md
   git commit -m "Add a blog post"
   git push origin main
   ```

   推送后，GitHub Pages 会自动构建并发布网站。可在仓库的 **Actions** 页面查看构建状态。

## GitHub Pages 配置

如果尚未启用 Pages，请在仓库 **Settings → Pages** 中，将 **Build and deployment** 的来源设为 **Deploy from a branch**，分支选择 `main`，目录选择 `/(root)` 并保存。配置完成后，网站地址为 <https://jiamh2024.github.io/>。
