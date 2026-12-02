# AutoCadAgent — Official Windows x64 Releases

Connect **Antigravity (`agy`)**, **Claude Code**, and **Codex (GPT)** directly to **AutoCAD 2024–2027** over a 100% local Windows Named Pipe — draft, dimension, inspect, and edit real DWG geometry with **122 deterministic JSON-Schema CAD tools**, or run standalone with the **Built-in 2D CAD Simulator & ASCII DXF Export**.

## Latest Release: `v1.0.0` (Windows x64 Portable ZIP)

- **3-Day Free Trial (72h):** Full functionality unlocked immediately with no serial key required.
- **Offline PC HWID Lifetime License ($49 USD):** Zero monthly subscriptions, zero cloud relay.
  - Global Checkout (ByteSell): https://ontech.bytesell.app/products/autocadagent-v0-2-1-122-ai-cad-tools-for-autocad-2024-codex-claude-code-gemini-cli
- **Direct Download:** See [Releases v1.0.0](https://github.com/OnTechnologyCo/autocadagent-releases/releases/tag/v1.0.0)
- **SHA-256 (`AutoCadAgent-v1.0.0-win-x64.zip`):**
  ```
  B3EADF0C53FA0FE041453E336C44D7D7914C559EA52B9102DFBA8B15F61CAF4D
  ```

> **🇰🇷 한국(국내) 구매자 직거래 안내:** 한국 내 개인·기업 구매자는 해외 결제(ByteSell)를 이용하지 않고 **`ontech@ontechdev.com`**으로 메일 문의해 주시면 **원화(KRW) 직접 결제·금액 처리 및 오프라인 라이선스 발급**이 가능합니다.

## Quick Start
1. Download and extract `AutoCadAgent-v1.0.0-win-x64.zip` (Windows 10/11 x64, AutoCAD 2024–2027 optional — simulator works standalone).
2. **With AutoCAD 2024–2027:** Open a drawing and run `NETLOAD` -> select `cad\AutoCadAgent.AutoCAD.dll`. AutoCadAgent TUI automatically launches and connects to the active drawing (reopen anytime with `CADAGENTUI`).
3. **Without AutoCAD (Simulator Mode):** Run `AutoCadAgent.Tui.exe --simulator` to draft on the built-in 2D CAD canvas and export standard ASCII `.dxf` files.
4. Open **⚙ Settings** to configure Antigravity (`agy`), Claude Code, or Codex models & Reasoning Effort (`Low`–`Max`), or click **? Guide** for the built-in 4-tab English/Korean setup guide.

## Highlights (`v1.0.0`)
- Auto-launching TUI on `NETLOAD` (`--connect-pipe`) + `CADAGENTUI` command inside AutoCAD 2024–2027.
- Replaced Gemini CLI with **Antigravity CLI (`agy`)** + dedicated **⚙ Settings** modal with Model presets & Reasoning Effort (`Low`–`Max`).
- Terminal file attachments (`📎`), drag-and-drop, smart `Ctrl+C`/`Ctrl+V` (including `Win+Shift+S` clipboard screenshot paste as PNG), and 2D viewport snapshot capture (`📷`).
- Built-in 4-tab Beginner Setup & AI CLI Guide (**? Guide**) in English & Korean.
