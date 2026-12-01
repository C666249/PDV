# PDV · Agent usage

## 最高优先级：PDV 默认是设计知识调用，而非模板套用（2026-12-01，用户明确指定）

- “调用 PDV / 用 PDV 做 PPT”默认进入 **design-synthesis（知识迁移与原创设计）**。先理解受众、内容、叙事目标、主题、信息密度及交付要求，再跨资源检索合适的构图、视觉层级、色彩、字体、图片组织、材质、图层、效果与跨页节奏；按当前内容重新设计。
- 默认禁止直接照抄任一完整模板、任一来源页面或仅替换原模板文字。即使只参考一个来源，也应抽象原则、改变构图与风格以适应本次内容；允许多个来源组合，但统一全稿设计系统，避免拼贴。
- 只有用户明确说“套用模板”“按这份模板复刻”等才进入 template-application；届时遵循指定范围及授权。指定单一 PDV ID 默认也是学习该思路，并非照搬。
- 对每个参考区分可迁移结构、与特定主题绑定的装饰、实际 XML 参数和建议。交付前审查原创性、可读性、内容匹配、原生可编辑性与视觉质量。不因收录而强制采用任何参考风格。

Read catalog.json first, select by module and resource ID, then read modules/<module>/README.md and actual asset files. Do not force any one style on other projects. Respect independent licenses; Canva and external works are links, not bundled copies. For editable PPTX, recreate native text and key shapes instead of flattening SVG slides. Preserve shared object identity for Morph. Validate final rendered PPTX before claiming compatibility or fidelity. Update catalog.json and rebuild the embedded catalog/snapshot in index.html when adding resources; keep unique IDs and source/license fields.

## Live visual catalog (v0.4.0)

Catalog entries are read by the browser at runtime, and public GitHub tree discovery lists newly added SVG/PNG/JPG/WebP/GIF under assets/, layouts/, morph/ as pending registration. Add explicit id, module, title, preview, source, source_url, license, usage and actual path to catalog.json to promote these to curated entries. Do not download or reuse pending entries until license is checked. Preserve upstream license files. Do not use external reference-only works as actual preview images without permission. Embedded snapshot is offline fallback.


## 视觉学习收录协议（2026-12-01）

1. **整套模板学习（template-study）**：记录来源、版权和页尺寸；识别跨页设计系统、主题色与字体、网格、母版/章节/页型、图片裁切与位置、图层与效果、可复用组件、信息层级和连续页关系。原始 PPTX 可读时提取真实形状、图片、主题、渐变停靠点、透明度、阴影、z-order、图表及母版参数；提取每种页型独立索引，不强制整套套用。
2. **精准单页学习（single-page-study）**：对每张用户喜欢的截图独立分配 ID；记录用途、归一化布局/对齐/留白、图片构图裁切、字体字重字号字色、色板、图层从底至顶、阴影/渐变/叠层的可见证据和实现建议、原生可编辑复刻步骤与验收点。区分实测、视觉观察、推断、建议。截图查看器 UI 不当作模板元素。缺少原文件时不能宣称原字体、原图层或精确参数已确认。
3. 公开仓库只收录合法可公开素材、分析文档、PDV 自制结构示意；原模板/截图版权未确认时不公开复制。目录条目与离线内嵌索引同步，网页卡片须注明示意/原件/已验证 PPTX 状态。任何示意图不冒充原始截图或原生 PPTX。用户可按单一 ID 独立调用。示例 L006–L008：layouts/studies/blue-geometry/README.md。
