# Windows Setup Reference

This guide describes the local read-only server in the sibling `google-ads-mcp-local` project. Replace `<MCP_DIR>` with that project's absolute path. Use the actual Google Cloud project and OAuth client selected by the user.

## Prerequisites

- Windows PowerShell 5.1 or PowerShell 7.
- Python 3.11 or later and `uv` available to the current Windows user. The launcher in this workspace expects `uv.exe` at `%USERPROFILE%\.local\bin\uv.exe`.
- A Google Cloud project with Google Ads API enabled and an OAuth Desktop app client JSON file.
- A Google Ads API access level that permits the intended account. Test access is limited to test accounts. Production accounts require the applicable production access level, such as Explorer or Standard.
- The authorizing Google account has permission on the target Google Ads customer. For a child account reached through a manager account, obtain the manager customer ID for the optional login-customer prompt.

For a personal Gmail account, configure OAuth consent as External and add the Gmail address as a test user while the app is in Testing. Testing-mode refresh tokens for the Google Ads scope can expire after seven days. For longer-lived use, review the app's publishing status and any Google verification requirements.

## Prepare the OAuth client

Create or select an OAuth client of type **Desktop app** in Google Cloud. Download the client JSON to a local folder protected for the current Windows user. This file is the OAuth client configuration, not the refresh token or Google Ads customer ID.

The OAuth scope used by this workspace server is `https://www.googleapis.com/auth/adwords`. The local setup script opens the consent flow in the user's browser and saves the returned authorized-user credentials under `%APPDATA%\google-ads-mcp\credentials.json`. It does not print the token.

## Authorize in PowerShell

Change to the MCP project directory before using relative paths. Starting from `C:\Windows\System32` is a common cause of `can't open file` errors.

```powershell
Set-Location "<MCP_DIR>"
Get-Location
Test-Path ".\setup_credentials.py"
$uv = Join-Path $env:USERPROFILE ".local\bin\uv.exe"
Test-Path $uv
& $uv run --project . python .\setup_credentials.py
```

At `OAuth client JSON path`, press Enter only when the displayed default path is the correct downloaded client JSON. Otherwise enter the full path to that JSON file. Do not enter an OAuth client ID, refresh token, or customer ID at this prompt. Complete Google's consent flow in the opened browser and return to PowerShell. At the manager account prompt, enter digits only or press Enter if no manager account is used.

Confirm the setup files exist without printing their contents:

```powershell
Test-Path (Join-Path $env:APPDATA "google-ads-mcp\credentials.json")
Test-Path (Join-Path $env:APPDATA "google-ads-mcp\settings.json")
```

Do not use `Get-Content` on `credentials.json`, and do not copy its contents into Codex configuration or Git.

## Register the MCP in Codex

Check existing servers first:

```powershell
codex mcp list
```

If `google_ads` is not already registered, add the local stdio server using an absolute, quoted path:

```powershell
codex mcp add google_ads -- powershell.exe -NoProfile -ExecutionPolicy Bypass -File "<MCP_DIR>\start_server.ps1"
```

Restart Codex, then confirm `google_ads` appears in the MCP list. The launcher sets `GOOGLE_APPLICATION_CREDENTIALS` to the AppData credential file and starts the local server through `uv`.

If the server name is already registered, inspect the existing entry before changing it. Do not create a duplicate or remove a working entry without the user's direction.

## Verify access

Use the MCP tool `customers_list_accessible_customers` to confirm discovery. Then query the intended customer ID, without dashes, through `search_search`:

```sql
SELECT customer.id, customer.descriptive_name,
       customer.currency_code, customer.time_zone
FROM customer
LIMIT 1
```

The returned descriptive name should match the intended Ads account. A successful customer discovery alone does not prove production API access. Never print the full accessible-customer list in a shared report.

The local server uses the Google Ads API version declared in `server.py`, sends requests over REST/HTTPS, and exposes read-only account discovery and GAQL search. Its current implementation does not request or store a Google Ads developer token. Inspect another server's current code and docs before applying this detail to it.

## Troubleshooting

| Symptom | Check |
|---|---|
| `can't open file ... setup_credentials.py` | Run `Get-Location`, then `Set-Location "<MCP_DIR>"`. Confirm `Test-Path .\setup_credentials.py`. |
| OAuth client JSON not found | At the path prompt, provide the full file path to the downloaded Desktop OAuth JSON. Do not paste the client ID or token there. |
| `invalid_grant` during refresh | The grant may be expired or revoked. Check whether OAuth consent is still in Testing, then rerun local authorization. Revoke the old app grant from the Google Account security page only when a new consent flow is needed. |
| API access denied for a production customer | Check the Google Ads API access level on the same Cloud project used by the server. Test access cannot query production accounts. |
| Customer is not accessible | Confirm the authorizing Gmail/Google account is added to the target customer, or provide the correct manager customer ID when querying a child account. |
| `uv.exe` not found | Install `uv` for the Windows user, verify `%USERPROFILE%\.local\bin\uv.exe`, and restart the Codex MCP process. |
| MCP does not appear after registration | Check `codex mcp list`, confirm the absolute launcher path, then restart Codex. |

When diagnosing failures, ask for the error text with tokens, email addresses, client JSON, and complete customer lists removed.
