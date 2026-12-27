# 作品集展示控制

这个仓库只决定个人作品集上显示哪些研究和文章。不改 researcher-wiki，也不改 article-wiki。

编辑 `display.json`：

- `research` 里的 `slug` 对应 researcher-wiki 的 `wiki/projects/<slug>.md`
- `articles` 里的 `id` 对应 article-wiki 的 `wiki/articles/<id>.md`
- `topic` 是作品集上的文件夹名称
- 从名单里删掉一项，作品集就不显示它
- wiki 里新增加、但名单里没有的条目，不会出现在作品集上

当前名单包含现有的 20 个研究项目和 4 篇文章。
