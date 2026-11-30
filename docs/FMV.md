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

## v0.3.3 · True lower-third scroll-driven profile

The effective viewport is recalculated from visualViewport (fallback innerHeight) minus the actual sticky header. The reveal band is exactly H/3, not fixed pixels; p = clamp((viewportBottom - untransformedCardTop)/(H/3), 0, 1). New scroll-entered cards use spatial opacity and vertical translate; sibling lag is normalized so all are fully visible at the upper boundary. Initial visible cards or cards already beyond the band use timed opening rather than abrupt appearance. Stable IDs prevent replay; keyboard focus settles content, reduced motion shows immediately. The previous time-based catch-up profile is superseded for scrolling. Formula checks at 360×640,390×844,430×932,1440×900 and JS syntax passed; browser/device visuals remain unverified.

## v0.3.4 · Mobile drawer scroll isolation + swipe activation

Mobile drawer locks the background document at its saved scroll offset (fixed body, root overflow hidden, main inert), uses its own native vertical overflow and overscroll containment, and restores the page position on close or desktop breakpoint. Scrim prevents touch scroll propagation. Right swipe can start in the left 1/3 of visualViewport width (except first 12 CSS px reserved for system gestures), with horizontal direction lock, adaptive 18%-width commit threshold bounded 42–82px, optional quick flick, no invisible overlay, no activation on vertical scroll, form fields, or horizontal filter strip. Uses existing history-based openSide. Desktop sidebar behavior unchanged. Syntax checked; physical touch verification pending.

## v0.4.0 · Modal isolation and shared hero regression

All resource cards including reference-only cards use actual source/destination geometry for forward and reverse proxy animation when both endpoints are visible. When endpoints are offscreen use normal modal close rather than flying to invisible coordinates. Modal scroll is isolated; mobile uses the existing document scroll lock, desktop root overflow lock; focus and background inert restored. Syntax checked; device regression pending.

## v0.4.1 · Content-first + visible scroll reveal regression

Remove oversized hero heading, introduction, metrics and visible resource-count/sync strip from library; keep one eyebrow, search, tabs and actual cards. Status remains accessible, not a visual block. Hide redundant footer in browsing surface. Lower-third scroll profile applies even to first-screen cards inside the band; stronger opacity contrast and viewport-scaled vertical travel, stagger normalized to full opacity at band end. Re-arm after real upward scrolling fully past a previously seen card (48px hysteresis); not during sync, filter or overlay closure. At document end settle visible spatial reveals to keep final cards usable. Identical auto-sync catalog does not re-render. Formula/JS syntax checked; actual browser visual regression pending.

## v0.4.2 · Experimental search morph + full-width jelly tabs

PDV-only prototype, not registered in FMV. One persistent search SVG button follows a 760ms two-stage reversible progress path: real layout row height 0→54px and icon sinks, then right-anchored field grows to full width while icon moves to left. Reverse path shrinks field, then lifts icon/row. Mobile user-gesture focus may open native keyboard during motion (platform controlled), desktop focuses on completion. Search is a history layer; cancel restores preceding query, submit retains query/filter. Tab single thumb uses measured geometry, 540ms stretch/squash/overshoot/settle and live retarget. Existing revealed IDs and repository sync retained. JS syntax checked; real browser visual/keyboard testing pending.

## v0.4.3 · GlassMatch exact dock motion + search carrier isolation

Source: study-hub/master/glassmatch/index.html (GlassMatch V4.2). Port the original dock indicator transition 510ms cubic-bezier(.20,1.36,.33,1), original gel-bounce asymmetric radius/blur keyframes; adapt dimensions to five equal-width PDV tabs. Search position belongs to carrier, press feedback to SVG only; no competing transform on the search button. Delay keyboard focus until expanded geometry is ready; platform may require a subsequent tap, which remains available. Interrupted RAF guarded by generation. Not yet registered in FMV. Syntax checked, real device visuals pending.

## v0.4.4 · Search tuning, matching pill track

PDV-only trial. Reference: LunaxyMusic app/src/main/java/com/xingyu/music/ui/SpringMotion.java near-critical damping (.94), and FMV disclosure-cascade.md measured layout + stagger principles. Adaptation, not literal native drawer port. Search button has no enclosing frame or pointer focus box; 440ms down/real height release, 100ms settled hold, 700ms right-anchored field growth with normalized damped response, progressive text then close control. Reverse 1080ms along same geometry. Outer tab track capsule (3px inset), shared inner capsule, original GlassMatch 510ms curve and intermediate asymmetric radius/blur adapted to matching pill endpoints. Geometry monotonicity and syntax checked; actual browser/device effect pending; do not register search component in FMV yet.

## v0.4.5 · Timing-only refinement

Search sink stays 440ms; settled hold shortened 100→30ms; horizontal growth stays 700ms; total opening 1240→1170ms. Reverse remains 1080ms. GlassMatch-inspired tab translation, width and gel animation all extended 510→760ms without changing easing, geometry or keyframes. No changes to FMV repository; search remains a PDV experiment. JavaScript syntax checked, actual visual timing pending device review.

## v0.4.6 · Faster search, unchanged motion shape

Opening: 300ms sink, 30ms settled pause, 350ms horizontal growth (680ms total). Keep normalized near-critical spring response (.94 damping, existing omega values), geometry, progressive text/close appearance, reverse path and 1080ms closing time unchanged. GlassMatch-derived 760ms tab motion unchanged. This is timing-only tuning; no FMV registration yet. JS syntax checked; device visual validation pending.

## v0.4.7 · User-selected diagonal overlap profile

From the interactive diagonal lab: sink 250ms, growth 210ms starting at t=40ms (210ms overlap), both finish at t=250ms; reverse 420ms. Same normalized near-critical spring responses and progressive text/close. Field follows icon vertically while its width grows from the right; layout slot still grows with sink progress. Preserve history, focus timing, interruption behavior and 760ms tab. This profile is applied to PDV only; FMV's separate sequential default is unchanged. Timing/monotonicity and syntax checked; actual device collision/keyboard and visual behavior still need verification.
