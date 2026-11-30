# PDV · Agent usage

Read catalog.json first, select by module and resource ID, then read modules/<module>/README.md and actual asset files. Do not force any one style on other projects. Respect independent licenses; Canva and external works are links, not bundled copies. For editable PPTX, recreate native text and key shapes instead of flattening SVG slides. Preserve shared object identity for Morph. Validate final rendered PPTX before claiming compatibility or fidelity. Update catalog.json and rebuild the embedded catalog/snapshot in index.html when adding resources; keep unique IDs and source/license fields.

## Live visual catalog (v0.4.0)

Catalog entries are read by the browser at runtime, and public GitHub tree discovery lists newly added SVG/PNG/JPG/WebP/GIF under assets/, layouts/, morph/ as pending registration. Add explicit id, module, title, preview, source, source_url, license, usage and actual path to catalog.json to promote these to curated entries. Do not download or reuse pending entries until license is checked. Preserve upstream license files. Do not use external reference-only works as actual preview images without permission. Embedded snapshot is offline fallback.
