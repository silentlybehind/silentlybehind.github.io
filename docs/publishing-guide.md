# 浩海紫冰发文手册（预览稿）

文章和文档都在主站仓库的 `master` 分支维护。用 GitHub 网页即可操作，主站会通过 GitHub Pages 发布。

[主站仓库](https://github.com/silentlybehind/silentlybehind.github.io/tree/master) · [线上首页](https://silentlybehind.github.io/#articles)

## 1. 已在微信或其他平台发布

1. 打开记录页文件，点铅笔编辑。搜索「软件开发正在进入奇点」，在同一个列表顶部插入新条目。替换示例中的链接、标题和分类。

   ```html
   <li><a href="https://example.com/article">文章标题</a> · AI 阅读整理</li>
   ```

   [编辑前查看记录页文件](https://github.com/silentlybehind/silentlybehind.github.io/blob/master/records/index.html)

2. 如果希望新文章也显示在首页，在首页文件里找到 `<ol class="post-list">`。复制下面的条目，按发布日期插到相应位置。日期写原文页面标注的发布日期，标题和链接用原文信息。

   ```html
   <li class="post-row">
     <time datetime="2027-01-05">2027-01-05</time>
     <h3><a href="https://example.com/article">文章标题 <span class="external-arrow" aria-hidden="true">↗</span></a></h3>
     <span class="post-category">AI 阅读整理</span>
   </li>
   ```

   上面日期是示例，两处日期要一起替换。原文日期无法确认时，可先只加到「记录」页，核实后再加到首页。首页从左到右是日期、标题、分类。 [查看首页文件](https://github.com/silentlybehind/silentlybehind.github.io/blob/master/index.html)

## 2. 在本站发布自己的正文

1. 在主站仓库选择 **Add file → Create new file**。文件名输入完整路径，例如 `2027/01/05/my-post/index.html`。上线后的文章地址就是 `/2027/01/05/my-post/`。
2. 可以复制已有文章的 HTML，替换页面标题、正文标题、摘要、发布日期和 `post-body` 内的正文，并把 `canonical` 和 `og:url` 改成新文章自己的完整网址。手头如果是 Word 或 Markdown，可以先把正文转为 HTML，再填进文章页。 [现有文章示例](https://github.com/silentlybehind/silentlybehind.github.io/blob/master/2020/01/28/hello-world/index.html)
3. 在首页加文章入口。可以沿用上面的三列模板，把链接换成 `/2027/01/05/my-post/`，删除外链箭头，分类按实际内容填写。
4. 在归档文件里复制一条现有的 `<article>`，更新标题、日期和链接，放到对应年份。 [查看归档文件](https://github.com/silentlybehind/silentlybehind.github.io/blob/master/archives/index.html)

如果只是分享 PDF 或 ZIP 下载，可把文件上传到主站的 `files/` 目录，再在记录页添加链接，例如 `/files/my-guide.pdf`。文件会随站点公开，上传前检查内容。

## 3. 更新已经发布的文章或文档

- 改正文或错字时，打开原文件直接编辑，保留原路径，已有链接就能继续打开。
- 改标题时，同时检查正文标题、浏览器页签标题以及首页和归档里的标题。
- 修正首页日期时，同时修改 `datetime` 和页面上显示的日期。已有 `title` 或 `aria-label` 日期说明的条目，也要同步更新。

## 4. 先预览，再发布

- **只想预览**时，可在本地编辑。在主站仓库根目录运行 `python3 -m http.server 8766 --bind 127.0.0.1`，打开 [本地预览](http://127.0.0.1:8766/)。GitHub 网页上的 **Preview** 适合核对 HTML 改动，整页排版以本地浏览器为准。
- **准备上线**时，单文件修改可以直接提交到 `master`。如果同时新增正文、首页入口和归档条目，先在同一个新分支完成所有改动，再提交并合并一个 Pull Request。
- **发布后检查**首页首列日期、文章正文或外链，以及归档入口。Pages 构建进度可以在 Actions 查看。 [查看 GitHub Actions](https://github.com/silentlybehind/silentlybehind.github.io/actions)

## 当前待确认

首页两篇微信文章目前显示的是本站收录日期。获取微信原文发布日期后，可按第 3 节更新第一列。
