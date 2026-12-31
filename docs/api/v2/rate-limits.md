# Rate limits

*Per-IP, per-user, and per-channel quotas enforced by the API.*

The Velip API enforces several layers of throttling. They are independent — a request may be rejected for hitting any of them.

## 1. Anti brute-force (authentication)

Counted on **failed** attempts only. See [Authentication](authentication.md) for the full table. With HTTP Basic, every refusal answers `140` (wrong password, inactive account, account under review, API disabled, IP not on the allowlist) and counts here: an integration that keeps calling after a `140` can get its IP permanently blacklisted, and re-enabling the account does not remove it. Stop retrying and contact support.

| Counter | Window | Result |
| --- | --- | --- |
| 20 failed attempts per IP | 10 minutes | Code `131` until the window passes. |
| 5 failed attempts per user | 10 minutes | Code `132` for that user. |
| 100 failed attempts per IP | 60 minutes | **Permanent** IP blacklist (code `199`). |
| 50 failed credential attempts per IP | 60 minutes | **Permanent** IP blacklist (code `199`). |
| 15 unknown-SID errors (`102`) per IP | 10 minutes | **Permanent** IP blacklist (anti-probe, code `199`). |

## 2. HTTP duplicate suppression

Per-endpoint, opt-in. Most send endpoints accept `httpdup` (seconds, 1–600) and reject a second request to the same destination within the window.

```bash
# Reject duplicates within 60 s
curl -X POST 'https://<base>/api/v2/MakeSMS.php' \
  -d 'tsid=YOUR_TSID' -d 'dest=5511999999999' \
  -d 'message=Hi' -d 'httpdup=60'
```

Pass `httpdup=0` to disable. The default behaviour without `httpdup` is **a 10-second** dedup window in most send endpoints, applied automatically.

When triggered, the API returns code `244` (`http duplicidade` / `http duplicity`).

## 3. Channel quotas

Some channels enforce additional caps independent of authentication and dedup.

### SMS night limit (Brazil)

Between **22:00 and 06:00 (server time)**, every customer has a configurable night cap on outbound SMS (`cdcs_sms_nightlimit`, default **300**). When the cap is hit, the API returns code `245` (`night limit`) and rejects further sends for the night.

The cap counts only successful sends originated by `MakeSMS` for the customer.

### Customer balance

Send endpoints check `cdcs_saldo > cdcs_saldo_limite` before issuing the message and return code `250` (`no credit`) when balance is insufficient. Resellers' children also need their parent's balance to clear the same check.

### Block lists

Each customer maintains a destination block list (`cd_bloqueados_cli`). Sends to a blocked destination return code `260` (`number blocked by list`). In [`MakeTTSCall`](voice/MakeTTSCall.md#code-250) the code is `250`, with status `BK_CLI`.

### Per-call regional / holiday block

[`MakeTTSCall`](voice/MakeTTSCall.md) applies the calling-time window of the destination's area code (time of day, Saturday, weekend and holidays) when the request carries `bkddd=1` or `bkddd=2`. Outside the window the call is not placed and the response is HTTP 400 with code `230` (`block ddd time`). With `bkddd=2` the attempt is also recorded in the call history with status `SK` (skipped) and the response carries its `cd_id`. In both cases there is no queue and no automatic retry: send the call again inside the window.

## 4. Credit purchase

| Endpoint | Limit | Result |
| --- | --- | --- |
| [`CreatePixCharge`](credit/CreatePixCharge.md) | 10 unpaid charges per account created in the last hour (API and portal) | HTTP 429, code `240`. |
| [`CreatePixCharge`](credit/CreatePixCharge.md) | 12 attempts in 6 minutes and 120 per hour per user; 1,000 per account per day. Refused attempts count too | HTTP 429, code `241`. |
| [`CreatePixCharge`](credit/CreatePixCharge.md) | One charge being created at a time per account (waits up to 10 s) | HTTP 429, code `242`, with `Retry-After`. |
| [`GetChargeStatus`](credit/GetChargeStatus.md) | 60 requests per hour per account, balance-only requests included | HTTP 429, code `210`, with `Retry-After`. |

## 5. Status and report queries

| Endpoint | Limit | Result |
| --- | --- | --- |
| [`GetCallStatus`](voice/GetCallStatus.md) | 200 list requests per account per hour; single lookups capped per day in proportion to the call volume | HTTP 429, code `429`, with `Retry-After`. |
| [`GetMessageStatus`](messages/GetMessageStatus.md) | 200 list requests per account per hour; 5,000 single lookups (`id`, `message_id`, `ctid` of one message) per account per day | HTTP 429, code `429`, with `Retry-After`. |
| [`GetMessageCampaignsList`](messages/GetMessageCampaignsList.md) | 200 requests per account per hour | HTTP 429, code `429`, with `Retry-After`. |
| [`GetChannelSummary`](messages/GetChannelSummary.md) | 200 requests per account per hour | HTTP 429, code `429`, with `Retry-After`. |

Requests refused by validation (codes `460`–`466`) do not count. Prefer one list by campaign or period over polling each message or call.

## 6. Destination lists and campaigns

Per account, counted together for the API, the MCP tools, the Velip portal and FTP. Hours are clock hours in server time (14:00–14:59).

| Limit | Default | Result |
| --- | --- | --- |
| Destination lists being generated at the same time | 2. A further list waits up to 2 minutes for a free slot; up to 3 lists can wait at once, and the next one is refused right away | HTTP 429, code `429`, with `Retry-After`. |
| Destination lists per hour ([`CreateDestinationBase`](destinations/CreateDestinationBase.md) and the inline list of [`CreateCampaign`](campaigns/CreateCampaign.md)) | 1,000 | HTTP 429, code `429`, with `Retry-After` up to the next hour. |
| Campaigns per hour ([`CreateCampaign`](campaigns/CreateCampaign.md), clone included) | 600 | HTTP 429, code `429`, with `Retry-After` up to the next hour. |
| Destination records per day | 1,000,000 | HTTP 429, code `429`, with `Retry-After` up to midnight. |
| Records in one list | 200,000 | HTTP 400, code `276`. Split the list. |

Nothing is created when a request is refused. When `CreateCampaign` carries a list and the campaign limit is reached, the list is not generated either. New accounts start with lower limits. If your operation needs higher limits, contact support.

## Recommendations

- Send destination lists one at a time per account, and reuse a list (`cdlc_id`) for several campaigns instead of uploading it again.
- For high-volume integrations, batch sends through a queue and respect the duplicate-suppression window — repeated retries amplify the brute-force counters.
- Enable the IP allowlist (`cd_ip`) so leaked tokens cannot be used from foreign hosts; a deploy from a server whose IP is not on the list is refused (`105` with a token, `140` with HTTP Basic), and those refusals count toward the brute-force limits above, so add the new egress IP before switching servers.
- When integrating from a fleet of servers, route requests from a stable egress IP (or a small allowlisted set) to make rate-limit accounting predictable.
