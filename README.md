# DOSAYGO Scoop bucket

Grip (`gripui`) is a local CLI that drives your own Chrome or Firefox browser over CDP and WebDriver BiDi so an AI agent and a human can share a session. This bucket installs the Windows x64 binary (`gripui.exe`) and verifies its SHA-256 against `bucket/gripui.json`.

```powershell
scoop bucket add dosaygo https://github.com/DO-SAY-GO/scoop-bucket
scoop install gripui
gripui --version
```

Requires Chrome or Firefox installed locally.

Browser actions require a paid Grip license (Solo Dev is $79/yr, Pro Runner is $499/yr). See [Grip pricing](https://gripui.com/go/pkg-scoop-grip?to=pricing), [license terms](https://gripui.com/terms), and the [Grip repository](https://github.com/DO-SAY-GO/gripui) for details.

Using Grip with an agent: [gripui MCP: a real browser for Claude Code and Codex](https://gripui.com/learn/mcp-real-browser), and [human handoff for agent login, 2FA, and CAPTCHA](https://gripui.com/handoff).
