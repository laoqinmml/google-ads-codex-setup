---
name: google-ads-codex-setup
description: Guide Windows users through connecting a local Codex MCP client to Google Ads with OAuth, Google Cloud API access, and a local server. Use for setup, authorization errors, MCP registration, or connection checks. Do not use to change campaigns or bypass Google access requirements.
---

# Connect Codex to Google Ads on Windows

Guide the user through a local, user-controlled Google Ads MCP connection. Prefer their existing MCP repository and its documented launcher. For this workspace's `google-ads-mcp-local` implementation, read [references/windows-setup.md](references/windows-setup.md) before giving commands.

## Workflow

1. Confirm the local MCP project folder and inspect its README, launcher, authentication code, and `pyproject.toml`. Do not assume another repository uses the same setup.
2. Explain the prerequisites in Google Cloud and Google Ads. A personal Gmail account can authorize an External OAuth app. Production-account API access still requires the Google Ads API project to have the required access level, and the Google account must be permitted in the Ads customer or manager account.
3. Run the project's credential setup locally in PowerShell. Use the OAuth Desktop client JSON path when prompted. The user must complete Google's consent screen in their own browser. Never ask them to paste client secrets, refresh tokens, access tokens, or developer tokens into chat.
4. Register the local stdio server in Codex with a quoted absolute path. Check for an existing server name before adding or replacing configuration. Restart Codex if its MCP list does not refresh.
5. Verify the connection in stages. First discover accessible customers, then query the intended account's name, currency, and timezone using a read-only GAQL query. Do not print a full customer list or credentials.
6. Diagnose errors from the exact failing step. Distinguish a wrong working directory or client JSON path from OAuth `invalid_grant`, Google Ads API project access, and Ads account membership failures.

## Credential and access boundaries

- A downloaded OAuth client JSON, OAuth client ID, refresh token, Google Ads developer token, and customer ID are different values. Tell the user which kind of input a prompt expects.
- Keep OAuth credentials under the current Windows user's AppData or another user-controlled secret store. Never place credentials, exported account data, or raw tokens in the project or Git.
- Check the server implementation before requesting a developer token. The workspace implementation uses Google OAuth credentials and Google Ads API project access. It does not read a developer token. Other MCP implementations may differ.
- Google OAuth External / Testing consent may issue refresh tokens that expire after seven days for the Google Ads scope. Explain this when relevant, and direct the user to the OAuth app publishing and verification status if authorization repeatedly expires.
- Do not advise bypassing Explorer/Standard access, OAuth verification, manager-account authorization, or Google Ads account permissions.
- Keep the MCP read-only unless its code, user request, and explicit change approval establish write capability. This workspace server only exposes read-only discovery and GAQL search.

## References

- Read [references/windows-setup.md](references/windows-setup.md) for this workspace's PowerShell commands and troubleshooting.
- For another MCP repository, follow its current README and inspect its launcher and auth flow before giving setup instructions.
