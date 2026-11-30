# Authentication

*Tokens (tsid), HTTP Basic, IP allowlists, and brute-force protection.*

The Velip Public API v2 supports token authentication (`tsid`) for all integrations. HTTP Basic (username and password) is deprecated and ends on **2026-12-29**.

## 1. Token (`tsid`) — recommended

A `tsid` is a long-lived API token bound to a customer account and (optionally) a user. You obtain one through the Velip web portal (integrations screen). To verify that a token is valid, call [`GetUserID`](auth-token/GetUserID.md).

Once you have it, send it on every API request:
```bash curl (URL parameter)
curl -X POST 'https://<base>/api/v2/MakeSMS.php' \
  -d 'tsid=YOUR_TSID' \
  -d 'dest=5511999999999' \
  -d 'message=Hello'
```

```bash curl (Bearer header)
curl -X POST 'https://<base>/api/v2/MakeSMS.php' \
  -H 'Authorization: Bearer YOUR_TSID' \
  -d 'dest=5511999999999' \
  -d 'message=Hello'
```
The server checks the token against `cd_psid` and resolves the active customer (`cdcs_id`) for the request.

> **Note**
> Permanent API tokens are 30 characters long. The first 10 characters are used as the token identifier in logs and rate-limit accounting. (The former 20-character session tokens issued by `GetUserID` were retired in 2026-08.)


## 2. HTTP Basic (deprecated)

Username and password (HTTP Basic) work only for accounts where Velip enabled this mode, and the password is the same one used to sign in to the portal. It ends on **2026-12-29**: from that day every request with username and password gets `143`. [`GetUserID`](auth-token/GetUserID.md) already does not accept it.

Move your integration to a token (section 1) before 2026-12-29: create the token in the portal and send it as `tsid` or in the `Authorization: Bearer` header, in place of the username and password.

When HTTP Basic is refused, the answer is `140` whether or not the password was right: wrong password, inactive account or user, account under review, API disabled, HTTP Basic not enabled for the account, or a request from an IP that is not on the account's IP allowlist all look the same.

## 3. SID (session)

The `sid` parameter is an internal session ID issued during long-running interactive flows (mostly used by Velip's own routines). It is interchangeable with `tsid` in most endpoints — when both are present, `tsid` takes priority.

## IP allowlist

Each customer can restrict API access to a list of allowed IPs (`cd_ip` table, managed in the admin portal). Behaviour:

- If the customer has **zero** allowlisted IPs, requests are accepted from any IP.
- If at least one IP is configured, all requests must originate from that list.

## Brute-force protection

The API enforces both temporary rate limiting and permanent IP bans:

| Threshold | Window | Effect |
| --- | --- | --- |
| 100 failed attempts | 60 minutes | IP added permanently to `cd_ip_blacklist` (origin: `log_api_cli`). Returns code `199`. |
| 50 user/password failures | 60 minutes | IP added permanently to blacklist (origin: `auth_brute_force`). Returns code `199`. |
| 15 SID-not-found errors (`102`) | 10 minutes | IP added permanently to blacklist (origin: `anti_probe`). Returns code `199`. |
| 20 attempts | 10 minutes | Temporary block. Returns code `131`. |
| 5 user/password attempts per user | 10 minutes | User-specific temporary block. Returns code `132`. |
| `cdcs_tokens_blockeds = 1` on the account | n/a | All tokens for the customer are disabled. Returns code `198`. |

Permanent blacklist entries are removed only by the admin team via the management UI.

## Security tips

- Treat `tsid` like a password. Store it in a secret manager, never in source code.
- Combine `tsid` with the IP allowlist — the two together stop most leaked-token scenarios.
- If you suspect a token leaked, rotate it from the portal: the old `tsid` becomes invalid immediately.
- Avoid sending tokens in URL query strings on requests to non-Velip domains. Prefer the body or the `Authorization` header.

## Errors related to authentication

See [Error codes](errors.md) for the full table. The most common ones in this context:

| Code | Meaning |
| --- | --- |
| `100` | `fail authentication` — token invalid, account inactive, or required parameters missing. |
| `102` | `SID not found` — `sid`/`tsid` does not exist or expired. |
| `105` | `IP not authorized: <ip>` — the token's account has an IP allowlist and the request IP is not on it. With HTTP Basic the same case answers `140`. |
| `114` | `Token not allowed for REST API` — the token was created for the MCP Server (manual MCP token or OAuth connector) and only works through it. Use a regular API token for direct calls. |
| `130` | No username or password supplied. |
| `131` | Too many attempts from this IP (temporary). |
| `132` | Too many attempts for this user (temporary). |
| `140` | Username or password invalid, inactive account or user, account under review, API disabled, HTTP Basic not accepted for this account, or the request IP is not on the account's IP allowlist. |
| `142` | API access is not enabled for this account. |
| `143` | HTTP Basic is no longer accepted (from 2026-12-29; `GetUserID` already). Use a token. |
| `198` | All tokens blocked for this customer. |
| `199` | IP is on the permanent blacklist. |
