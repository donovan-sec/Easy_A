# Easy_A

PowerShell scripts for a few admin tasks. The Microsoft 365 scripts sign in interactively. `automation/`, `alerts/`, and `docs/` are placeholders.

## Purpose

The scripts in `scripts/` do five jobs:

- Look up a public IPv4 address, or look up DNS records for a domain
- Quarantine mail from a sender or domain with an Exchange Online transport rule
- Print risky Entra ID sign-ins from the first page of Microsoft Graph sign-in logs
- Start a Compliance Search for a subject and sender
- Revoke a user's sign-in sessions

## Key features

- Interactive sign-in through `Connect-MgGraph`, `Connect-ExchangeOnline`, or `Connect-IPPSSession`
- Risky sign-in listing from Microsoft Graph (`scripts/RiskLevel.ps1`)
- Scripts you run yourself from a PowerShell prompt

App-only Graph access is not implemented. There is no client-credential flow, certificate auth, or stored client secret. The scripts are not PowerShell modules, and they are not wired for Azure Automation or unattended Cloud Shell. `.github/workflows/ci.yml` parses the PowerShell scripts on pull requests and on pushes to `main`. It does not run the scripts or call Microsoft 365.

## What's included

| Path | What is in the repo |
|------|---------------------|
| `scripts/` | Five PowerShell scripts, described below |
| `automation/` | Placeholder `file.txt` only. No ARM templates, deploy scripts, or schedulers |
| `alerts/` | Placeholder `file.txt` only. No Teams or email alerting |
| `docs/` | Placeholder `file.txt` only. No setup guides or permission docs |
| `README.md` | This file |
| `LICENSE` | MIT license text |
| `.github/workflows/ci.yml` | GitHub Actions job that syntax-checks every `*.ps1` file |
| `.gitignore` | Ignores macOS `.DS_Store` files |

## Scripts

### `scripts/Eye_of_Sauron.ps1`

Prompts for an IPv4 address or a domain name.

- An IPv4 address is sent to `https://ipinfo.io/<ip>/json`. The script prints the geolocation fields ipinfo.io returns.
- Any other input is passed to local `nslookup` for A, MX, TXT, and PTR queries.

This script does not sign in to Microsoft 365.

### `scripts/Gandalf.ps1`

Requires the `ExchangeOnlineManagement` module. Connects with interactive `Connect-ExchangeOnline`, then creates a transport rule that quarantines messages whose From address matches the addresses or domains you enter. It asks you to confirm before it creates the rule.

### `scripts/RiskLevel.ps1`

Connects with interactive `Connect-MgGraph` and requests the delegated scopes `AuditLog.Read.All` and `Directory.Read.All`. The default Graph sign-in opens a browser. The script calls `GET https://graph.microsoft.com/v1.0/auditLogs/signIns` once and prints rows whose `riskLevelDuringSignIn` is not `none`. It does not follow `@odata.nextLink`, so results are limited to the first page.

### `scripts/dyson.ps1`

Connects with interactive `Connect-IPPSSession` (Security & Compliance PowerShell, from `ExchangeOnlineManagement`). It creates a Compliance Search for the subject and sender you type, starts that search, waits 30 seconds and then 60 seconds, and prints the search object. It does not purge or delete messages.

### `scripts/revoken_a_token.ps1`

Connects with interactive `Connect-MgGraph` and requests the delegated scopes `User.ReadWrite.All` and `Directory.ReadWrite.All`. It calls `Revoke-MgUserSignInSession`, which invalidates that user's refresh tokens and browser session cookies. It does not delete registered MFA methods.

## Quick start

1. Clone the repo.

   ```bash
   git clone https://github.com/donovan-sec/Easy_A.git
   cd Easy_A
   ```

2. Install the module for the script you want to run.

   - Gandalf and Dyson: `Install-Module ExchangeOnlineManagement -Scope CurrentUser`
   - RiskLevel and Revoken: `Install-Module Microsoft.Graph -Scope CurrentUser`
   - Eye of Sauron: no module. It needs `nslookup` on `PATH` and outbound HTTPS to ipinfo.io.

3. Run the script in PowerShell and complete the sign-in window when one appears.

   ```powershell
   ./scripts/Gandalf.ps1
   ```

No app registration is required. The scripts do not read a client id, tenant id, or client secret.

## Security notes

- You sign in as the account running the script. That account needs rights for the action: Exchange transport rules, audit-log read, compliance search, or user session revocation.
- Gandalf quarantines matching mail after you confirm the prompt, and it creates the rule at priority 0.
- Dyson searches Exchange content across `ExchangeLocation All` for the subject and sender you enter.
- Eye of Sauron sends the IPv4 address you enter to ipinfo.io.
- Nothing in this repo loads secrets from Azure Key Vault or GitHub Actions.
- `automation/`, `alerts/`, and `docs/` have no deployable content.

## Roadmap ideas

- [ ] GUI frontend (Teams, PWA, or portal)
- [ ] Role-based access summary and alerts
- [ ] Unified log archiving
- [ ] Graph and Power Automate hybrid flows
- [ ] Unattended app-only authentication
- [ ] Real contents for `automation/`, `alerts/`, and `docs/`

## Contributing

Open an issue or a pull request.

## License

MIT License. See [LICENSE](LICENSE).

## Support

If a script saves you time, star the repo and pass it to another admin.
