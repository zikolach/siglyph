# Changelog

All notable changes to siglyph will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses semantic versioning while it remains pre-1.0.

## [Unreleased]

## [0.14.1] - 2026-12-06

### Changed

- Update Mill to 1.4.1, Kotlin tooling to 2.5.0, Scalafix to
  0.14.10, and jsoniter-scala in the Maven example to 2.45.0. Update the Java example
  Maven plugins and CI actions to their latest stable versions. Scala 3.10.1 and
  JDK 21 are unchanged. Keep Scala Native at 0.5.12 because 0.5.13 pipes test stdout,
  preventing the POSIX conformance suite from querying its PTY.
- GitHub Releases include a Maven repository ZIP and SHA-256 checksum for token-free
  dependency resolution. Maven Central publishing on tags is opt-in.

## [0.14.0] - 2026-11-22

MINOR feature release prepared locally; publication authorized, pending artifact verification.
See the [release record](docs/release-v0.14.0.md). Installation examples remain at verified 0.13.0.

### Added

- Experimental nonmutating, committed-only `Editor.submittedText` and opaque reusable
  `EditorDraftSnapshot` via `snapshotDraft()`/`restoreDraft(...)` on JVM and Native, preserving
  committed compact-paste payloads and cursor without a full editor checkpoint. Half-open paste,
  undo/history stacks and asynchronous state are not captured.

### Fixed

- Compact-paste expansion preserves dollar signs, backslashes and marker-looking payload text in one
  nonrecursive pass. New IDs avoid existing literal references; out-of-range literal IDs do not crash.

### Compatibility notes

- Literal text spelling an already-active compact-paste marker can still alias its payload under the
  legacy marker representation; arbitrary marker provenance is not tracked. Copying displayed text
  alone is not a lossless draft snapshot.
- Scala 3.10.1, JDK 21 and Scala Native 0.5.12 remain unchanged; no new runtime dependency.

## [0.13.0] - 2026-11-22

Published and verified. See the [release record](docs/release-v0.13.0.md).

### Toolchain

- Builds use Scala 3.10.1; Scala consumers need a compatible compiler for their TASTy.
  JDK 21 and Scala Native 0.5.12 remain unchanged. Earlier 0.12.0 artifacts retain their Scala 3.9.0 baseline.

### Fixed

- Active text-selection drags survive streaming updates when the preceding text and cell mapping
  remain unchanged, including multiple updates before repaint and reversing the drag direction.
- Plain primary clicks now clear app-owned fullscreen text selection, including clicks on trailing
  space and blank viewport rows, while retaining drag, multi-click and control routing behavior.

### Changed

- Updated Scala to 3.10.1 (#119), jsoniter-scala core/macros to 2.43.0 (#117–#118),
  and GitHub Actions major versions (#120). No new library runtime dependency was added.
- Streaming Markdown scrolling uses cached visible-row ranges instead of validating the whole document
  per frame. Appends retain reusable rendering caches; selection highlighting is viewport-bounded,
  with corrected multirow selection-prefix guards.
- Editor Up/Down now follow visual rows and preserve preferred display columns across short rows.
  Deliberate history entry from a nonempty draft's first-row start restores exact draft text,
  cursor and paste metadata on return. See [editor interactions](docs/editor-interactions.md)
  for reset rules and the runnable core-only composer; no public snapshot API was added.

### Added

- Experimental `StreamingMarkdown` for bounded JVM/Native responses, conservative parsed-prefix reuse,
  provisional inline display, explicit completion/reset and deterministic work counters. Includes a
  local streaming-response viewer with follow-end and guarded selection retention. Ambiguous suffixes
  still reparse; see [streaming Markdown](docs/streaming-markdown.md) for costs and limitations.
- Experimental shared Scala `App` composition and single-start `TUI.runWithSetup` on JVM/Native.
- JVM `JvmUi` builders for applications, typed tables and semantic themes; copied Java collections,
  JDK callbacks, borrowed scheduler ownership and managed virtual testing adapters.
- Optional Kotlin receiver-lambda source DSL, equivalent Scala/Java/Kotlin table/filter/async examples,
  Maven/Gradle projects and candidate-artifact consumer checks. These additions are not in 0.12.0.

## [0.12.0] - 2026-11-16

### Added

- **Data-oriented terminal UIs:** experimental `TableData`, `TableColumn` and `DataTable` with stable
  row identity, visible-range formatting, keyboard selection and a 100,000-row example. #100
- **Lifecycle-safe application updates:** bounded `ApplicationScope` admission, serialized delivery,
  cooperative cancellation and rejection of stale results across session restart. #105
- **Owned scheduling:** cancellable scheduler contracts, deterministic virtual time, a borrowed-executor
  adapter, and scope-owned one-shot/fixed-delay recurring work. Includes publication-race handling,
  explicit overload outcomes and retryable cleanup without skipping terminal restoration. #106–#108
- **Application testing:** framework-independent `TUITestDriver`, immutable screen assertions,
  grapheme input/fragmented paste, bounded diagnostics and pending-task leak checks. Source consumers
  and reference-app tests run on JVM and Scala Native. #102–#103, #106
- **Semantic styling:** opt-in immutable palettes and local overrides for input/list/table/overlay
  surfaces, plus a keyboard form with textual validation, color-independent focus cues and modal
  focus restoration. Plain library defaults and prior constructor descriptors are retained. #111
- **Reference applications:** bounded step-driven and live generated log explorers; `--follow-file PATH`
  adds bounded UTF-8 polling, partial-line handling, observed replacement/truncation notices, visible
  I/O recovery and one-batch delivery backpressure. Includes pause/cancel and owned worker cleanup. #101, #109–#110
- **Compatibility tooling:** public API inventory/policy, selected JVM ABI checks, baseline-compiled
  Scala/Java/Kotlin consumers against candidate artifacts, Native consumer rebuilds and negative
  compatibility fixtures. These are scoped checks, not a blanket ABI or 1.0 stability promise. #112

### Changed

- Reorganized onboarding around a runnable published quickstart, minimal dependencies, an audience-based
  documentation index and extracted technical guides; removed obsolete provider promotion. #92
- Added Native hello and source-checkout consumer examples, local documentation checks and lightweight
  compatibility-policy/negative-fixture checks in the existing Linux CI job. #92, #112

### Compatibility notes

- Scala 3.9.0 (or a compatible newer compiler), JDK 21, Scala Native 0.5.12, Mill 1.3.1 and Unicode
  17.0.0 remain the baseline. No new runtime dependency or supported terminal platform was added.
- New table/theme/scheduling/testing APIs remain experimental. Read the ownership, backpressure and
  cleanup contracts before adopting them; a scope does not own a borrowed executor.
- File following is a bounded polling viewer, not audit-grade exactly-once ingestion. Themes do not
  claim screen-reader compliance, and virtual/PTY checks do not prove emulator pixel appearance.

## [0.11.0] - 2026-11-15

### Added

- Added typed vertical Kitty image cropping with declared source dimensions, nested scroll clipping
  and retained-upload reuse. Unknown geometry, horizontal and iTerm2 partial clips remain omitted.
  Existing control-details extractor arity and full-image wire output are preserved. See
  [vertical cropping](docs/kitty-vertical-cropping.md). #88
- Added PageUp/PageDown handling to SelectList and SettingsList, consuming page keys without
  accidentally scrolling the focused transcript. #85
- Added opt-in `TUI.wheelScrollPolicy` and grapheme-safe path-selection policies. Default one-row
  and Alt-five-row scrolling remains unchanged; nested remainders are not accelerated twice. See
  [input policies](docs/scroll-input-policies.md). #85
- Added optional negotiated OSC 7501 program status, including working, blocked and completion
  states, alongside existing OSC 9;4 progress. The base Terminal contract is unchanged. See
  [terminal program status](docs/terminal-program-status.md). #86
- Added conservative Herdr/Rex/Orca capability hints and Alacritty detection without TERM_PROGRAM,
  preserving multiplexer restrictions and session-disabled overrides. #86

### Changed

- Reused bounded baseline Markdown block output and code highlighting across streaming updates and
  resize, with generation-safe invalidation and application callbacks outside cache locks. Parsing
  remains whole-document; this is not a general rendering-speed guarantee. See
  [streaming caches](docs/markdown-streaming-cache.md). #84

### Fixed

- Preserved recognized terminal replies across idle and zero-read gaps without turning delayed
  payloads or BEL into keyboard input; bounded raw chunks, cancellation, resynchronization and
  explicit EOF behavior remain defined. See [reply framing](docs/terminal-reply-framing.md). #82
- Painted fullscreen graphics after covered text/erase operations and preserved retained Kitty
  uploads across full redraws and resize. See [graphics lifecycle](docs/pi-graphics-lifecycle.md). #83
- Attempted backend shutdown independently when program-status cleanup fails, so input and terminal
  modes can still be restored. Original errors remain primary and explicit retries do not repeat
  successfully completed backend shutdown. #86

## [0.10.0] - 2026-11-04

### Added

- Added read-only `RenderServices` for session geometry and terminal capability observations;
  `TUIContext` retains its existing defaults and runtime controls. #77

### Changed

- **Breaking toolchain baseline:** New artifacts use Scala **3.9.0 LTS** and require Scala 3.9.0
  or a compatible newer compiler to read their TASTy. Scala 3.7.x consumers must upgrade.
  JDK **21** remains the supported build and JVM runtime baseline. #73
- Pinned Mill **1.3.1** and its Temurin JDK 21, and updated development/test tooling and example
  dependencies. Scala Native remains **0.5.12** and Unicode data remains **17.0.0**. #73
- Isolated runtime query bookkeeping and shared interactive-backend protocol cleanup policy while
  preserving serialized execution, callback ordering and retryable restoration. #75, #76
- Separated renderer append/resize capabilities and made input deadline tests deterministic without
  changing the production 35 ms Escape or 75 ms incomplete-sequence deadlines. #74, #77
- Split overlong specification requirements without dropping binding clauses; strict validation is
  now clean. Promoted and archived the five completed architecture changes.

### Fixed

- Rejected stale viewport publications after child replacement or content invalidation, so old
  geometry, document metadata and selection data cannot overwrite current scroll-view state. #78
- Avoided self-interrupting terminal workers that own synchronous cleanup, preventing spurious
  `InterruptedException` during JVM terminal restoration, including fullscreen Ctrl+C shutdown.
  Other workers still receive stop interrupts; worker-stop signaling does not clear existing caller
  interrupt flags or suppress genuine restoration failures.

## [0.9.2] - 2026-10-21

### Fixed

- Fixed missing automatic Kitty keyboard negotiation on JVM and Scala Native interactive TUIs so
  supported terminals can preserve modifiers such as Shift+Enter. Negotiation replies stay out of
  component input, and timely replies remain valid when runtime work delays handling.
- Retained incomplete terminal restoration for explicit `TUI.stop()` retry. Alternate-screen
  keyboard cleanup completes before screen exit, and retries preserve completed teardown and
  callbacks without changing the shell's keyboard stack.
- Reserved the initial stop caller's cleanup ownership before waking concurrent callers, so a
  waiting `run()` or another stop cannot make synchronous stop return before restoration or hide
  its cleanup failure.

## [0.9.1] - 2026-10-13

### Changed

- Avoided redundant recomposition when painting an untouched, full-width viewport row and reused
  editor visual rows for cursor-only movement; edits and width changes still recompute layout.
  These are workload-specific performance improvements, not a general speedup claim. #63, #64
- Bounded large synchronized frames into non-interleaved terminal writes while preserving their
  concatenated bytes. `Terminal.write` may receive fragments that end inside ANSI, OSC, or image
  controls; backend implementations must preserve order and encode each fragment without added
  bytes. #66

### Fixed

- Made standalone Escape flushing depend on 35 ms of input idleness, with a 75 ms idle cutoff for
  other incomplete non-paste framing; a cutoff is not a real-time callback guarantee. #65
- On a failed middle frame write, attempt best-effort control and terminal-mode restoration before
  propagating the original failure; a broken output sink cannot be guaranteed repairable. #66

## [0.9.0] - 2026-09-06

### Added

- Added opt-in `TUI.fullscreen` sessions with height-aware layout, vertical and horizontal stacks,
  nested scrolling, follow-end behavior, viewport navigation, transcript search, mouse gestures,
  text selection, and explicit host clipboard results on JVM and Scala Native. #58
- Added session-scoped terminal capability overrides, typed image clipping, bounded Kitty image
  retention, runtime counters, deterministic benchmark workloads, and JVM and Scala Native
  fullscreen demos. #58
- Added opt-in, bounded text-only normal-screen resize recovery for application-owned semantic
  history, preserving append chronology, retained-frame cursor/mouse state, redacted diagnostics,
  and shared JVM/Scala Native behavior. #57, fixes #56

### Changed

- Serialized component mutations and callbacks through bounded per-session coordination, propagated
  unexpected terminal worker failures through one cleanup path, and preserved fail-fast parsing,
  I/O, network, worker, and callback behavior. #58
- Made transcript search and selection Unicode-aware and viewport-bounded, with deterministic
  Unicode 17 canonical normalization and lowercase matching across JVM and Scala Native. #58

### Fixed

- Fixed input precedence, nested mouse routing, origin-aware rendering, retained context restart,
  zero-width search geometry, image cleanup, and idempotent terminal stop and restart behavior. #58

## [0.8.0] - 2026-08-02

### Added

- Added bounded callback-completed `TUI.appendToScrollback` output for detached typed components in
  preserve-scrollback normal-screen sessions, including retained-frame relocation, Kitty ID
  isolation, iTerm2 safety rejection, resize retry, mouse-origin restoration, diagnostics, and
  shared JVM/Scala Native behavior. #54

### Fixed

- Stabilized first-use terminal input parsing on concurrent Scala Native callback threads and added
  Clang toolchain overrides for testing with supported compiler versions. #54

## [0.7.1] - 2026-07-22

### Fixed

- Restored source-compatible `Markdown(...)` constructor application for callers
  outside `scalatui.markdown` after the render cache introduced in `0.7.0`
  accidentally shadowed the public class with a private companion. #52

## [0.7.0] - 2026-07-21

### Added

- Added opt-in typed SGR mouse input with coordinate-aware component and overlay
  routing, retained layout bounds, and wheel scrolling for editors, autocomplete
  suggestions, select lists, and settings lists. #19
- Added session-scoped, redaction-safe terminal diagnostics and an opt-in
  preserve-scrollback resize policy while retaining the existing full-clear
  default. #49
- Added bounded recursive attachment completion, expanded typed function and
  modified-key decoding, focused PTY conformance coverage, macOS CI, and a
  version-pinned `pi-tui` compatibility matrix. #49

### Changed

- Changed runtime image sizing to use TUI-session-owned cell dimensions, made
  Markdown render caching sensitive to every behavior-affecting input, and
  documented explicit containment policies for filesystem completion. #49

### Fixed

- Fixed coordinate-aware mouse routing through padded nested boxes, prevented
  resize-invalidated render candidates from publishing uncommitted geometry,
  and preserved extended SGR mouse-button identities. #46
- Fixed multiline text rendering for LF, CRLF, and CR boundaries, made loader
  cancellation thread-safe and idempotent, and prevented concurrent TUI image
  sessions from sharing mutable terminal geometry. #49

## [0.6.0] - 2026-07-18

### Added

- Added closed, typed `ComponentRender` output with semantic terminal controls
  and frame-relative cursor placements preserved through containers, overlays,
  differential rendering, and JVM and Scala Native backends. #39 #40
- Added generated Unicode 17.0.0 grapheme-break tables and all 766 official
  UAX #29 conformance fixtures for shared JVM and Scala Native behavior. #40

### Changed

- **Breaking:** Changed `Component.render(width)` and frame builders to return
  `ComponentRender`, and replaced the removed `CursorMarker` API with validated
  `CursorPlacement` metadata. #39 #40
- **Breaking:** Replaced raw image base64 strings with validated
  `Base64ImagePayload` values, renamed `ImageSource.base64Data` to `payload`,
  and required typed image construction or validation before protocol output.
  #38
- Restricted executable component-string metadata to bounded, validated SGR and
  OSC 8 sequences; image protocol authority now flows only through typed terminal
  controls with deterministic Kitty cleanup. #39 #40
- **Behavior change:** Replaced heuristic grapheme grouping with Unicode 17.0.0
  UAX #29 extended grapheme segmentation across text editing, cursor movement,
  ANSI width calculations, wrapping, truncation, and slicing. #40

### Fixed

- Hardened image dimension parsing, JPEG bounds, oversized render geometry, and
  width-safe fallbacks for malformed or extreme inputs. #38 #42
- Improved precise `InputResult` handling for `Input` and `SelectList`, Markdown
  failure recovery, themed extras width safety, and deterministic terminal
  lifecycle and concurrency behavior. #42

## [0.5.0] - 2026-07-12

### Added

- Added Scala Native `siglyph-markdown` and `siglyph-image` artifacts with shared
  JVM and Native public APIs, tests, publishing documentation, and GitHub Release
  jars. #32

### Changed

- Replaced blocking terminal color queries with dependency-free cancellable
  callbacks, changed paste and raw input to bounded streaming events, and made TUI
  root child removal an asynchronous `Unit` operation. #33

### Fixed

- Prevented lifecycle-lock and application-lock deadlocks by serializing callbacks,
  rendering, terminal output, and cleanup through explicit runtime ownership. #33
- Bounded terminal input parsing and queueing while preserving exact malformed
  input, whole-paste editor semantics, resize liveness, and JVM and Scala Native
  terminal restoration. #33

## [0.4.0] - 2026-07-06

### Added

- Added opt-in alternate-screen TUI runtime mode while keeping normal-screen mode as the default. #29
- Added a Scala CLI Sonatype Central explorer demo that showcases full-height alternate-screen mode, built-in loader states, version dates, and coordinate copy. #29

## [0.3.0] - 2026-07-05

### Added

- Added optional `siglyph-extras` JVM and Scala Native artifacts with expandable text, expandable section, and expansion controller helpers. #27
- Added release preparation and publishing automation guidance for maintainers. #25

### Fixed

- Fixed terminal resize redraws to match upstream pi-tui full-clear behavior, including screen clear, cursor home, and scrollback clear, while still avoiding alternate-screen mode. #26

## [0.2.7] - 2026-07-04

### Fixed

- Fixed terminal resize redraws so TUI frames repaint without clearing the full screen or terminal scrollback. #20
- Fixed modified Enter handling by parsing tilde-form sequences such as `ESC[13;2~` and `ESC[13;3~`. #20
- Fixed resize redraws for full-width terminal lines by disabling autowrap during frame painting and restoring it during cleanup. #22

## [0.2.6] - 2026-06-27

### Added

- Added a local Maven snapshot publishing helper that derives the base version from the latest Git tag, compiles all modules, and publishes all publishable modules to Maven local. #17
- Added `Ctrl+J` as a typed newline alias when terminal input can distinguish it from plain Enter. #17

### Fixed

- Fixed editor submit boundaries so undo and yank-pop state do not continue across submitted prompts. #17
- Fixed Scaladoc links that produced broken-link warnings during local publishing. #17
- Added parity coverage for fullwidth punctuation word navigation and streaming Markdown fenced-code stability. #17

## [0.2.4] - 2026-06-26

### Added

- Added a JVM-only Java and Kotlin interop facade for creating terminal-backed TUIs, `Text` and `Input` components, focus, run, exit, child attachment, and input submit callbacks through JDK functional interfaces. #14
- Added Java and Kotlin JVM setup documentation and smoke coverage for the interop API. #14

## [0.2.3] - 2026-06-23

### Added

- Added API parity helpers for typed global input listeners, cursor insertion, forced autocomplete auto-apply, optional terminal input draining, and insert-key parsing. #11
- Added deterministic asciinema demo scenarios, recording scripts, published clip links, and README/demo documentation for the interactive API. #11

### Fixed

- Fixed terminal shutdown input draining so pending buffered fragments are discarded without invoking input callbacks. #11

## [0.2.2] - 2026-06-21

### Added

- Added Markdown list-fidelity rendering options with richer source marker and task-list parsing, including `MarkdownRenderOptions.preserveSourceListMarkers`. #9
- Added task-list marker handling (`[ ]`, `[x]`, `[X]`) and detailed list block metadata to preserve list spacing and marker intent during rendering. #9

### Changed

- Changed terminal resize behavior to perform a full clear-and-redraw sequence when width or height changes. #9
- Changed ANSI-wide-cell slicing and wrapping to preserve partial-state safety around clipping boundaries. #9

### Fixed

- Fixed overlay composition on wide-cell boundaries to prevent partial wide-cell emission and keep width-safe output. #9
- Fixed wide grapheme clipping during text wrapping so clipped characters are carried to the next line instead of being dropped. #9

## [0.2.1] - 2026-06-21

### Added

- Added optional terminal integration APIs so interactive backends can set terminal title and progress without widening the required `Terminal` interface. #5
- Added `TUI`-owned terminal integration services for background color queries, OSC 11 parsing, color-scheme queries, and color-scheme change notifications with `dark`/`light` support. #5
- Added Warp Kitty image capability detection with explicit `tmux`/`screen` precedence, along with terminal cell-size parsing for runtime image sizing. #6
- Added cursor-safe image row reservation semantics for image output and runtime image sizing defaults in `Image` when terminal metadata is unavailable. #6
- Added Scala Native terminal publish artifacts in the build and docs updates for cross-module publishing visibility. #6

### Changed

- Changed terminal reply handling so protocol replies are consumed by `TUI` before they reach focused component input handling. #5
- Changed image sizing behavior so runtime cell-size metadata is used when valid and deterministic fixed fallback is preserved otherwise. #6
- Updated README/examples/docs with terminal integration helpers and image runtime behavior usage guidance. #5 #6

### Fixed

- Fixed malformed terminal protocol reply paths so unsupported or invalid replies no longer break render/input behavior. #5
- Fixed cell-size query parsing and image-row reservation behavior for mixed terminal/image output. #6

## [0.2.0] - 2026-06-20

### Added

- Closed major `pi-tui` parity gaps across autocomplete, selectors, settings,
  Markdown rendering, image helpers, and terminal keyboard handling. #1
- Added dependency-free fuzzy matching and optional fuzzy ranking for
  autocomplete, `SelectList`, and `SettingsList`. #1
- Added filesystem path completion, attachment-style path completion, natural
  trigger prefixes such as `#`, and debounced/cancellable autocomplete refresh.
  #1
- Added richer `SelectList` and `SettingsList` options, theme hooks, filtering,
  selection-change callbacks, and settings submenus. #1
- Added Markdown theme hooks, OSC 8 link rendering, optional highlighter hooks,
  and parser adapter boundaries while keeping the baseline module dependency-free.
  #1
- Added image file loading, header-only dimension sniffing, and cell sizing
  helpers around existing terminal image protocol output. #1
- Added conservative Kitty keyboard protocol negotiation and typed key event
  metadata for press, repeat, and release events. #1

### Changed

- Updated terminal input APIs around `KeyEvent` while keeping `TerminalInput.Key`
  as a compatibility constructor and extractor where practical. #1
- Updated README, docs, examples, and demos for the expanded parity behavior. #1

### Fixed

- Prevented key-release events from triggering keybindings or global `Ctrl+C`
  exit handling. #1
- Validated PNG IHDR chunks before reading image dimensions and narrowed image
  file-read error handling to expected I/O and security failures. #1
- Made the JVM Kitty keyboard negotiation expiry test avoid fixed-duration
  sleep assumptions. #1
- Made `SettingsList` filter backspace delete a full grapheme cluster. #1

## [0.1.2] - 2026-06-14

### Fixed

- Fixed editor submit callbacks so UI updates made during `onSubmit` render
  immediately.

## [0.1.1] - 2026-06-14

### Added

- Maven Central publishing workflow and publishing documentation.
- Scala CLI executable demos for quick local or Gist-based experiments.
- Open-source project metadata: license, contribution guide, security policy,
  code of conduct, and upstream attribution notice.

## [0.1.0] - 2026-06-13

### Added

- Core component/rendering API with `Component`, `Focusable`, `Container`,
  differential rendering, overlays, cursor markers, and virtual terminal tests.
- Unicode-aware text editing primitives and rendered multiline editor.
- Configurable keybinding manager covering editor, input, autocomplete, and
  select-list commands.
- JVM and Scala Native terminal backends behind shared terminal abstractions.
- Utility components including `Text`, `Box`, `Spacer`, `Input`, `SelectList`,
  `SettingsList`, `Loader`, and `CancellableLoader`.
- Pluggable Markdown and image modules.
- Interactive and non-interactive demos.
- GitHub Actions CI, jar packaging, GitHub Packages publishing, and GitHub
  release artifacts.

[Unreleased]: https://github.com/zikolach/siglyph/compare/v0.14.1...HEAD
[0.14.1]: https://github.com/zikolach/siglyph/compare/v0.14.0...v0.14.1
[0.14.0]: https://github.com/zikolach/siglyph/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/zikolach/siglyph/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/zikolach/siglyph/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/zikolach/siglyph/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/zikolach/siglyph/compare/v0.9.2...v0.10.0
[0.9.2]: https://github.com/zikolach/siglyph/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/zikolach/siglyph/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/zikolach/siglyph/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/zikolach/siglyph/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/zikolach/siglyph/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/zikolach/siglyph/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/zikolach/siglyph/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/zikolach/siglyph/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/zikolach/siglyph/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/zikolach/siglyph/compare/v0.2.7...v0.3.0
[0.2.7]: https://github.com/zikolach/siglyph/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/zikolach/siglyph/compare/v0.2.4...v0.2.6
[0.2.4]: https://github.com/zikolach/siglyph/releases/tag/v0.2.4
[0.2.3]: https://github.com/zikolach/siglyph/releases/tag/v0.2.3
[0.2.2]: https://github.com/zikolach/siglyph/releases/tag/v0.2.2
[0.2.1]: https://github.com/zikolach/siglyph/releases/tag/v0.2.1
[0.2.0]: https://github.com/zikolach/siglyph/releases/tag/v0.2.0
[0.1.2]: https://github.com/zikolach/siglyph/releases/tag/v0.1.2
[0.1.1]: https://github.com/zikolach/siglyph/releases/tag/v0.1.1
[0.1.0]: https://github.com/zikolach/siglyph/releases/tag/v0.1.0
