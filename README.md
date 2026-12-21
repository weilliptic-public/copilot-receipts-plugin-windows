# Weilliptic Copilot Plugin for Windows

GitHub Copilot plugin that audits AI-assisted code changes on Weilchain. Automatically records every file edit, prompt and commit as a receipt, giving tamper-proof provenance for AI-generated code. Works with the Copilot CLI and with Copilot in VS Code. This is the Windows build; on macOS use [`copilot-receipts-plugin`](https://github.com/weilliptic-public/copilot-receipts-plugin).

## Setup

### Prerequisites

- Windows 10 or 11, x64
- [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli) 1.0.125 or later, signed in
- [PowerShell 7](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows) (`winget install --id Microsoft.PowerShell --source winget`); Copilot runs this plugin's hooks in it
- [Git for Windows](https://git-scm.com/download/win)
- Your Weilliptic wallet, exported from the browser extension as `wallet.wc`

The plugin finds the wallet in your **Downloads** folder (`C:\Users\<you>\Downloads\wallet.wc`, or wherever Downloads has been moved, for example into OneDrive). To keep it somewhere else, set `WEILLIPTIC_ACCOUNT_FILE` once and open a new terminal:

```powershell
[Environment]::SetEnvironmentVariable("WEILLIPTIC_ACCOUNT_FILE", "C:\path\to\wallet.wc", "User")
```

### Install

The plugin is listed in the Weilliptic Copilot marketplace, next to the macOS plugin; install the Windows one:

```powershell
copilot plugin marketplace add weilliptic-public/copilot-receipts-plugin
copilot plugin install weilliptic-receipts-windows@weilliptic-copilot
```

**Installed 0.1.0 from this repo's own marketplace (`weilliptic-copilot-windows`)?** Move to the Weilliptic marketplace once:

```powershell
copilot plugin uninstall weilliptic-receipts@weilliptic-copilot-windows
copilot plugin marketplace remove weilliptic-copilot-windows
```

then install as above.

VS Code's Copilot agent uses the same plugin: restart VS Code after installing.

The first session in a repository installs the git hooks (`post-commit` and `reference-transaction`). The hooks keep their local ledger in `.weilliptic/` in the project; add `.weilliptic/` to the project's `.gitignore`.

### Update

Close Copilot and VS Code first (Windows can't replace a running `.exe`), then:

```powershell
copilot plugin marketplace update weilliptic-copilot
copilot plugin update weilliptic-receipts-windows@weilliptic-copilot
```

### Remove

```powershell
copilot plugin uninstall weilliptic-receipts-windows@weilliptic-copilot
```

## What it does

| Hook | Trigger | Purpose |
|---|---|---|
| `copilot-pretooluse-hook.exe` | Every Bash/Edit/Write/Create tool use (pre) | Checks token balance / audit quota before allowing the tool |
| `copilot-audit-hook.exe` | Every Bash/Edit/Write/Create tool use (post) | Records each file edit as a blockchain receipt and debits tokens |
| `copilot-user-prompt-submit-hook.exe` | Prompt submitted | Records the prompt for the turn's receipts |
| `copilot-stop-hook.exe` | End of turn | Debits the turn's remaining LLM calls and links the prompt to its receipts |
| `copilot-session-start-hook.exe` | Session start | Installs the git hooks in the project |
| `copilot-session-end-hook.exe` | Session end | Session cleanup |
| `git-commit-hook.exe` | Git post-commit | Persists the receipt ledger on commit |
| `git-ref-hook.exe` | Git reference-transaction | Records which commit this `git commit` made, for post-commit |

Hook logs are written to `%TEMP%\copilot-hooks.log`. `bin\SHA256SUMS.txt` lists the SHA-256 of every `.exe`.

## View Receipts

[Codensics](https://codensics.weilliptic.ai) lets you load any GitHub repository and view the audit receipts for each commit: who changed what, when, and with which AI session.

## License

MIT
