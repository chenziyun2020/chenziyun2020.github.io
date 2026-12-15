# [Ziyun Chen](https://chenziyun2020.github.io/)

Personal academic homepage built with [al-folio](https://github.com/alshedivat/al-folio/tree/7bddee7c35615d1d8445013d690eb1632d5aeb9d) and Jekyll. The theme is supplied by `al_folio_core` 1.0.15. The original template's license is in [LICENSE](LICENSE).

## 填写内容

这是公开仓库。推送后，源码和提交历史立即公开。网站由 GitHub Actions 手动发布。

| 位置 | 用途 |
| --- | --- |
| [\_pages/about.md](_pages/about.md) | `subtitle` 填单位或职位，第二条 `---` 之后用 Markdown 写简介。 |
| [\_pages/publications.md](_pages/publications.md) | 在第二条分隔线下写纯文本或 Markdown。 |
| [\_bibliography/papers.bib](_bibliography/papers.bib) | 可选。BibTeX 条目按年份倒序分组，每篇使用不同的引用键。 |
| [\_data/socials.yml](_data/socials.yml) | 编辑首页左上角的 GitHub、邮箱和 Google Scholar 链接。 |
| [\_config.yml](_config.yml) | 姓名、网址、站点说明，以及 `scholar` 中要在论文作者列表里突出显示的名字。 |
| [assets/img](assets/img) | 照片放在这里。在简介文件中启用 `profile`，确保 `image` 和文件名一致。 |
| [assets/pdf](assets/pdf) | 存放准备公开的论文 PDF。`cv.pdf` 已从 Git 和 Jekyll 构建中排除。 |

导航栏显示 About 和 Publications。以后要公开 CV，请先检查 PDF 内容和元数据，再移除 `.gitignore` 和 `_config.yml` 的 `exclude` 列表中对应的排除项，将 `cv_path` 设为 `"/assets/pdf/cv.pdf"`，连同 PDF 一起提交。

### 导航和标题

首页的导航名称取自 `_pages/about.md` 的 `title`。论文页的导航短标题、主标题和作者排序说明分别来自 `_pages/publications.md` 中的 `nav_title`、`title` 和 `description`。

### 直接粘贴论文列表

直接修改源码时，保留 `_pages/publications.md` 顶部两条分隔线之间的设置，在第二条分隔线下方写内容。段落之间留空行，段落内强制换行可以在行尾加两个空格。标题加粗和链接均为可选项。

    **Paper Title**
    Author A, Author B
    Conference Name, 2026
    [PDF](https://example.org/paper.pdf)

### 可选的 BibTeX 列表

使用两种方式时，手写内容显示在上方。年份分组、搜索和首页精选只针对随后显示的 BibTeX 部分。不要在两栏重复填写同一篇论文。

下方示例只用于说明字段。请换成自己的信息，删除不需要的字段。标准 BibTeX 也可以直接使用。

```bibtex
@inproceedings{author2026title,
  title       = {Paper Title},
  author      = {Chen, Ziyun and Last, First},
  booktitle   = {Conference Name},
  year        = {2026},
  pdf         = {paper.pdf},
  code        = {https://github.com/OWNER/REPO},
  bibtex_show = {true},
  selected    = {true}
}
```

- `pdf` 可以写 `assets/pdf/` 下的文件名或完整网址。若有 arXiv 版本，可加 `arxiv = {YYMM.NNNNN}`。
- 在 `_pages/about.md` 设置 `selected_papers: true` 后，含 `selected = {true}` 的条目也会出现在首页。

## 可选的本地预览

如果已经有 Ruby 3.3、Bundler、Node.js 和 ImageMagick，在源码根目录运行以下命令。Windows 可在 WSL 中进行。只用 GitHub Actions 构建时，无需在本机安装这些工具。

```sh
bundle install
bundle exec jekyll serve --host 127.0.0.1
```

打开 [本地预览](http://127.0.0.1:4000/)。修改 `_config.yml` 后请重启服务。

## 更新网站

在本地仓库根目录提交修改。例如，更新简介和论文列表后运行以下命令。

```sh
git status --short
git add _pages/about.md _pages/publications.md
git diff --cached
git commit -m "Update bio and publications"
git push
```

1. 打开 [Build or publish](https://github.com/chenziyun2020/chenziyun2020.github.io/actions/workflows/pages.yml)，点击 **Run workflow**，选择 `main` 分支。
2. 勾选 **Publish this version on GitHub Pages** 并运行。留空只做构建检查。
3. 等待 `build` 和 `deploy` 成功后，检查[首页](https://chenziyun2020.github.io/)和[论文页](https://chenziyun2020.github.io/publications/)。

更多选项见 [al-folio 自定义说明](https://github.com/alshedivat/al-folio/blob/main/docs/CUSTOMIZE.md) 和 [GitHub Pages 文档](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。
