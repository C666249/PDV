# PDV · Agent usage

Read catalog.json first, select by module and resource ID, then read modules/<module>/README.md and actual asset files. Do not force any one style on other projects. Respect independent licenses; Canva and external works are links, not bundled copies. For editable PPTX, recreate native text and key shapes instead of flattening SVG slides. Preserve shared object identity for Morph. Validate final rendered PPTX before claiming compatibility or fidelity. Update catalog.json and rebuild the embedded catalog/snapshot in index.html when adding resources; keep unique IDs and source/license fields.

## Live visual catalog (v0.4.0)

Catalog entries are read by the browser at runtime, and public GitHub tree discovery lists newly added SVG/PNG/JPG/WebP/GIF under assets/, layouts/, morph/ as pending registration. Add explicit id, module, title, preview, source, source_url, license, usage and actual path to catalog.json to promote these to curated entries. Do not download or reuse pending entries until license is checked. Preserve upstream license files. Do not use external reference-only works as actual preview images without permission. Embedded snapshot is offline fallback.


## 视觉学习收录协议（2026-12-01）

1. **整套模板学习（template-study）**：记录来源、版权和页尺寸；识别跨页设计系统、主题色与字体、网格、母版/章节/页型、图片裁切与位置、图层与效果、可复用组件、信息层级和连续页关系。原始 PPTX 可读时提取真实形状、图片、主题、渐变停靠点、透明度、阴影、z-order、图表及母版参数；提取每种页型独立索引，不强制整套套用。
2. **精准单页学习（single-page-study）**：对每张用户喜欢的截图独立分配 ID；记录用途、归一化布局/对齐/留白、图片构图裁切、字体字重字号字色、色板、图层从底至顶、阴影/渐变/叠层的可见证据和实现建议、原生可编辑复刻步骤与验收点。区分实测、视觉观察、推断、建议。截图查看器 UI 不当作模板元素。缺少原文件时不能宣称原字体、原图层或精确参数已确认。
3. 公开仓库只收录合法可公开素材、分析文档、PDV 自制结构示意；原模板/截图版权未确认时不公开复制。目录条目与离线内嵌索引同步，网页卡片须注明示意/原件/已验证 PPTX 状态。任何示意图不冒充原始截图或原生 PPTX。用户可按单一 ID 独立调用。示例 L006–L008：layouts/studies/blue-geometry/README.md。
