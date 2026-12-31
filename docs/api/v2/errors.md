# Error codes

*Numeric codes returned in the response status_code field.*

The Velip Public API v2 returns a numeric `status_code` in the JSON body and an HTTP status code that signals the broad category. Use the table below to interpret them.

## Response shape

Every error response carries:

```json
{
  "return": {
    "status": "<short message>",
    "status_code": "<numeric code>",
    "cd_id": "0"
  }
}
```

Successful responses use `status: "OK"` and `status_code: "0"`.

## HTTP status mapping

| HTTP | When |
| --- | --- |
| `200` | Operation succeeded. |
| `400` | Business or validation error. The numeric `status_code` is the source of truth. A provider's temporary rate limit also returns `400`: on `MakeWhatsapp`, Meta's `130429` and `131056` carry `return.retry_after` (seconds). |
| `429` | Rate limit exceeded. `GetCallStatus`: 200 list requests per client per hour, plus a daily cap on point lookups by `cd_id`/`ctid`; `status_code` is `429` and a `Retry-After` header (seconds) is sent. [`GetMessageStatus`](messages/GetMessageStatus.md), [`GetMessageCampaignsList`](messages/GetMessageCampaignsList.md) and [`GetChannelSummary`](messages/GetChannelSummary.md) work the same way (see [Rate limits](rate-limits.md)). Credit purchase: see [`CreatePixCharge`](credit/CreatePixCharge.md) (`240`–`242`) and [`GetChargeStatus`](credit/GetChargeStatus.md) (`210`). Destination lists and campaigns: [`CreateDestinationBase`](destinations/CreateDestinationBase.md) and [`CreateCampaign`](campaigns/CreateCampaign.md) answer `429` with `Retry-After` over the account's creation limits (see [Rate limits](rate-limits.md#6-destination-lists-and-campaigns)). |
| `401` | Authentication / authorization error (codes `100`–`199`). |
| `403`, `404`, `409`, `422`, `500`, `502`, `503` | Used by the credit purchase endpoints ([`CreatePixCharge`](credit/CreatePixCharge.md), [`GetChargeStatus`](credit/GetChargeStatus.md)): account not allowed to buy, charge not found, `reference` conflict, registration incomplete, and payment provider failures. Each page lists the codes. |

## Authentication and access control (1xx)

| Code | `status` | Cause |
| --- | --- | --- |
| `100` | `fail authentication` | Authentication routine did not return a usable account context. Check `tsid`, `sid`, or HTTP Basic. |
| `102` | `SID not found` | The `sid`/`tsid` is unknown or has expired. Excessive `102`s trigger the anti-probe blacklist. |
| `105` | `IP not authorized: <ip>` | The token's account has an IP allowlist and the request comes from an IP that is not on it. With HTTP Basic the same case answers `140`. |
| `110` | `account inactive` | The customer account is disabled, or it is under review (message `Account under review. Contact support.`). In both cases every credential of the account is refused until support re-enables it: a token or the MCP connector gets `110`; HTTP Basic gets `140`. |
| `114` | `Token not allowed for REST API` | The token was created for the MCP Server (manual MCP token or OAuth connector) and is only accepted through it. Use a regular API token for direct REST calls. |
| `123` | `permission denied` | The token has insufficient permissions for this endpoint. |
| `130` | `no user/pass` | Required `username`/`password` not sent on a Basic-only flow. |
| `131` | `IP trials exceeded` | More than 20 attempts in 10 minutes from this IP — temporary block. |
| `132` | `user trials exceeded` | More than 5 attempts in 10 minutes for this user — temporary block. |
| `140` | `invalid user/pass` | Incorrect credentials, or username and password are not accepted for this account (inactive account or user, account under review, API disabled, HTTP Basic not enabled, or a request from an IP that is not on the account's IP allowlist). The answer is the same in every case and does not say whether the password was right. Every `140` counts toward the [brute-force limits](rate-limits.md), so stop retrying instead of calling in a loop. |
| `142` | `API not active` | API access is not enabled for this account. Contact support. |
| `143` | `username/password disabled` | Username and password (HTTP Basic) are not accepted: by `GetUserID` already, and by every endpoint from 2027-03-30. Use an API token. |
| `198` | `tokens blockeds` | The customer flag `cdcs_tokens_blockeds` is set — all tokens are disabled. |
| `199` | `IP blocked` | IP is on the permanent blacklist (`cd_ip_blacklist`). |

## Validation (2xx, 3xx)

These come from individual endpoints. The exact set of codes varies — see each endpoint page for the codes it can produce. The most common ones:

| Code | `status` | Cause |
| --- | --- | --- |
| `201` | `No text` | Voice / TTS call without any text/content provided. |
| `203` | `number invalid` | Destination number could not be normalized. |
| `209` | `Voice not found` / `template_not_found` | TTS endpoints (`MakeTTSCall`, `CreateCampaign`, `CreateAudioFile`): `voice` is not one of the voices returned by `GetTTSVoices` for the account. In `SendEmailOAuth` the same code means the e-mail template was not found. |
| `210` | `TTS provider not permitted` | The selected voice maps to a provider blocked for this operation. |
| `220` | `No sms account` / `Duplicate ctid` | Account not provisioned for the channel, or duplicate `ctid` when uniqueness is enforced. |
| `230` | `No dest` / `block ddd time` | Destination missing, or a regional/holiday block was hit. |
| `231` | `No wa provider` | WhatsApp line lacks an active provider. |
| `232` | `No app name` | WhatsApp line lacks the `v8l_wa_app_name`. |
| `233` | `No key wa` | WhatsApp line lacks the API key. |
| `235` | `No text` / `No from wa number` | Empty SMS text, or WhatsApp line without a sending number. |
| `236` | `No app_id` | WhatsApp call without `app_id` or `v8l_id`. |
| `238` | `Text >160 ch` | SMS text exceeded 160 characters and `cuttext` was not set. |
| `240` | `Mobile is not valid` | Phone number failed the Brazilian mobile-format check (`setbrasil=1`). |
| `244` | `http duplicidade` / `http duplicity` | A request with the same destination was sent within the `httpdup` window. |
| `245` | `night limit` | The customer's nightly SMS cap (22:00–06:00) was reached. |
| `250` | `no credit` / `error sending` | Customer balance insufficient, or the upstream provider returned a hard error. In `MakeTTSCall` it also covers other refusals, such as `BK_PROCON` (do-not-call list): see [Code 250](voice/MakeTTSCall.md#code-250). |
| `255` | `no sms tarif` | No SMS tariff configured for the destination. |
| `260` | `number blocked by list` / `error audio file` | Destination is on the customer block list, or audio file insertion failed. |
| `270` | `Blocked text` | SMS content was rejected by the Velip text filter (bank-name impersonation). |
| `290` | `Inform agent ID` / `Agent is not valid` | Required for `type=100` (agent-bound) calls. |
| `300` | `error sms provider` | Upstream SMS provider returned a non-OK response. |
| `301` | `Sms no action` | `MakeTTSCall` requested SMS follow-up without `sms_action`. |
| `302` | `Sms no text` | `MakeTTSCall` requested SMS follow-up without `sms_text`. |
| `304` | `Invalid sms_action` | `sms_action` is not one of `ok`, `nae`, `oknae`, `dtmf1`. |
| `305` | `Sms text 160 characters` | SMS follow-up text longer than 160 characters. |
| `460`–`466` | `Invalid channel ...`, `Invalid date ...`, `Period too long ...` | Message status and report endpoints ([`GetMessageStatus`](messages/GetMessageStatus.md), [`GetMessageCampaignsList`](messages/GetMessageCampaignsList.md), [`GetChannelSummary`](messages/GetChannelSummary.md)): invalid channel (`460`), date (`461`), period too long (`462`), dates inverted (`463`), status (`464`), id (`465`) or recipient (`466`). |
| `500` | `internal error` | Temporary failure on the Velip side (for example, the database could not be read). Nothing was created; repeat the same request later. |

> **Note**
> Each endpoint page lists only the codes it can return, with the precise message for that path. Use this page as the cross-cutting reference.


## Provider-side codes (`status` field)

Some channel responses pass through the upstream provider's error message in `status` instead of remapping it. Examples:

- WhatsApp Gupshup: `1010`, `submitted`, `enqueued`, etc.
- SMS Wavy/Tww: `OK`, `NA`, `WR`.
- Matrix: HTTP body returned by the provider.

When `status_code` is `0` and `status` is non-OK, the call left Velip but failed downstream. Check the `cdls_id` / `cd_id` returned in the response and consult [`GetCallStatus`](voice/GetCallStatus.md) (for voice) or [`GetMessageStatus`](messages/GetMessageStatus.md) (for SMS, WhatsApp and e-mail).
