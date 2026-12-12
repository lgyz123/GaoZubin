# 高祖兵山水画廊

原创山水画展示与收藏咨询站点，部署在 <https://gaozubing.cn>。
Hugo 0.135（extended）+ [hugo-theme-gallery](https://github.com/nicokaiser/hugo-theme-gallery) 主题（git submodule）。

## 本地开发

```bash
git submodule update --init
hugo server -D
```

## 新增一幅作品

1. 把画作图片放进 `content/albums/`，文件名即画名，如 `云山深处.jpg`。
2. 在同目录新建同名 `.md`，front matter 参考已有作品：
   `title` / `date` / `categories`（只写一个主分类）/ `keywords`（题材词，可多个）/
   `photos`（`image` 写图片文件名，`cover: true` 为封面，`desc` 为作品说明）。
3. 图片会自动生成 WebP 缩略图与 srcset，不需要手动压缩或拷贝到 static。

也可以通过站点的 `/admin/`（Decap CMS）在线编辑，图片会上传到 `static/uploads/`。

## 多语言

站点有中文（默认，根路径）、English（`/en/`）、日本語（`/ja/`）三版，
页面右上角切换，同一页面不混排语言。界面文案在 `i18n/{zh,en,ja}.yaml`，
菜单与站点描述/关键词在 `hugo.toml` 的 `[languages.*]` 里。
新增作品时除了中文 `.md`，还要补同名 `.en.md` 和 `.ja.md`
（标题、分类、关键词、描述译好，`photos.image` 写同一个图片文件名），
否则该作品只出现在中文版。

## 部署

推送到 `main` 分支后，GitHub Actions 自动构建并发布到 `gh-pages` 分支（GitHub Pages）。
`public/`、`resources/_gen/`、`node_modules/` 是构建产物，已在 `.gitignore` 中，不要提交。
