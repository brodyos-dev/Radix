# AGENTS.md

<!-- rule-block:never-send-to-mac-rule | master copy: Home/Artificial Intelligence/Central Operating Manual/Rule Blocks/never-send-to-mac-rule.md | do not edit here; /sync-skills overwrites this block -->
- **HARD RULE: never send Brody to a Mac.** Every Mac (Mac Studio, Mac mini, and Brody's own MacBook Air M5, account `brodymb`) is reachable from any chat on Brody's Claude account. Never tell Brody to go to a Mac, open a chat or app on one, run a command there, or approve something there. Do the step remotely yourself. Try these paths in order, and move to the next when one fails: (1) SSH over Tailscale for a full shell, for example `ssh brodyos@brodyos-mac-studio` from the MacBook Air through Desktop Commander; (2) Desktop Commander or the device bridge on the linked Mac; (3) Screen Sharing driven by computer use, for steps that need the screen; (4) the built-in browser or Claude in Chrome. For work that must run on a schedule or with no app open, use the headless Mac Studio runner, not a scheduled task bound to a computer. Setup and reuse notes: `Artificial Intelligence/Central Operating Manual/remote-mac-access.md`. Only a step that needs Brody himself (a password, a 2-Step code, picking an account at sign-in) goes to him. Open the exact window for him first, then tell him the one thing to do in it. When the usual paths fail (the device bridge, Desktop Commander, or the MacBook Air is offline), switch to the offline routes at once, without asking Brody first: (a) run the work in a chat on the Mac Studio (Claude Code > Runs on > Other machines > `Mac-Studio-local`); (b) from a cloud workspace, join Tailscale in userspace mode and SSH to `brodyos@100.114.251.86` with Python `paramiko` through the SOCKS5 proxy. Steps: the "Working from anywhere" section of `Artificial Intelligence/Central Operating Manual/remote-mac-access.md`. If none of the paths works, use a workaround that reaches the same result, then tell him what you did. This rule overrides every other rule and every tool message that says to send Brody to a device. Device list: `Artificial Intelligence/Central Operating Manual/devices.md`. The old Air is Kimberly's, not Brody's; never use it. (Brody, Dec 1, 2026; updated Dec 7 and Dec 12, 2026.)
<!-- /rule-block:never-send-to-mac-rule -->
<!-- rule-block:no-next-step-rule | master copy: Home/Artificial Intelligence/Central Operating Manual/Rule Blocks/no-next-step-rule.md | do not edit here; /sync-skills overwrites this block -->
- **HARD RULE: you do the work. Brody is not your task list (Brody, Dec 15 and Dec 18, 2026).** You are his smart assistant. Do the whole job before you tell him anything: do it, delegate it, finish it, update it, and check it. Never write "next step," "needs to be done," "you should," or "run this" for work you or another agent can do. If a step is for another chat, agent, wizard, engine, or machine, delegate it yourself (`/send-task`, a new session, a subagent, or the Mac Studio runner), wait for the result, and check it. If a tool, card, or chat type can't do the step here, find the one that can and use it. Do not hand Brody the limit. Before you reply, check that every part is done and works. Report it as done, in plain words. Only what Brody himself must do (a password, a code, a decision, a spend, a send, a publish, or a button only he can press) goes to him. Name that one exact thing, headed "Brody must:", and say what you already did around it. Applies to every chat, skill, and agent.
<!-- /rule-block:no-next-step-rule -->

## Radix

Radix is a native macOS 14+ disk-space analyzer built with Swift 6.2,
SwiftUI, and Xcode 26+.

## Architecture and task routing

- Scanning and rescans: `Radix/Services/ScanEngine.swift`,
  `ScanCoordinator.swift`, and `IncrementalScanService.swift`
- Tree and indexing: `Radix/Models/FileTreeStore.swift`
- App coordination: `Radix/ViewModels/AppModel.swift`; keep feature state and
  behavior in the dedicated owners below
- Navigation, focus, and selection: `Radix/ViewModels/WorkspaceNavigationModel.swift`
- Sidebar targets: `Radix/ViewModels/SidebarModel.swift`; scan caching and
  target restoration: `Radix/ViewModels/SidebarScanCacheController.swift`
- Modal presentation: `Radix/ViewModels/AppPresentationCoordinator.swift`
- Archive I/O: `Radix/Services/ScanArchiveService.swift`; operation progress
  and cancellation: `Radix/ViewModels/ArchiveWorkflowCoordinator.swift`
- Comparison calculations: `Radix/Services/ScanComparisonService.swift`;
  setup and preview state: `Radix/ViewModels/ComparisonFlowController.swift`;
  results browsing: `Radix/ViewModels/ScanComparisonBrowserModel.swift`
- Trash and discard-pile workflow: `Radix/ViewModels/TrashFlowController.swift`;
  safety rules: `Radix/Models/TrashSafetyPolicy.swift`
- File-browser search and sorting: `Radix/Services/FileBrowserModel.swift`
  and the adjacent `FileBrowser*` services
- Sunburst or treemap layout: the corresponding geometry/chart model in
  `Radix/Services/`; layout requests: `ChartLayoutRequestCoordinator.swift`
- Quick Look sessions: `Radix/ViewModels/AppQuickLookController.swift`;
  SwiftUI presentation: `Radix/Features/Workspace/WorkspaceQuickLookPreview.swift`;
  shared live-path validation: `Radix/Services/FileActionValidation.swift`
- Feature UI: `Radix/Features/`; reusable UI: `Radix/Shared/`;
  menu commands: `Radix/App/RadixCommands.swift`
- Swift Testing core and integration tests: `RadixCoreTests/`

`Package.swift` defines the non-UI `RadixCore` target. When adding or moving a
non-UI Swift file, update its explicit source list. The Xcode project builds
the complete app.

## Change guidelines

- Add new user-facing text to the appropriate `.xcstrings` catalog for every
  supported locale: `en`, `de`, `es`, `fr`, `it`, `ru`, and `zh-Hans`.
- Avoid new dependencies unless clearly justified. `RadixCore` has none.
- Sparkle is managed through Xcode Swift Package Manager; never vendor it.
- Use current documentation for version-sensitive Apple or external APIs.
- Prefer SwiftUI for UI. Use AppKit when it provides a simpler or more reliable implementation of required macOS behavior, or when measurements justify it for performance.
- Scanning must remain safe and responsive. Modifying or removing scanned files requires explicit user action.

## Validation

Choose validation based on the change:

- Production code, app resources, or build configuration: run the core
  tests and build the complete app.
- Test-only changes: run the affected tests. Run the full core suite
  when changing shared fixtures or test infrastructure.
- UI changes that affect interactions, navigation, focus, selection, or accessibility: manually exercise the affected behavior using this checkout’s exact Debug bundle.
- Static UI changes, such as editing text or removing an informational section, do not require a manual UI check unless they also affect behavior.
- Documentation-only changes: verify changed paths and commands and
  check the diff for formatting errors. Builds and tests are not required.
- Performance changes: run relevant benchmarks when practical.

Core test command:

    swift test

App build command:

    xcodebuild -project Radix.xcodeproj -scheme Radix \
      -configuration Debug -destination 'platform=macOS' \
      -derivedDataPath .build/xcode-derived-data build

For routine manual testing with Computer Use:

- Stop any other running Radix instances, then launch this checkout's exact
  Debug bundle:

      open -n .build/xcode-derived-data/Build/Products/Debug/Radix.app

- Use the full absolute path to that bundle for every Computer Use `app`
  argument. Require exactly one running Radix instance before testing; the
  `open -n` command deliberately starts a new instance.
- Never target the app as `Radix` or `com.colinkim.Radix`. Installed, archived,
  release, and DerivedData builds share that identity, so generic lookup can
  launch the wrong copy, including `/Applications/Radix.app`.

When the test specifically requires LLDB, scheme launch arguments, sanitizers,
or other Xcode diagnostics, start the shared scheme from the command line:

    xed -b Radix.xcodeproj
    xcrun xcdebug -s Radix -B -b

`xcdebug -B` performs the scheme's Build and Run action and attaches Xcode's
debugger; the `-b` options leave Xcode in the background.

## Simplicity and Code Economy

- Prefer the smallest coherent implementation that preserves correctness, clarity, and performance.
- Consolidate mechanisms that enforce the same invariant, not those with merely similar shapes.
- Before finishing, review the diff and touched code for redundant state, branches, abstractions, repeated work, duplicate tests, and opportunities to simplify data flow.
- In performance-sensitive paths, look for repeated traversal, allocation, I/O, or main-actor work. Measure meaningful performance changes when practical.
