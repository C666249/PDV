# PDV · Presentation Design Vault v0.3

GitHub 仓库供 Agent 调用，GitHub Pages 供人类可视化浏览。六模块、真实 SVG 预览、下载、收藏、搜索、连续分镜、可视化文件树。使用 GitHub Pages 或下载完整仓库后打开 index.html；离线时浏览本地素材，实时目录刷新与外部站点需联网。通过 HTTP 服务打开可读取本地 SVG 源文并换色；file:// 浏览器限制时可预览但换色/文档读取可能不可用。

Agent 入口：AGENTS.md、catalog.json、modules/*/README.md。外部案例只有索引，不冒充原作缩略图。原创分镜并非已验证 PPTX。动效说明见 docs/FMV.md。

## v0.4.0

Preview-first default; explicit external-reference filter; six actual MIT-licensed SVG slides from slide-skill with license and source commit. Browser reads catalog.json at load and periodically while visible; manual sync also reads GitHub tree and discovers unregistered image files. New catalog entries appear after Pages publication; raw discovered files are pending licensing. No guarantee of instant push/websocket updates. Offline fallback retained.
