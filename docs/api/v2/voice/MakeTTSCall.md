# Place voice call (TTS)

*Outbound voice call with TTS, IVR/DTMF, transfer, and recording.*


**Endpoint:** `POST https://<base>/api/v2/MakeTTSCall.php`

Places a single outbound voice call through the Velip telephony stack. The call can carry recorded audio files, dynamic TTS content with placeholders (`<NOME>`, `<EXTRA1>`–`<EXTRA4>`, `<COD_CLI>`), DTMF/IVR navigation, transfer to a contact-center queue (PA), and optional recording.

This is the most flexible endpoint of the Velip API; many parameters are advanced and only relevant for specific call types. The minimal viable call requires `tsid`, `dest`, and either `text` (for TTS) or `content` (for a recorded audio id).

## Authentication

Token authentication required. See [Authentication](../authentication.md).

## Core parameters

#### `tsid` — type: *string* — **required**

Token for the account.


#### `dest` — type: *string* — **required**

Destination phone number. With `setbrasil=1` (default) accepts national formats; otherwise pass full E.164 (without `+`).

It can also be the `sipname` of a WebRTC softphone of your account, returned by [`GetWebRTC`](GetWebRTC.md) (`VW…`): Velip first rings the agent's browser and then dials `dest2` (use `type=3`). See the [WebRTC softphone integration guide](webrtc-softphone.md). A softphone of another account is rejected with `203`.


#### `text` — type: *string*

TTS text spoken to the callee. One of `text`, `text1..text11`, `content`, or any of the placeholders (`nome`, `extra1..4`, `cod_cli`) must be present.


#### `content` — type: *string*

Audio file id from [`GetAudiosList`](../audio-files/GetAudiosList.md). Multiple slots available: `content1..content15`, plus `contentno`, `contentend`, `contentfail`, `contentdtmf`.

Every audio parameter must reference an audio of your account (audios shared by Velip, such as silences, and audios of accounts in the same corporate group are also accepted). Otherwise the call is rejected with code `205`.


#### `voice` — type: *string*

TTS voice: exactly the `cdwv_short` returned by [`GetTTSVoices`](GetTTSVoices.md) (e.g. `Google|pt-BR-Wavenet-A`, `MS|pt-BR-FranciscaNeural`, `Polly|Camila|neural`, `fad`). When the call has text (`text`, `text1`…`text11` or `textfail`), a voice outside the account's list is rejected with code `209` and the call is not placed; letter case is not significant. Without text, `voice` is not used (audios with `nome`/`extra*` keep the voice they were created with). When omitted, the default voice is used. ElevenLabs is **not** allowed in this endpoint.


#### `encoding` — type: *string*

Encoding of the text payload. One of `UTF-8`, `2UTF-8` (double-encoded), `ASCII`. Defaults to `ISO-8859-1` for form requests; `UTF-8` for JSON.


#### `setbrasil` — type: *integer* — default: `1`

When `1`, normalizes Brazilian numbers; when `0`, sends as-is (international).


#### `callerid` — type: *string*

Caller id to present on the call. Honored only when the account has a fixed caller id (which always takes precedence over this parameter) or its own termination routes. For any other account the value is ignored: the call is still placed with the default caller id of the route, and the response carries `return.warning` = `callerid ignored: not allowed for this account`.


#### `ctid` — type: *string*

Customer-side correlation id, up to **80 characters** (a UUID or a SHA-1 hex digest fits). A longer value is refused with `207` and no call is placed. It is stored with the call, returned by `GetCallStatus` and sent back in the `rurl` callback. Can be enforced unique per call when `cdcs_uni_ctid=1`.


#### `cpid` — type: *string*

Optional campaign id, used to group analytics for many calls.


#### `httpdup` — type: *integer* — default: `10`

Duplicate-suppression window (seconds, 1–600). A new request to the same `dest` within the window is refused with code `244`, **even when the text or the audio is different**: only the account and the number are compared, not the content. Pass `0` to disable.

To send more than one message to the same number, put them in a single call or wait until the window ends. An immediate retry after a `244` is refused again; the refused request does not extend the window. With `httpdup=0` the calls may go out at the same time, and the second one may find the line busy.

A request rejected by validation before becoming a call (codes such as `201`, `203`, `204`, `205`, `208`, `209`, `210`) does not count, so the corrected request can be sent again right away. A request refused with `220` or `250` does count.


## TTS placeholders

When the spoken script contains placeholders, pass them as separate parameters. The system substitutes them at audio-generation time:

| Placeholder | Parameter |
| --- | --- |
| `<NOME>` / `<NAME>` | `nome` |
| `<EXTRA1>` | `extra1` |
| `<EXTRA2>` | `extra2` |
| `<EXTRA3>` | `extra3` |
| `<EXTRA4>` | `extra4` |
| `<COD_CLI>` / `<CODCLI>` | `cod_cli` |

Example: `text=Hello <NOME>, your code is <COD_CLI>` with `nome=John&cod_cli=4321`.

## Call modes (`type`)

Choose how the call is conducted with the `type` parameter:

| `type` | Behaviour |
| --- | --- |
| `0` (default) | Plays the audio/TTS to the callee and hangs up. |
| `2` | Plays the audio/TTS, waits for the confirmation digit (`dtmfconf`) and then transfers to `dest2`. |
| `3` | Transfers to `dest2` as soon as the callee answers, with no DTMF prompt. |
| `6` | Confirmation: plays a question, waits for one key and plays a closing audio. See [Confirmation call](#confirmation-call-type6). |
| `22` | Plays content and records the response (use `rec=<seconds>`). |
| `100` | Call conducted by a conversational agent with ASR/NLU (`dtmfini=<ccba_id>` is required). |

### Summary: `type` × `dtmfconf`

`type=2` and `type=3` are the same transfer mode with or without a confirmation key. Always send them as one of these two pairs:

| What you want | Send | What happens |
| --- | --- | --- |
| Transfer after a key press | `type=2` + `dtmfconf=<digit>` | Plays the audio/TTS and waits for the digit. Pressed: transfers to `dest2`. Not pressed: no transfer, plays `contentno` if set. |
| Direct transfer | `type=3`, no `dtmfconf` | Transfers to `dest2` as soon as the callee answers, with no DTMF prompt. |

If the pair is mismatched, `dtmfconf` wins: `type=3` with a digit runs as `type=2`, and `type=2` without a digit (or with `NO`) runs as `type=3`.

In `type=100` the parameter has a different meaning:

| `type` | `dtmfconf` | What happens |
| --- | --- | --- |
| `100` | empty | The agent listens to the callee (speech recognition on). |
| `100` | `1` | Key-press answers for the whole call: speech recognition off, each turn waits for `dtime`. |

### Confirmation call (`type=6`)

The call plays a question, waits for one key and ends with an audio chosen by the answer.

| Parameter | Role in `type=6` |
| --- | --- |
| `content` or `text` | The question. |
| `dtmfini` | Keys accepted as an answer: digits `0`–`9` separated by `\|` (for example `1\|2`). The request is not rejected without it, but then no key is accepted. Do not send `NO`: the question is skipped and the call goes straight to `content4`. |
| `content4` | Audio played after an accepted key. The call then ends. |
| `content8` | Audio played when no key is pressed. The call then waits for a key one more time. |
| `contentno` | Audio played before hanging up when no key is pressed at all. |
| `contentfail` | Audio played before hanging up when the callee presses the refusal key or a key that is not accepted. |
| `dtmf2` | Send `NO`, or `NO\|<digit>` to define a refusal key (for example `NO\|9`). The refusal key is checked before `dtmfini`, so it must not be one of the accepted keys. If `dtmf2` is omitted, after a key that is not accepted the call stays silent for up to `dtime` seconds waiting for another key before playing `contentfail`. |
| `dtmf` | Leave it empty or send `NO` (uppercase). Any other value turns on a typed-value validation step that only works in campaigns ([`CreateCampaign`](../campaigns/CreateCampaign.md), `cp_type=6`): in a single call it always fails, `content4` is not played and `resp_1` comes back as `#`. |
| `dtime` | Seconds to wait for the key. Default `7`. |
| `nans`, `dtmf4` | Optional repetition: `dtmf4` is a key that replays the question and `nans` is how many repetitions are allowed. With `nans`, a key that is not accepted also makes the call play `content2` and wait again before `contentfail`. Leave both out for a call that ends on the first answer. |

What happens for each answer, with `dtmf2` starting with `NO` and without `nans`:

| Callee | Call |
| --- | --- |
| Presses a key listed in `dtmfini` | Plays `content4` and hangs up. |
| Presses the refusal key | Plays `contentfail`, if set, and hangs up. |
| Presses another key | Plays `contentfail`, if set, and hangs up. |
| Presses nothing | If `content8` is set, plays it and waits once more: accepted and refusal keys work as in the first wait, and any other key ends the call with `contentfail`. Without `content8`, or with no key again, plays `contentno`, if set, and hangs up. |

`resp_1`, returned by [`GetCallStatus`](GetCallStatus.md), holds the key the callee pressed: an accepted key, the refusal key or, in the first wait, any other key. It is empty when no key was pressed. Compare it with your accepted keys to know whether the callee confirmed.

The key can be pressed while the question is still playing.

## DTMF / IVR

Specify the digits to capture and the action per digit:

#### `ndig` — type: *integer*

Number of digits expected in the response.


#### `dtime` — type: *integer*

Seconds to wait for digits.


#### `dtmfconf` — type: *string*

Confirmation digit. Its effect depends on the call mode:

- **`type=2` / `type=3`** — the digit the callee must press to be transferred to `dest2`. Sending it makes the call run as `type=2`; leaving it empty (or sending `NO`) makes it run as `type=3`, which transfers on answer without a prompt. When the digit is not pressed, the call is not transferred and `contentno` is played, if set.
- **`type=100`** — `dtmfconf=1` switches the **whole call** to key-press answers: speech recognition stays off from the first turn to the last, and each turn waits for the digit timeout (`dtime`). Do not send it for agents that are expected to listen to the callee.


#### `dtmfini` — type: *string*

Initial DTMF mapping. For `type=100`, this is the `ccba_id` of the agent to bridge to. For `type=6`, the keys accepted as an answer, separated by `|`.


#### `dtmf, dtmf2..dtmf11` — type: *string*

Per-digit destinations. Each maps a key press to a follow-up content/text or to a transfer.


## Transfer to PA / second leg

#### `dest2` — type: *string*

Number (or routed target) of the second leg. Special prefixes bypass national normalization and select the leg technology:

| Prefix | Second leg |
| --- | --- |
| *(digits)* | Telephone number (PSTN). Prefixes `0800`, `300`, `400`, `103` bypass normalization. |
| `RT<ccba_id>` | **FastVoice AI agent** — bridges the answered call to the realtime agent (`cc_bot_agent`) identified by `ccba_id`. See [FastVoice AI agent](#fastvoice-ai-agent). |
| `WA<number>` | WhatsApp Calling second leg. |
| `FI<queue_id>` | Contact-center PA queue. |
| `VW…` | WebRTC softphone of your account (`sipname` from [`GetWebRTC`](GetWebRTC.md)). A softphone of another account is rejected with `203`. |


#### `fifo` — type: *integer*

When set, queues the transfer in a FIFO until a PA is available.


#### `fifolim` — type: *integer*

Maximum seconds to hold the call in the FIFO before giving up.


#### `senddtmf` — type: *string*

Digits to send after the second leg answers (for IVR-to-IVR bridging).


#### `senddtmftime` — type: *integer*

Seconds to wait after answering the second leg before sending `senddtmf`.


## FastVoice AI agent

Set `dest2=RT<ccba_id>` to have an autonomous **FastVoice** agent answer the second leg. When the callee picks up, the call is bridged to the agent (OpenAI Realtime or Gemini Live over SIP) resolved from `cc_bot_agent.ccba_project_id`, and the AI conducts the conversation end-to-end.

- Use it with `type=3` (bridge on answer, no DTMF prompt, `dtmfconf` empty), `type=2` (bridge after the `dtmfconf` digit), or `type=100` (ASR/NLU).
- `<ccba_id>` is the numeric id of an **active** agent owned by the account (shown as `RT<id>` in the FastVoice panel). If the agent is missing, inactive, or belongs to another account, the AI leg does not open (logged as `RT_AGENT_NOT_FOUND`) and the call proceeds without it.
- Combine with `rec`/`startrec` to record the whole conversation and `timelimit` to cap its duration.


## Recording

#### `rec` — type: *integer*

Turns recording on. In calls with a second leg (`type=2` / `type=3`, including a WebRTC softphone as `dest`), any value turns on the recording of the call and the number does not limit its length: it records until the call ends. In the other types it is the maximum seconds of recording. `mrec` is the legacy form.


#### `startrec` — type: *string*

Where the recording starts in calls with a second leg (use with `rec`):

| Value | Recording starts |
| --- | --- |
| `ini` or empty | When the first leg (`dest`) answers. Includes the `content` audio and the ringing of `dest2`. |
| `pa` | When the second leg (`dest2`) answers. |
| `conf` | When the second leg is joined to the conversation, after its opening audio. |


## Scheduling and retries

#### `repeat` — type: *string*

Format `tries|interval_min|until|YYYY-MM-DD HH:MM`. Example `3|30|22:00|2026-05-10 09:00` — first call at 09:00 on 2026-05-10, then up to 2 retries every 30 minutes until 22:00.


#### `priority` — type: *integer*

Routing priority. `-20` = generate audio synchronously and dial as soon as ready; `-1` = dial immediately, ignoring queue priority.


#### `block` — type: *string*

Schedule a "do not dial before" timestamp.


#### `ringtime` — type: *integer*

Maximum ring duration in seconds.


#### `timelimit` — type: *integer*

Maximum conversation time in seconds. In calls with a second leg (`type=2` / `type=3`) it counts from the moment `dest2` answers and applies to both legs; before that, the platform waits about 30 seconds for `dest2` to answer. When omitted (or `0`), 900 seconds (15 minutes). There is no upper limit.


## SMS follow-up after the call

The endpoint can trigger an SMS based on the call outcome:

#### `sms_action` — type: *string*

One of `ok`, `nae`, `oknae`, `dtmf1`. Decides which call outcomes trigger the SMS.


#### `sms_text` — type: *string*

Body for the follow-up SMS (max 160 chars). Accents are stripped.


#### `sms_dtmf` — type: *string*

When `sms_action=dtmf1`, the digit that triggers the SMS.


## Other parameters

#### `free` — type: *integer*

When `1`, releases the call from the Procon (do-not-call) blocklist. Defaults to the account's list policy (`livre_1`/`livre_0`) when omitted.


#### `amd` — type: *string*

Audio id used as Answering-Machine Detection prompt.


#### `moh` — type: *integer*

Music-on-hold mode: `1` = dial tone, `2` = default music, `3` = silence.


#### `rurl` — type: *string*

URL-encoded callback URL for status updates (overrides the per-account default). It must be a complete URL (with scheme) pointing to a public address: an invalid URL or an internal address is rejected with code `208` and the call is not placed. Requests to this URL come from `35.232.103.91` or `35.184.30.236`; if your endpoint filters by IP, allow both (see [Webhook delivery](GetCallStatus.md#webhook-delivery)).

In calls with a second leg, the end-of-call callback carries one set of fields per leg:

| Field | Meaning |
| --- | --- |
| `cd_time_sec` | First leg (`dest`): seconds from its answer to the end of the call. Includes the time `dest2` was ringing. |
| `cd_time_sec2` | Second leg (`dest2`): seconds from its answer to the end of the call. |
| `cd_called_status` / `cd_called_status2` | `OK` when that leg answered. |
| `cd_price` | Rate of the first leg. |
| `cd_value` | Total charged: first leg + second leg. With a WebRTC softphone as `dest`, the first leg (VoIP) has zero rate, so `cd_value` is the cost of the call to `dest2`. |

##### Callbacks of a call

The API response confirms that the call was **accepted**, not that it was answered. The result of the call (`cd_called_status`) comes in the end-of-call callback. Without a callback, query it with [`GetCallStatus`](GetCallStatus.md), where the field is `cd_status`. The former `answer` parameter was removed on 2027-01-01: it is ignored if sent.

A call can notify two addresses, and setting both does not conflict:

| Callback | Where it goes | When |
| --- | --- | --- |
| End of call | The call's `rurl` when sent; otherwise the account's **Return URL** (panel, webhook settings). Never both. | Once per call, when it ends, with the full result (including `ctid`). Uses the account's HTTP method, data format, authentication and headers. |
| During the call | The account's **Answered URL**, when set, whether or not `rurl` was sent. | On events of the call: `callstart` (destination answered), `recstart` / `recend` (recording) and `digit` (key pressed). Fields `cd_id` (with the table prefix, e.g. `u_76178479`; the number after `_` is the `cd_id` of the end-of-call callback), `ctid`, `event` and `audiourl`. With `POST`, the body follows the **Answered URL format** option in the panel: *Same as data format* (JSON, XML, or form for VAR), *JSON*, or *Form* (`multipart/form-data`). With `GET`, the fields go in the query string. Sent with the account's authentication (user and password) and extra headers, like the end-of-call callback. |

With `repeat`, each attempt is a call of its own: it gets a new `cd_id`, keeps the same `ctid`, and sends its own end-of-call callback (also for attempts not answered).

A delivery counts as received when your endpoint answers with any HTTP `2xx` status within 3 seconds (2 seconds to connect). Redirects are followed only on the same host. By default there is one attempt per callback. The **Webhook returns** report in the panel lists the deliveries that took more than 2 seconds or were refused; to list every delivery of the account, ask support to turn on full logging.


#### `numlim` — type: *integer*

When set together with `cpid`, blocks repeated dialing of the same number more than `numlim` times.


#### `audiolim` — type: *integer*

Same as `numlim`, but for the same number AND the same audio.


#### `bkddd` — type: *integer*

Applies the calling-time window of the destination's area code (time of day, Saturday, weekend and holidays):

| Value | Outside the window |
| --- | --- |
| `1` | The call is refused: `230 block ddd time`, `cd_id` `0`, nothing is recorded. |
| `2` | The call is not placed either, but the attempt is recorded in the call history with status `SK` (skipped) and the response (`230`) carries its `cd_id`. There is no automatic retry. |

The window is checked on `dest`. When `dest` is a WebRTC softphone (`VW…`), it is checked on `dest2` (for `WA<number>`, on the number).


#### `tfix` — type: *string*

Forces a specific termination route (only when authorized for the account). Multiple routes separated by `|`, e.g., `0|100`.

When the account is restricted to its own termination routes, only those routes are honored: routes outside the account's list are dropped, and if none is left (including `0`) the call goes through the account's routes. In that case the response carries `return.warning` = `tfix limited to the terminations enabled for this account`. When omitted, the call uses the account's routes.


## Request example
```bash curl (simple TTS)
curl -X POST 'https://<base>/api/v2/MakeTTSCall.php' \
  -H 'Content-Type: application/json' \
  -d '{
    "tsid": "YOUR_TSID",
    "dest": "5511999999999",
    "text": "Hello <NOME>, your appointment is confirmed.",
    "nome": "John",
    "voice": "Google|pt-BR-Wavenet-A",
    "encoding": "UTF-8"
  }'
```

```bash curl (DTMF + transfer)
curl -X POST 'https://<base>/api/v2/MakeTTSCall.php' \
  -H 'Content-Type: application/json' \
  -d '{
    "tsid": "YOUR_TSID",
    "dest": "5511999999999",
    "text": "Press 1 to talk to an agent, 2 to hang up.",
    "type": 2,
    "ndig": 1,
    "dtime": 10,
    "dtmfconf": "1",
    "dest2": "08001234567",
    "fifo": 60
  }'
```

```bash curl (confirmation)
# Plays the question tf12345 and waits for 1 or 2; then plays tf12346 and hangs up.
curl -X POST 'https://<base>/api/v2/MakeTTSCall.php' \
  -H 'Content-Type: application/json' \
  -d '{
    "tsid": "YOUR_TSID",
    "dest": "5511999999999",
    "type": "6",
    "content": "tf12345",
    "dtmfini": "1|2",
    "content4": "tf12346",
    "dtmf": "NO",
    "dtmf2": "NO"
  }'
```

```bash curl (agent bridge)
curl -X POST 'https://<base>/api/v2/MakeTTSCall.php' \
  -H 'Content-Type: application/json' \
  -d '{
    "tsid": "YOUR_TSID",
    "dest": "5511999999999",
    "type": 100,
    "dtmfini": "42",
    "rec": 1800,
    "startrec": "ini"
  }'
```

```bash curl (call answered by a FastVoice AI agent)
# Places the call; when the callee answers, the second leg is bridged to the
# FastVoice agent RT473 (dest2), which handles the conversation autonomously.
# The whole call is recorded from the start (rec/startrec) and capped at 300s.
curl -X POST 'https://<base>/api/v2/MakeTTSCall.php' \
  -H 'Content-Type: application/json' \
  -d '{
    "tsid": "YOUR_TSID",
    "type": "3",
    "priority": "-1",
    "content": "tf785432937",
    "content1": "",
    "content2": "",
    "contentfail": "",
    "rec": "300",
    "startrec": "ini",
    "timelimit": "300",
    "free": "1",
    "moh": "0",
    "dest": "5516997998564",
    "dest2": "RT473"
  }'
```
## Response
```json 200 OK
{
  "return": {
    "status": "OK",
    "status_code": "0",
    "cd_id": "abc_1234567"
  }
}
```

```json 400 Validation
{
  "return": {
    "status": "number invalid",
    "status_code": "203",
    "cd_id": "0"
  }
}
```
- **`return.status`** (*string*) — `OK` on success; otherwise the failure message.


- **`return.status_code`** (*string*) — `0` on success; otherwise the numeric error code.


- **`return.cd_id`** (*string*) — Internal call id, prefixed with the customer database alias (`<cdcs_db>_<cd_id>`). Use it with [`GetCallStatus`](GetCallStatus.md) to query progress.


- **`return.warning`** (*string*, optional) - Present when a parameter was ignored or limited. It tells how the request was read, so it also comes when the request fails afterwards (for example, `244` http duplicity). Currently: `callerid ignored: not allowed for this account` (see `callerid`) and `tfix limited to the terminations enabled for this account` (see `tfix`). When both apply, they come together, separated by `; `.


## Error codes

In addition to the [global authentication codes](../errors.md), `MakeTTSCall` may return:

| Code | `status` | Cause |
| --- | --- | --- |
| `201` | `No text` | No `text*`, `content`, `nome`, or `extra*` provided. |
| `203` | `number invalid` | `dest` could not be normalized, or `dest` / `dest2` is a WebRTC softphone (`VW…`) that is not of your account. |
| `204` | `Invalid content` / `Invalid content1` … | Call without `text*` and a `content`, `content1..content5` or `contentfail` that is not an audio id (letters and digits only, e.g. `tf785432937`). |
| `205` | `Content not found` | An audio parameter references an audio that does not exist or does not belong to the account. In a call without `text*`, `content`, `content1..content5` and `contentfail` must exist; any audio parameter (`content`, `content1..content15`, `contentno`, `contentend`, `contentfail`, `contentdtmf`, `amd`) pointing to another account's audio is rejected. Audios shared by Velip (e.g. silences) and by accounts of the same corporate group are allowed. |
| `207` | `Invalid ctid: max 80 characters` | `ctid` longer than 80 characters (bytes). |
| `208` | `Invalid rurl: …` | `rurl` is not a valid URL or points to an internal address. |
| `209` | `Voice not found` | The call has text and `voice` is not one of the voices returned by [`GetTTSVoices`](GetTTSVoices.md) for the account. The call is not placed. |
| `210` | `TTS … not permitted in MakeTTSCall` | Voice provider not allowed for this endpoint (e.g., ElevenLabs). |
| `220` | `DP` | Duplicate `ctid` for the customer (when `cdcs_uni_ctid=1`). |
| `230` | `block ddd time` | Outside the calling-time window of the destination's area code (see `bkddd`). With `bkddd=2` the response carries the `cd_id` of the attempt recorded as `SK`. |
| `244` | `http duplicity` | There was another request to the same `dest` within the `httpdup` window. The content is not compared: a different message to the same number is also refused. |
| `250` | *(varies)* | The call was refused or failed when it was about to be placed. This code covers different situations: read `status`. See [Code 250](#code-250). |
| `260` | `error audio file` | Audio queue insertion failed. |
| `290` | `Inform agent ID` / `Agent is not valid` | `type=100` requires `dtmfini=<ccba_id>` valid for the account. |
| `301` | `Sms no action` | SMS follow-up requested without `sms_action`. |
| `302` | `Sms no text` | SMS follow-up requested without `sms_text`. |
| `304` | `Invalid sms_action` | `sms_action` is not in `[ok, nae, oknae, dtmf1]`. |
| `305` | `Sms text 160 characters` | `sms_text` longer than 160 characters. |
| `500` | `internal error` | The voice list could not be read (temporary failure). The call is not placed; repeat the request. |

### When to repeat a request

Every refusal above comes with HTTP 400, so the HTTP status alone does not tell whether repeating helps. Use `status_code`:

| Code | What to do |
| --- | --- |
| `201`–`210`, `290`, `301`–`305` | Fix the request first. The same request will be refused again. |
| `220` | Do not repeat: this `ctid` was already used. |
| `230` | Send it again when the calling-time window opens. |
| `244` | Wait until the `httpdup` window ends (10 seconds by default). |
| `250` | Depends on `status`: see the table below. |
| `260`, `500` | Temporary failure. Repeat after a minute. |

### Code 250

| `status` | Meaning | Repeat? |
| --- | --- | --- |
| `BK_PROCON` | The number is on the Procon do-not-call list. | **No.** Remove the number from your queue. |
| `BK_CLI` | The number is on the block list of your account. | **No**, while it is on the list. |
| `No credit …` | The account, or its reseller, has no balance. No call goes out until credit is added. | **No.** Add credit first. |
| `CA` | The limit of calls to the same number was reached (`numlim` or `audiolim`). | **No.** |
| `Account under review: …` | New account under review: it can only call the mobile number of the person who opened it. | **No**, until the account is released. |
| `no destination 2` / `error destination 2` | `type=2` or `type=3` without a valid `dest2`. | **No.** Fix `dest2`. |
| `No Channel Free …` | No line is available for this destination right now. | **Yes**, after a minute or more. |
| `Erro Timeout` | The confirmation did not arrive in time. **The call may have been placed.** | **Check first:** look for the call by `ctid` with [`GetCallStatus`](GetCallStatus.md). Repeating without checking can call the person twice. |
| Any other text | Failure while placing the call. | Check by `ctid`, as above, and repeat once. If it goes on, contact support. |

Trim `status` and compare only its beginning: some messages start with a space or carry extra details at the end. Always send a unique `ctid` in each request, because these responses come with `cd_id` equal to `0`.

## Notes

- The `cd_id` returned has the form `<cdcs_db>_<numericId>`. Pass it as-is to [`GetCallStatus`](GetCallStatus.md).
- Audio files referenced by `content*` must already exist (`cd_wav`) and belong to the account (code `205` otherwise). Your own audio files auto-renew their expiration when used; assets unused for 180 days may be purged from storage.
- For dynamic TTS, set `priority=-20` to generate audio synchronously before dialing — useful when the call must go out immediately.
- ElevenLabs voices are blocked at this endpoint due to provider TOS. Use Google or Polly voices for `MakeTTSCall`.
