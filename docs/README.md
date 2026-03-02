# GitHub Pages 发布说明

1. 把仓库推送到 GitHub。
2. 在仓库 `Settings -> Pages` 中选择：
   - `Source`: `Deploy from a branch`
   - `Branch`: `main`（或你的发布分支）
   - `Folder`: `/docs`
3. 保存后等待 1-3 分钟，访问：
   - `https://<你的用户名>.github.io/<仓库名>/`
   - `https://<你的用户名>.github.io/<仓库名>/privacy.html`
   - `https://<你的用户名>.github.io/<仓库名>/terms.html`

当前 App 默认链接配置为：
`https://xwang.github.io/app-004-sonicpassport/privacy.html` 和 `.../terms.html`。
如果你的用户名或仓库名不同，请修改 `sonicpassport-iOS/sonicpassport/Store/AppStore+Constants.swift` 的 `docsBaseURL`。
