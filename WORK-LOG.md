# Mdaddy Work Log

This log records recovery and implementation work, design decisions, and verification. Git checkpoints will be created only after the user accepts the result.

## 2026-10-07 — Restore the approved UI and make controls functional

### User reference

- `Assets/mdaddyVECTORS2.pdf` is the design reference. All 9 pages were rendered and reviewed.
- Page 1: maximized app layout and placement.
- Page 3: menu items crossed out in red are removals; keep the compact menu and the remaining shortcuts entry.
- Page 4: clicking the logo mark collapses the sidebar; the adjacent chevron is the menu opener.
- Page 5: remove the General settings section; call the welcome screen the Shortcut Screen; place the startup checkbox in Shortcuts settings and show shortcuts in the lower area of that settings page.
- Page 7: shortcut settings list with filter search; remove the red-marked descriptive wording and add user save/export.
- Pages 2, 6, 8, and 9 cover code-block layout, appearance settings, image settings, and the recents submenu.

### Reproduced defects

- Launched the current release executable with the repository CDP harness.
- Sidebar Outline, Find, text-color palette, Reader Mode, logo collapse, and menu buttons showed no response when activated.
- The toolbar controls were visible, but the Outline pane stayed hidden and the shortcut screen was not restored.
- CDP probe showed no click-driven state changes. This is a functional failure, not a rendering-only issue.
- Logo sizing in the current CSS is 45×45 px for the mark and 140×39 px for the wordmark; user reports the combined logo is too large.

### Root cause and first correction

- Captured startup errors from the running release build. `bindFileViewMenus()` dereferenced the removed `btn-file-menu` element, throwing before later UI bindings and `showWelcome()` ran. This explains why the Outline, Find, text-color, Reader Mode, logo, and shortcut-screen controls all appeared dead despite their individual handlers existing in source.
- Added a guard so the legacy File/View menu binder exits when its intentionally removed menu markup is absent. This lets the rest of startup continue; it still needs a clean rebuild and live verification.
- After rebuilding, a second removed control (`btn-find`) caused `bindFindBar()` to throw. Made that legacy hook optional; the PDF toolbar's magnifier has its own `btn-toolbar-find` handler.
- Rebuilt and confirmed startup now completes with no unhandled errors. Added Find-button toggle behavior and a focused E2E regression test for Outline/table of contents, logo collapse, chevron menu, Find, text-color application, Reader Mode, and the Shortcut Screen/settings.
- User clarified the brand lockup must be left-aligned in both the main app and settings, with the mark collapsing the sidebar and the chevron opening the same menu. Reduced main brand sizing and added the same functional brand controls to the Settings header.
- Replaced the old centered Welcome modal (280 px logo plus promotional highlights) with a dedicated Shortcut Screen: small left-aligned vector brand, Shortcuts heading, four-column key list, Settings and Close controls. The existing startup preference stays in Shortcuts settings and retains its saved key for compatibility.

### Next

- Continue against remaining PDF annotations as requested; this pass addresses brand placement/actions and the Shortcut Screen.

### Verification

- `npm run build` passed (Vite emitted only its existing large-chunk advisory).
- `cargo build --release --bins --features tauri/custom-protocol --manifest-path src-tauri/Cargo.toml` passed.
- `python tests/e2e/ui_controls.py`: 26/26 passed.
- `python tests/e2e/smoke.py`: 7/7 passed.
- Launched the newly copied `release/Mdaddy.exe` in an isolated profile: Shortcut Screen, main toolbar/Outline, logo collapse, and four-entry chevron menu passed 4/4 checks.
- SHA-256 of `release/Mdaddy.exe` matches `src-tauri/target/release/mdaddy.exe` (`21D1F970B9E9216B4A4B1BDFDBDE6844A471533BDDD09EE6EB444B4E2C86D39D`).
- No Git commit/checkpoint created; waiting for the user to accept the state.

## 2026-10-07 — Toolbar and brand sizing pass

### Requested visual changes

- Halve the main and Settings brand lockup, put the formatting toolbar on the same top row, align it to the right with a right inset, and let the row wrap when the window narrows.
- Remove the duplicate native Reader Mode control while retaining the book button at the same icon scale as its neighbors; remove button outlines around Reader, Find, and text color.
- Make the A control a single small box, visually matching the edit-mode icon scale.
- Replace the H/B/I toolbar glyphs with equal-size H, bold B, and italic i; visually reverse heading-menu sample sizes so H1 is smallest and H6 largest.
- Replace the quote glyph and task-list icon with the annotated teal quote and teal check inside a black square.

### Implementation

- Move Vditor's live toolbar into the app header after each mount. Remove any prior moved toolbar before attaching the rebuilt one so Preview/Raw remounts cannot duplicate it.
- Make the header row wrap and keep the formatter right aligned; the existing native fullscreen button remains as an invisible programmatic target for the single visible book control.
- Scale the main and Settings logo mark/wordmark to half their previous dimensions, and normalize the final three toolbar controls to icon-size hit areas without outer borders.
- Apply custom H/B/i, quotation-mark, and checkbox artwork, plus ascending visual font sizes for H1–H6 menu choices.

### Verification

- `npm run build` passed on final source (Vite emitted its existing large-chunk advisory).
- `cargo build --release --bins --features tauri/custom-protocol --manifest-path src-tauri/Cargo.toml` passed on final frontend output.
- Python E2E test modules passed `py_compile`.
- Live UI automation was not run: process 17632 is currently running `release/Mdaddy.exe`; the singleton forwarded the harness launch to that already-running window, so no CDP endpoint became available. I left that process untouched to protect the user's session.
- The compiled target executable is current and has been atomically copied to `release/Mdaddy.exe`; SHA-256 matches `src-tauri/target/release/mdaddy.exe` (`7D636CF87AEB893CF2951D90D792EABF9F830F28D2B76B36EEE11B52E23E3C8D`). The replaced executable was preserved as `release/Mdaddy.previous.exe`.
- Process 43864 was already running the prior image from the release path when the replacement happened, so that open window still needs a normal close/reopen before it can display the new toolbar.
- No Git commit/checkpoint created for this pass; the prior checkpoint remains `a3782fb`.

## 2026-10-07 — Make release executable the UI acceptance test

### Permanent rule

- Added the repository-level rule to `AGENTS.md` and `CLAUDE.md`: update `release/Mdaddy.exe` for UI deliveries, compare it byte-for-byte with the current release build, and test that release artifact rather than treating compilation as acceptance.
- `scripts/build-release.sh` now runs frontend build, Rust release build, copies and byte-compares the executable, then runs release smoke and UI-controls E2E tests.
- `tests/e2e/cdp.py` now defaults to `release/Mdaddy.exe` and checks for an already-running single instance before launching, with an explicit close-and-retry message.

### This release test

- `release/Mdaddy.exe` was updated from `src-tauri/target/release/mdaddy.exe`; the hashes match at `7D636CF87AEB893CF2951D90D792EABF9F830F28D2B76B36EEE11B52E23E3C8D`. `release/Mdaddy.previous.exe` preserves the previous build.
- `python tests/e2e/smoke.py` was attempted and correctly failed fast with “Close the running Mdaddy window…” because process 43864 still holds the single-instance lock. No test was counted as passing against that old in-memory UI.
- I left process 43864 untouched; run the release smoke and UI-controls checks after that window closes normally.

## 2026-10-07 — Toolbar counter and Windows icon refresh

### Fixes

- Hid Vditor's toolbar counter so the status bar retains its word/count display without an unrelated `4532` appearing between toolbar buttons.
- Rebuilt the Windows and app icon set from `Assets/MdaddyIcon-App.svg`, a square-padded vector derived from the supplied `Assets/MdaddyIcon.svg`. The generated ICO now contains sharp 16, 24, 32, 48, 64, and 256 pixel images.
- Made the release-copy script compatible with the installed PowerShell by calculating SHA-256 through .NET instead of `Get-FileHash`.

### Verification

- `npm run build` passed (existing Vite large-chunk advisory only).
- `cargo build --release --bins --features tauri/custom-protocol` passed.
- `release/Mdaddy.exe` was atomically replaced and its SHA-256 matches the build output: `BBC19FE46C7350277969D43651B3CD20741A40A01642CD98707F7B7E9B5B6B75`.
- Release smoke test was attempted and correctly stopped because the existing Mdaddy process holds the single-instance lock. The running window was left untouched; close and reopen it to load the new icon and toolbar fix, then rerun the release E2E tests.

## 2026-10-07 — Publish project README and screenshots

- Replaced the placeholder README with current Mdaddy feature and build information.
- Replaced the outdated generated logo image with a crop of the current app logo and added `docs/screenshots/main.png` from the current UI.
- Committed and pushed to `NinjaKristo/Mdaddy` `main` as `923c6bd` (`Polish Mdaddy toolbar, icons, and project docs`).
- Confirmed GitHub serves the new README and screenshot from `main`.
- The `origin` remote already points to `https://github.com/NinjaKristo/Mdaddy`; GitHub still marks it as a fork of `frandy820/md-editor`. The documented “Leave fork network” setting requires the GitHub Settings UI. No browser is available in this session, so that setting remains to be applied.

## Reader mode escape control

- Added a floating teal dot at the reader button's position while Vditor reader mode is active. It is hidden in edit mode, exits reader mode when clicked, and exposes the same command shortcut in its tooltip.
- Reader mode remains available through the existing configurable `F9` shortcut; added release E2E assertions for the floating exit button and F9 entering/exiting reader mode.
- `npm run build`, Python test syntax compilation, and `bash scripts/build-release.sh` frontend/Rust builds passed. The release executable matches the build output (`BFD0D7187B5599ED6FF2B6547E71BF24511124C94524965CA38B9555D73AE121`).
- Release E2E checks stopped at the required single-instance preflight because Mdaddy PID 39864 is already running. I left it open; close it normally, then rerun the release tests to verify the visible control.
- Updated `scripts/build-release.sh` to resolve `python.exe` in this Windows/Git Bash environment so it reaches the E2E preflight instead of failing to find Python.

## 2026-12-20 — TASKS.md bug pass

- Ctrl+S: the file was written but `saveDoc` never re-rendered the tab, so the red unsaved X stayed and it looked like nothing happened. Tabs/title now refresh after every save, Ctrl+S shows a "Saved" toast, and the dead legacy Ctrl+S listener is gone.
- Headings: Vditor's Headings button removed the heading (instead of opening the menu) whenever the caret was in one. The menu now always opens, any level replaces any other, the selection stays highlighted, and Ctrl+1-6 sets the level (same level again = paragraph). Menu preview now shows H1 largest to H6 smallest.
- Vditor's own edit-mode menu switched modes without updating `currentMode` (mode badge and mode logic went stale); now synced.
- Word wrap: Vditor's `word-break: break-all` (task lists) and break-word rules overridden, so words are never split or hyphenated mid-word.
- Typing at the bottom (Enter) keeps the caret ~3 lines above the window edge; 30vh bottom room added.
- Split view: block-anchored scroll sync (headings fallback) replaces Vditor's drifting height ratio; either pane drives; typing or selecting aligns the caret's block.
- Ctrl+Click opens links (web/mail in the browser, .md files in a tab, other paths with the default program) in every mode.
- Tab context menu: rebuilt as a compact text menu (the old image menu had "Close all" painted over an image already reading "CLOSE ALL"). Adds Save / Save As with shortcut hints; disables actions that do not apply.
- App menu: Save, Save As, About & updates (version, GitHub link; "Check for updates" opens GitHub Releases in the browser, no background network calls).
- Layout: tab bar now sits right of the sidebar (sidebar runs up to the toolbar); format toolbar centred on the window.
- Reader / full screen: Esc exits (capture phase, the editor swallowed Escape); the exit dot also appears in OS full screen; reader detection fixed (Vditor puts the class on #editor itself, so the dot never appeared).
- Code blocks: the editor root `<pre class="vditor-reset">` was treated as a code block on hover (controls jumped to the editor corner, Collapse hit the editor). Fixed; collapsed blocks show "lang - N lines (collapsed)" and can be expanded again; Collapse only offered for 4+ line blocks.
- Verification: `npm run build` clean; `bash scripts/build-release.sh` rebuilt and byte-matched `release/Mdaddy.exe`; its E2E gate stopped at the open-instance preflight (Mdaddy PID 9636 left running), so smoke (7/7) and ui_controls (39/39, new checks for Esc, heading menu order, tab placement, brand menu) were run against the release exe as an isolated `--mdaddy-new-instance` with its own TEMP/WebView profile. AHK layer not run.

## 2026-12-20 — Tabs could show another file under the selected tab (data-safety fix)

- Root cause: the app only tracked the *selected* tab (`activeId`), not which document the editor actually held. A lazy (session-restored) tab was marked active before its disk read finished, a large document waited two frames, and a late lazy read called `switchDoc` unconditionally and pulled the view back. In those windows the editor showed file X under tab Y, and save/autosave/switch read the editor into Y — the path to writing one file's text into another.
- Fix: `shownDocId` records what the editor really holds; every editor -> doc read goes through `readEditorFor(doc)` (switch, options.input, native input, delete fallback, flushValueSync, saveDoc/saveDocAs, autosave, mode/language rebuild); undo/redo/replace-all/outline edits refuse while it mismatches. While a tab loads, an opaque "Loading <name>…" cover hides the editor (keyboard focus released). A late lazy read only shows itself if it is still the selected tab. Fixed `restoreSession` shadowing the global `activeId`. A cleared document now stays blank across switches (empty value accepted only when the editing surface is really empty).
- Tab styling: the "Open tab" colour setting was painting Ctrl/Shift-click multi-select marks as solid tabs, while the real open tab only had an underline. Now the open tab is the solid one; multi-select marks are a light outlined tint.
- Status bar no longer shows "UTF-8"; the encoding badge appears only for non-UTF-8 files.
- Verified on release/Mdaddy.exe (byte-matched): new tab repro 16/16 (old exe reproduced the bug: tab B selected, file A shown), smoke 7/7, ui_controls 39/39. AHK layer not run.

## 2026-12-20 — Undo/clean state, undo levels, code-block folding

- Red tab X: dirty is now compared, not assumed (`differsFromDisk`: text vs `base` and the editor-normalised `baseNorm`). Root causes: autosave wrote the disk but never moved `base`, so undoing back to the disk text stayed red; every keystroke set dirty=true, so typing then deleting back to the saved text stayed red. All save paths go through `markSaved`.
- Undo levels: new setting Settings > Appearance > Editing "Undo steps kept per document", default 5 (1-200), replacing the hard-coded 100 (`trimUndo`). CLAUDE.md's "100 steps/document" note is now outdated.
- Code blocks: collapsed blocks show the Mdaddy-menu chevron; click a collapsed block to expand; double-click an expanded block to collapse (not when the caret was already inside it, so word select still works while editing). The hover button uses the same chevron, rotated when expanded.
- Verified on release/Mdaddy.exe (byte-matched): undo 5/5, code 5/5, tab safety 16/16, smoke 7/7, ui_controls 39/39 (isolated copies; the release script's own gate was blocked by the user's open window). AHK not run.

## 2026-12-20 — Ctrl+Shift+click opens links in the background

- `openLinkTarget(href, background)`: external targets run alongside `keepMdaddyInFront()` (topmost for ~1.5s while refocusing at 150/450/900ms, then topmost off = stays above normal windows). .md links open as a tab and the previous document is switched back. Capabilities gained `core:window:allow-set-focus` and `core:window:allow-set-always-on-top`.
- Verified on release/Mdaddy.exe: background .md tab, Mdaddy remains the foreground window after a local .html link opened in the default browser, WS_EX_TOPMOST cleared afterwards; smoke 7/7, ui_controls 39/39 (isolated copies).

## 2026-12-20 — F full screen, Zhihu/WeChat removal

- Plain F toggles OS full screen when focus is not in a visible editable surface / input, and no dialog or menu is open (window capture keydown, so only while Mdaddy is focused). F11 unchanged.
- `preview.actions = ["desktop","tablet","mobile"]` removes Vditor's WeChat and Zhihu copy buttons (the "知" glyph); strip-cjk maps "Mobile/Wechat" to "Mobile" and the leftover platform phrases to neutral text. The settings filter that deletes legacy WeChat/Zhihu send targets is kept on purpose. Vditor's internal "zhihu" case labels remain as dead code in the bundle (never shown).
- Verified: fkey 6/6 (incl. no CJK text in the live DOM), release gate smoke 7/7 + ui_controls 39/39.

## 2026-12-21 — Code block fold fix + fold-all buttons

- Root cause: Vditor shows a code block's source copy while the caret is inside it and only hides it again on its own caret handling. Folding/unfolding moved or dropped the caret programmatically, so after unfold the block showed source + rendered copy (WYSIWYG and IR; split view was unaffected). In IR the fold host was the inner pre, not the whole node.
- Fix: fold host = WYSIWYG block / IR node / split-view pre (`codeHostFor`); `restCodeHost` hides the source copy (WYSIWYG) or drops `vditor-ir__node--expand` (IR) on every fold/unfold; the caret inside a folded block is dropped. Hover controls now position on the host rect (a folded block's pres have a zero rect, which threw the arrow off the block).
- New toolbar buttons at the far right (`#btn-code-collapse-all` "v all", `#btn-code-expand-all` "^ all"): disabled + grey when nothing to do, accent teal when they would act; refreshed on every fold and on editor mutations.
- Verified: scratch code2.py 28/28 across WYSIWYG / IR / split view (one visible copy after unfold, buttons grey/lit states, doc not dirty, markdown and file unchanged); release smoke 7/7 + ui_controls 39/39 via an isolated copy (the user's Mdaddy window was open and left alone).

## 2026-12-21 — Recents show parent folder

- `recentLabel(p)` = `Parent/name.md` (forward slash, no quotes); used by the Mdaddy menu Recents preview and full list, Quick open and the command palette file rows. Full path stays in the tooltip / second line.
- Verified: scratch recent.py (file in NarganEYES/ shows "NarganEYES/start.md" in both recents lists); release smoke 7/7 + ui_controls 39/39 via an isolated copy (user's window open, left alone).

## 2026-12-21 — Code fold toggle reworked

- The two fold buttons became one toggle `#btn-code-fold-all`, moved out of the formatter onto the far right edge of the top bar (re-appended after the formatter on every Vditor mount). No fold: up chevron + "all", normal text colour, click = collapse all. Any fold: teal (accent) down chevron + "all", click = expand all. Hover does not turn the up state teal (teal only means "something is folded"). Cropped SVG viewBox + higher-specificity rule (the generic `#toolbar button` padding/gap was widening it) for tight spacing.
- Verified: code2.py 28/28 (shape, colour, far-right position within 24px of the window edge, all three modes), screenshots of both states, release smoke 7/7 + ui_controls 39/39 via an isolated copy (user's window open, left alone).

## 2026-12-21 — Fold toggle colours swapped, smaller, at the window edge

- Nothing folded = teal up chevron "all"; any fold = grey down chevron "all". 9.5px text, -0.09em letter spacing, 3px from the window edge (negative right margin cancels the top bar padding). Exactly one fold control exists in the DOM.
- Verified: code2.py 28/28 (incl. count == 1, colour per state, gap to window edge <= 6px), screenshots, release smoke 7/7 + ui_controls 39/39 (isolated copy).

## 2026-12-21 — Tab hover path, open-in-current-window, solo windows, tab tear-off/merge

- Tab hover (`tabPathTip`): path with forward slashes, leading `C:/Users/` dropped.
- Single-instance callback (lib.rs): if the main window is on the current virtual desktop (`IVirtualDesktopManager::IsWindowOnCurrentVirtualDesktop`), the file is opened straight away (`open-file` event) and the window focused; otherwise the existing two-choice prompt is queued. Unknown = treated as current desktop (never asks needlessly).
- Solo windows: `--mdaddy-solo` or Shift held at launch (`GetAsyncKeyState(VK_SHIFT)`) = new instance that skips session restore and never writes the session (`soloInstance`); `--mdaddy-pos=x,y` places it. New commands `instance_flags`, `open_in_new_window`; capability `core:window:allow-set-position`; windows crate features Foundation/Com/Shell/KeyboardAndMouse.
- Tab drag (HTML5, custom MIME `application/x-mdaddy-tab` with path + per-window token): dirty tabs are saved at dragstart; dragend with dropEffect "move" (another Mdaddy accepted it) closes the tab here; dropped outside this window with no taker = `open_in_new_window` at the drop point, then close here. Receiver: drop handler opens the path and takes focus; own-window drags report dropEffect none. Untitled tabs refuse to drag.
- Verified: scratch drag.py 17/17 (solo shows only its file and leaves the session untouched; hover path; receive; tear-off spawns exactly one new window holding just that file; move closes without a new window; drop back keeps; untitled refuses; main session follows; files on disk unchanged), tabs.py, code2.py, recent.py all green, cargo test 58/58, release smoke 7/7 + ui_controls 39/39 (isolated copy; user's window open, left alone).
- Not testable here: the forward-to-open-window path and the other-desktop prompt (a test launch would forward into the user's real window), Shift detection from a real Explorer launch, and a real OS mouse drag between two windows (synthetic drags can't carry dropEffect "move"; the test overrides it).

## 2026-12-21 — SECURITY link guard; shortcuts; heading menu; toolbar tiles; fold toggle redraw

- SECURITY (reported: Ctrl+click on `curl -LsSf https://astral.sh/uv/install.sh | sh` in inline code made the browser offer to save install.sh; nothing executed). Root causes, all in the Ctrl+click handler added earlier: (1) `urlAtPoint` scanned text inside code; (2) any URL scheme went to `openUrl` (Windows protocol handlers such as ms-msdt:/search-ms: are a known code-execution route); (3) a document link to a local non-Markdown file went to `openPath`, i.e. `[x](setup.bat)` would run it. Not malicious code; a bad design in this session's own feature.
  Fix: `LINK_FREE_ZONES` (code, pre, kbd, samp, code-block/inline-code/html nodes) are never links; only http/https/mailto open; `webLinkRisk` / `localFileRisk` classify (runnable extensions, download params, http, raw IP, punycode, user@host); HIGH/MEDIUM show an in-app risk prompt with the level, reasons and Cancel focused (Enter = Cancel); local programs/scripts can only be revealed in their folder; unknown local types ask. All OS hand-offs go through `linkOpen()` with a test dry-run switch (`__mdOpenerDry` / `__mdOpened`), plus `__mdLinkRisk` read-only hook.
  Test incident: the first sec.py run tried to intercept `__TAURI_INTERNALS__.invoke`, which is read-only, so the test really opened https://example.com/page and https://example.com/get/install.sh in the user's browser, revealed a temp setup.bat in Explorer (never ran) and opened an 8-byte temp pic.png. Fixed by the in-app dry-run switch; sec.py refuses to run if the switch is missing from the build.
- Shortcuts: Ctrl+Alt+7/8/9 registered (view.modeWysiwyg/Ir/Sv); `relabelToolbarMenus` rewrites the heading and mode menu labels from the live registry (also on rebinding). Command dispatcher hooks `__mdCmdLog` / `__mdCmdDry`, `__mdCmdList`. keys.py: all 66 bound shortcuts fire their own command, no duplicate keys, and the real effect of modes, themes, Ctrl+1..6, zoom, sidebar, tabs, find, reader mode.
- Heading menu 14pt..9pt; `markCurrentHeadingInMenu` highlights the block's level (WYSIWYG and IR). Shift+click H / mode button (capture handler). Toolbar tiles (shared background + border; old `border:0` overrides removed; ui_controls check updated to the tile design). Fold toggle: stacked up/dash/down SVG, `can-collapse` / `is-folded` colour the parts. Shortcut screen: one Close (footer). Settings `cta-invert` button.
- Verified: sec.py 14/14, ui2.py 7/7, keys.py 26/26, code2 28/28, drag 17/17, tabs, fkey, recent, undo4 all green; release smoke 7/7 + ui_controls 39/39 (isolated copies; user's window open, left alone). The cdp harness's 10s wait after taskkill sometimes times out on close (process tree slow to die; no leftovers) — harness timing, not the app.

## 2026-12-21 (later) - menus, fold pair, shortcut speed, view-mode undo
- Reverted the toolbar tiles (styles + ui_controls "unoutlined" check restored). Drop-down menus: solid per-theme --panel-background-color, border, shadow.
- Fold control: `#btn-code-fold-all` is now a wrapper with `#btn-code-collapse-all` / `.fold-dash` / `#btn-code-expand-all`; buttons disable (grey) when they cannot act, dash teal when anything is folded.
- Speed: CPU profile of Ctrl+Alt+8 on a 25KB doc showed ~600ms in Vditor Undo.addToUndoStack -> diff_bisect. The existing resetIcon patch targeted `vditor.undo`, which does not exist on the public instance (the Undo lives at `vditor.vditor.undo`), so it never applied; both patches now target the real object (addToUndoStack on the prototype). Main-thread busy per switch 1.3s -> 0.2s.
- View-mode undo: modeUndo/modeRedo, cleared by any editor input or a text undo; handled first in the top-level Ctrl+Z listener. flashModeButton() pulses the edit-mode button (also when already in that mode).
- Tests: mode.py 21/21 (new), code2 (two-button version), undo4, keys, ui2, tabs, sec all green; smoke 7/7, ui_controls 39/39 (isolated, user's Mdaddy open).
- Tab keyboard navigation: #tabs tabindex=-1, focused on tab click; bar.onkeydown + neighbourTabId() (geometry-based rows) + focusEditorPane(). Focus ring on the active tab while the bar has focus. tabkeys.py 14/14 (16 tabs in 2 rows), tabs/drag green.
- Logo: #btn-brand-logo img 25x28 (was 16x18), #brand-wordmark 60x17 + margin-left 9px; ui_controls logo check updated to these sizes (39/39), smoke 7/7.
- Commands file.tabLeft/Right/Up/Down (Ctrl+arrows, disabled inside input/textarea) via arrowTab(); view.next/prevSection (Ctrl+Alt+Down/Right, Up/Left) via jumpSection() = scrollToHeading, quick repeats count from the last jump. tabkeys2.py 26/26, keys.py 74 keys no duplicates, smoke 7/7, ui_controls 39/39, mode.py green.
- 2026-12-22: main logo icon 10px shorter (28px -> 18px tall), wordmark unchanged.
- 2026-12-22: Ctrl+C closes the current tab when nothing is selected (copies otherwise); Ctrl+U reopens the last closed tabs (3 kept); code block moved to Ctrl+Shift+U. Recents: right-click a row -> Remove from list; Clear history button at the bottom of the Recents panel. Test: scratchpad closetabs.py 16/16.
- 2026-12-22: Find bar: unlabelled Find & Replace button next to the regex toggle opens a matching pop-out (replace field, Match case, Whole word, Replace, Replace all); one pattern builder now drives find, replace and replace all (replace all is now case-insensitive like the find count unless Match case is on). Test: scratchpad findrep.py 18/18.
- 2026-12-22: Shortcut screen (F1): "Shortcuts" and the group titles are always teal (#1fa491; #3cc7b0 on dark).
