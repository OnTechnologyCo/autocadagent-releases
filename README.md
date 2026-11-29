# AutoCadAgent — Official Windows x64 Releases

Connect **Codex (GPT)**, **Claude Code**, and **Gemini CLI** directly to **AutoCAD 2024** over a local Windows Named Pipe — draft, dimension, inspect, and edit real DWG geometry with **122 deterministic JSON-Schema CAD tools**.

## Latest Release: `v0.2.1` (Windows x64 Portable ZIP)

- **3-Day Free Trial (72h):** Full functionality unlocked immediately with no serial key required.
- **Offline PC HWID Lifetime License ($49):** Zero monthly subscriptions, zero cloud relay.
  - Buy Lifetime License Key: https://ontech.bytesell.app/products/autocadagent-v0-2-0-122-ai-cad-tools-for-autocad-2024-codex-claude-code-gemini-cli
- **Direct Download:** See [Releases v0.2.1](https://github.com/OnTechnologyCo/autocadagent-releases/releases/tag/v0.2.1)
- **SHA-256 (`AutoCadAgent-v0.2.1-win-x64.zip`):**
  ```
  187C280DD92FB4254E0AB33B49879817AFDCF7E2F0E58F62C75AC0F6F5092657
  ```

## Quick Start
1. Download and extract `AutoCadAgent-v0.2.1-win-x64.zip` (requires Windows x64, AutoCAD 2024, .NET 10 Desktop Runtime, WebView2 Runtime).
2. In AutoCAD 2024, open a drawing and run `NETLOAD` -> select `cad\AutoCadAgent.AutoCAD.dll`.
3. Run `Start-AutoCadAgent.cmd` — your 72-hour free trial begins automatically.
4. Click **Refresh -> Connect Drawing**, select Codex / Claude Code / Gemini CLI, and start designing.

## Changelog (`v0.2.1`)
- Added offline PC HWID licensing + 72-hour free trial with License modal (`Esc`/backdrop/`Enter` shortcuts) and CLI `cad-agent license` / `cad-agent activate` commands.
- Fixed Win32 handle cleanup in `ConPty.Start()` on process startup failure.
- Added automatic stale bridge manifest cleanup in `BridgeClient.Discover()`.
- Synchronized runtime bridge manifest version with assembly version (`0.2.1`).
