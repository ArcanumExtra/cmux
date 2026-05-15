# Review Policies

## Auth and session security flows
- **Paths**: `Sources/Auth/**`, `web/app/handler/after-sign-in/**`, `Sources/AppDelegate+CmuxSSHURL.swift`, `Sources/CmuxSSHURLRequest.swift`, `Sources/RestorableAgentSession.swift`, `Sources/SessionIndex*.swift`, `Resources/bin/claude`, `tests/test_claude_wrapper_hooks.py`, `tests/test_cli_claude_teams_env.py`, `Resources/Info.plist`
- **Severity**: critical
- **Reason**: Changes can silently leak credentials, break sign-in/deep-link handoff, or corrupt attach/resume ownership in ways CI may not catch.

## Terminal input, IME, and routing
- **Paths**: `Sources/GhosttyNSView+IMEComposition.swift`, `Sources/GhosttyTerminalView.swift`, `cmuxTests/CJKIMEMarkedSelectionTests.swift`, `Sources/TerminalController.swift`
- **Severity**: high
- **Reason**: Small ordering or predicate changes can drop/duplicate key events, break IME behavior, or deadlock input paths under real interactive timing.

## Socket/RPC protocol and scope enforcement
- **Paths**: `Sources/TerminalController.swift`, `Sources/CmuxSocketEventMapper.swift`, `Packages/CMUXSocketProtocol/**`, `CLI/cmux.swift`, `CLI/CMUXCLI+SocketSupport.swift`, `CLI/CMUXCLI+SocketPath.swift`, `Sources/Panels/ExtensionBridgeRPC.swift`
- **Severity**: critical
- **Reason**: Protocol or scope/auth regressions can allow mis-execution or cross-surface mutations despite passing automated checks.

## Settings persistence and config migrations
- **Paths**: `Sources/KeyboardShortcutSettingsFileStore.swift`, `Sources/CmuxSettingsManagedValues.swift`, `Sources/CmuxSettingsJSONPersistence.swift`, `Sources/JSONCSettingsPatcher.swift`, `Sources/JSONCValueEditor.swift`, `CLI/CMUXCLI+CodexConfigToml.swift`, `Resources/shell-integration/**`
- **Severity**: high
- **Reason**: Edits can corrupt user config, lose comments/encoding, or create write-back loops/races that are hard to detect in CI.

## Shell wrappers, launcher scripts, and integration
- **Paths**: `Resources/bin/**`, `bin/claude`, `Resources/shell-integration/**`, `CLI/cmux.swift`, `Packages/CMUXAgentLaunch/**`
- **Severity**: critical
- **Reason**: Subtle argv/env/fd changes can leak secrets or break interactive SSH/terminal semantics across user environments.

## Workspace/session lifecycle and restore
- **Paths**: `Sources/Workspace*.swift`, `Sources/TabManager.swift`, `Sources/SessionPersistence.swift`, `Sources/SessionIndexStore.swift`, `Sources/PiSessionIndex.swift`, `Sources/Worktree/**`, `CLI/cmux.swift`
- **Severity**: high
- **Reason**: Lifecycle and identity changes can misroute state, leak cross-workspace effects, or lose restore integrity without obvious test failures.

## Extension bridge, panels, and storage isolation
- **Paths**: `Sources/Panels/**`, `Sources/Workspace.swift`, `Sources/TerminalControllerV2ParamParsingSupport.swift`
- **Severity**: critical
- **Reason**: Permission/scope/subscription/storage mistakes can widen trust boundaries or leak state across workspaces/bundles.

## Event bus/stream redaction and durability
- **Paths**: `Sources/CmuxEventBus.swift`, `Sources/CmuxEventStream.swift`, `Sources/CmuxEventPublishing.swift`, `Sources/CmuxLifecycleEventPublishing.swift`, `CLI/CMUXCLI+Events.swift`, `docs/events.md`, `**/events.jsonl*`
- **Severity**: critical
- **Reason**: Ordering, backpressure, rotation, or redaction regressions can leak sensitive data or degrade reliability under production load.

## Remote SSH/workspace and process integration
- **Paths**: `Sources/WorkspaceRemoteConfiguration.swift`, `Sources/RemoteRelayZshBootstrap.swift`, `daemon/remote/**`, `CLI/CMUXCLI+SSHCommandSupport.swift`, `Sources/FileExplorerStore.swift`, `Sources/**/SSH*.swift`
- **Severity**: high
- **Reason**: Quoting, option precedence, path resolution, and process-lifecycle errors can cause unsafe execution or broken remote behavior not fully covered by tests.

## App lifecycle, window routing, and focus behavior
- **Paths**: `Sources/AppDelegate.swift`, `Sources/App/SettingsWindowPresenter.swift`, `Sources/cmuxApp.swift`, `Sources/**/TabManager*.swift`
- **Severity**: medium
- **Reason**: Subtle ordering/focus/presentation changes can create user-visible no-op or misfocus behavior that requires manual UX validation.

## Terminal URL/click and drag-drop routing
- **Paths**: `Sources/DragOverlayRoutingPolicy.swift`, `Sources/ContentView.swift`, `Sources/TerminalPaneDropTargetView.swift`, `Sources/**/performDragOperation*`, `Sources/Panels/MarkdownPanel.swift`, `Sources/Panels/MarkdownPanelView.swift`
- **Severity**: high
- **Reason**: Routing changes can silently redirect file/URL handling away from intended terminal workflows despite green tests.

## CI/release/signing and supply-chain controls
- **Paths**: `.circleci/config.yml`, `.github/workflows/**`, `scripts/**`, `scripts/build-sign-upload.sh`, `ghostty`, `vendor/bonsplit`, `Resources/cmux.entitlements`, `**/*.entitlements`, `*.xcodeproj/**`, `*.xcworkspace/**`
- **Severity**: critical
- **Reason**: Automation, signing, or dependency verification edits can weaken trust boundaries and impact all shipped artifacts.

## Instructions
- Require human judgment when a change shifts behavior between strict rejection/fail-closed and permissive fallback/best-effort handling in parsers, routing, config, or auth flows.
- Require human judgment when a PR adds, removes, or weakens safety guards and fallback paths in critical execution, restore, settings, or teardown flows.
- Require human judgment when a PR changes whether errors are surfaced, redacted, logged, retried, or suppressed for users/operators.
- Require human judgment when removing aliases/legacy behavior or intentionally reverting behavior to ensure compatibility impact and regression risk are acceptable.
- Require human judgment when a bugfix PR also introduces broad refactors to decide whether to keep a minimal fix or split scope.
- When reliable automated coverage is impractical, require human judgment that manual QA evidence is sufficient for the change risk.
- Require human judgment when adding/removing/reordering timing-based async deferrals, throttles, or retries that are used to avoid races.
- Require human judgment when changes alter app-vs-surface scope, focus side effects, or shortcut/drop defaults that affect user workflow expectations.
- Require human judgment when wrapper or CLI command-routing semantics change to verify backward/forward compatibility with external tooling.
- Require human judgment when default permissions or dangerous-mode defaults are broadened to confirm security/usability tradeoffs.
