# X-Photo-Collection

X 照片收录 · A collection of photos shared on X (formerly Twitter)

🖼️ **在线画廊 / Online gallery**: https://ahq-xhfqj.github.io/X-Photo-Collection/

> 这里是 **ahq-xhfqj** 的个人照片收录站，收集与整理发布在 X（原 Twitter）上的照片，并尽量保留原帖链接，方便回溯来源与欣赏原作。
> *A personal photo collection by **ahq-xhfqj** — gathering photos shared on X (formerly Twitter), with original-post links preserved whenever possible for traceability and appreciation.*

## 简体中文

用于收录和整理发布在 X（原 Twitter）上的照片。照片保存在 `ing/` 目录，并通过 GitHub Pages 提供网页画廊浏览（`index.html`）。

### 目录结构

    ├── index.html    # 网页画廊（GitHub Pages 入口）
    ├── photos.json   # 照片来源清单（可选，见下文）
    └── ing/          # 照片文件（jpg / png）

### 如何添加照片

1. 将照片（jpg / png）上传到 `ing/` 目录；
2. 网页画廊会自动显示新照片——页面打开时会从仓库拉取最新文件清单，无需修改任何代码；
3. （可选）在 `photos.json` 中为照片补充原帖链接与备注：

    [
      { "name": "HY029pZbcAAZXt-.jpg", "url": "https://x.com/example/status/1234567890", "note": "作者 @example" }
    ]

填写 `url` 后，画廊中对应照片会显示角标和「原帖 ↗」链接；`note` 会显示在图片查看器中；留空则不显示。

### 版权声明

请尊重照片作者的版权及原帖的使用要求；转载或使用照片前，请确认已获得必要授权，并尽可能保留来源链接和作者信息。

## English

A collection of photos shared on X (formerly Twitter), browsable through an online gallery powered by GitHub Pages (`index.html`).

### Structure

    ├── index.html    # the gallery page (GitHub Pages entry)
    ├── photos.json   # optional manifest linking photos to their original posts
    └── ing/          # photo files (jpg / png)

### Adding photos

1. Upload photos (jpg / png) to `ing/`;
2. The gallery picks up new photos automatically — it fetches the live file list from the repo when opened, no code changes needed;
3. Optional: add an entry in `photos.json` to link a photo to its original post:

    [
      { "name": "HY029pZbcAAZXt-.jpg", "url": "https://x.com/example/status/1234567890", "note": "by @example" }
    ]

When `url` is set, the gallery shows a badge and an "Original post ↗" link for that photo; `note` appears in the viewer. Leave empty to hide.

### Copyright

Please respect photographers' copyrights and the terms of the original posts. Before reposting or using any photos, make sure you have the necessary permission, and preserve source links and creator credits whenever possible.