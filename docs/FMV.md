# FMV Web adaptation

Reference: https://github.com/C666249/FMV/tree/712d124a8ef895c6fbfc1c9e536b53d548f3ed9c

- FMV-WEB-PRESS-001 / FMV-WEB-FOCUS-001: exact source packages/web/clean-press.css included in index.html.
- FMV-NAV-LEDGER-TAB-001: one shared thumb, 420 ms, directional stretch, live retarget and exact end state.
- FMV-HERO-CONTINUITY-001: thumbnail proxy to measured modal preview, same resource ID, cleanup on interruption, monotonic ease-out.
- FMV-DISCLOSURE-CASCADE-001: measured folder height, staggered children; reverse on collapse.
- FMV-WEB-REVEAL-ONCE-001 inspired entry: staggered initial visible cards. Search is inline, not the complete search-sheet component.

Reduced Motion supported. New Web adaptation; real-device frame-rate/visual QA not completed. FMV repository not modified.

## v0.3.1 regression fix

- Browser history: per-level page, filter, file, mobile drawer, detail; popstate restores prior route and scroll, explicit Back mirrors browser Back. Root permits browser exit.
- Responsive sidebar: one state, hamburger / internal close / scrim / Escape / Back; desktop grid collapse, mobile drawer with inverse transition. No pointer interception when closed.
- FMV-WEB-REVEAL-ONCE-001: IntersectionObserver checks actual viewport minus sticky header; threshold 10%, batch stagger capped 126ms; stable resource ID seen set, keyed card reconciliation. No replay for favorites, search, filtering or resize; offscreen nodes wait. Reduced motion and no-observer fallback remain usable.
- JS syntax checked; real browser interaction/device matrix still pending.

## v0.3.2 · Portfolio-style lower-third reveal

Reference behavior: Lily portfolio V3 motion.js, inspected actual source. PDV uses independent card targets, visualViewport geometry, actual overlap threshold min(16% card, 10% viewport, 64px), bottom-third spatial catch-up (not a clipping mask), opacity 0→1 and vertical translate 36px mobile / 54px desktop, 1120/1200ms; stagger 110/145ms, cap 290ms, cubic-bezier(.21,.74,.25,1). Stable IDs retain one-shot behavior (unlike portfolio V3 rearm-on-exit). Fast scroll settles cards at inner edge of lower third; slow scroll/rest uses time-based easing. Pending offscreen animation cancels; reduced motion immediate. Actual device visual validation pending.
