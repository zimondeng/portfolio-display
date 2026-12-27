# 作品集展示控制

这个仓库只决定个人作品集上显示哪些研究和文章。不改 researcher-wiki，也不改 article-wiki。

默认两个名单都是空的，所以作品集的研究看板和文章看板默认不展示条目。由你自己往 `display.json` 里加要展示的内容。

编辑 `display.json`：

- `research` 里加研究项目，格式为 `{"slug": "layerfs", "topic": "AI Agent 与信息"}`。`slug` 对应 researcher-wiki 的 `wiki/projects/<slug>.md`
- `articles` 里加文章，格式为 `{"id": "2137105307126092045", "topic": "AI Agent"}`。`id` 对应 article-wiki 的 `wiki/articles/<id>.md`
- `topic` 是作品集上的文件夹名称
- 从名单里删掉一项，作品集就不显示它
- 名单为空时，对应看板为空
