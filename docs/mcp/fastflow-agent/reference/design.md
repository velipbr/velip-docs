# Designing and testing a flow

<!-- {% raw %} -->

- [Silence and "not understood"](#silence-and-not-understood) · [Short answers](#short-answers) · [What the agent says](#what-the-agent-says) · [Tools](#tools) · [Sensitive data](#sensitive-data)
- [Testing](#testing) · [Reading the result](#reading-the-result) · [A/B tests](#ab-tests) · [Review checklist](#review-checklist)

## Silence and "not understood"

Give the person a second chance. There are two ways:

- **Point the handler to the page itself.** Enough when the page only speaks: the same question is said again, and the third time ends the call.
- **Point it to a second page**, with another, shorter sentence. Use it on the questions that decide the call, and always when the page has a tool, a counter or an event, which would run again:

```json
{
  "key": "confirm_person_again",
  "display_name": "Confirmar a pessoa, segunda vez",
  "instruction": "O agente perguntou pela segunda vez se fala com a pessoa procurada. \"Sim\" ou \"é\" quer dizer que é ela; só \"não\" quer dizer que não é.",
  "entry_fulfillment": [ { "type": "speak", "template": "Desculpe, não ouvi. É {{ contact.name }} quem fala?" } ],
  "listen": { "enabled": true, "timeout_ms": 6000 },
  "routes": [
    { "description": "A pessoa diz que é quem o agente procura",
      "examples": ["sim", "é", "sou eu", "isso", "pode falar", "é ele"], "target_page": "offer" },
    { "description": "Outra pessoa atendeu, ou o número está errado",
      "examples": ["não", "não sou eu", "é engano", "ela não está", "ele saiu", "número errado"], "target_page": "leave_message" }
  ],
  "event_handlers": [
    { "event": "sys.no_input", "target_page": "goodbye" },
    { "event": "sys.no_match", "target_page": "goodbye" }
  ]
}
```

- The counter goes from one page to the next and only returns to zero when an answer matches a route or fills a value. Silence on the first page and on its second page already makes two: the next one, wherever it is, ends in `sys.maximum_retries`.
- A route for "alô?", "oi?", "pode repetir?" that goes back to the question counts as an answer: it resets the counters and the question is said again. Without it, "alô?" is "not understood".
- The agent does not hear while it speaks. A person who answers in the middle of a long sentence is lost: keep the question at the end and the sentence short.

## Short answers

Write the examples as people speak on the phone, most common first. For a yes or no question in Portuguese, "sim", "é", "isso", "pode", "quero" and "não", "agora não", "não quero" are worth more than ten full sentences.

When two routes can receive the same word, the instruction decides: "só 'não' quer dizer que não é a pessoa; 'não posso falar agora' quer dizer que ela recusa a conversa".

Every page that asks something should know what to do with:

| The person | Usual path |
| --- | --- |
| says yes or no in one word | the routes |
| asks "who is it?", "what is it about?" | a page that answers and asks again |
| cannot talk now | offers another time or ends politely |
| is not the person | a message without any detail |
| asks for a human | transfer |
| says nothing, or something else | handlers of the page |

A call that nobody answers never reaches the flow. Voicemail sometimes does: a route for recorded messages ("deixe seu recado após o sinal") that hangs up avoids talking to a machine.

## What the agent says

- One idea per sentence, one question per page, the question at the end.
- Numbers: write what should be heard. `| currency` for money; `| last_digits:4` for part of a document. Percentages and large numbers sound better written in words by the tool that returns them.
- Do not announce the number of one option and then offer another: "up to 70% off" followed by an offer with 60% sounds like a broken promise.
- `\pause=300`, with a space on both sides, makes a pause of 300 ms.
- Read digits one by one, with pauses, and end that sentence with a full stop: a question mark can change how the last digit is heard.
- A sentence that never changes can be a recorded audio: `tuning_audio_create`, then `play_audio`.
- Listen before the campaign. How a voice says a name or a number only shows in a call.

## Tools

The person waits in silence while a tool runs. Announce it on a page before:

```json
{ "key": "one_moment", "display_name": "Um instante",
  "entry_fulfillment": [ { "type": "speak", "template": "Só um instante, vou consultar." } ],
  "play_and_continue": { "enabled": true, "seconds": 1 },
  "routes": [ { "target_page": "find_offer" } ] }
```
```json
{ "key": "find_offer", "display_name": "Consultar a oferta",
  "entry_fulfillment": [
    { "type": "call_tool", "tool": "find_offer", "arguments": { "document": "{{ contact.extra1 }}" },
      "save_result_as": "offer", "timeout_ms": 8000 } ],
  "routes": [
    { "condition": "params.offer.total > 0", "target_page": "offer" },
    { "target_page": "no_offer" } ],
  "event_handlers": [ { "event": "sys.fulfillment_error", "target_page": "try_later" } ] }
```

- Three endings, always: it found, it did not find, it failed.
- A system can answer "ok" with an error inside. Check the field you will use (`is_not_empty`, `> 0`), not only that the tool answered.
- Take ids and values for the next tool from the answer of the system, never from a text.
- A page that **creates** something is entered once. After it fails, do not try again by yourself: the first request may have worked. Go to a person or say that it will be confirmed.
- Save the option the person chose with `set_parameter` when they choose it, and use that value in the confirmation, in the tool and in `log_event`.

## Sensitive data

Until the person confirms who they are, say only who is calling, and not why. After that, protect the pages:

```json
{ "sensitive": true,
  "guard": { "condition": "params.identified == true", "target_page_on_fail": "goodbye" } }
```

and set `identified` in the route that confirms it: `{ "type": "set_parameter", "name": "identified", "value": true }`.

A message left with someone else has no company, debt, product or value in it.

## Testing

`tuning_flow_test` runs the engine of the calls with the AI model of the agent. It never calls the customer's systems: you give the answer of each tool.

1. **Page by page**, with `replies`: for each route, two or three short answers, plus silence (`"says": ""`), one question ("quem fala?") and one answer that fits nothing. Always send `expects`.
2. **What already worked.** Repeat the answers that were right before the change.
3. **Tools**, with `tool_results`: the good answer, the empty answer and `"fail"`.
4. **Whole calls**, with `conversation`: the good path, the refusal, the wrong person.

```json
{ "agent_id": 123, "change_id": 45,
  "contact": { "name": "Maria Teste", "extra1": "00000000000" },
  "tool_results": { "find_offer": { "total": 300, "options": [ { "id": 1, "value": 300 } ] } },
  "conversation": [
    { "says": "é", "expects": "offer" },
    { "says": "quero", "expects": "confirm" } ] }
```

Use invented people and numbers. Read `understood`, `confidence`, `ends_at` and `says_back`, not only `ok`: an answer can reach the right page by the wrong route.

What it does not test: speech recognition, the voice, the waiting times and the real answer of the systems. That needs a test call by a person, who should know that **a real call uses the real tools**: saying the last "yes" creates the agreement or the order.

## Reading the result

- `tuning_metrics` counts by call, by version and by period. Compare versions over the same days of the week and hours; a campaign with another list is another experiment.
- `ended_at` shows the pages where calls end. Many calls ending on a page that asks something: listen to that question first.
- `markers_missing` means that nobody defined that measure for the agent, not that it is zero. A person sets the markers in the panel.
- `may_be_chance: true`: do not choose a winner yet.
- Always write the sample next to the percentage: "18% (27 of 150 calls)".

## A/B tests

Test one thing at a time.

1. Split on a page without speech or listening, by something that is always the same for the same person, such as the last digit of the document:
   `set_parameter group_digit = {{ contact.extra1 | last_digits:1 }}`, then the condition `params.group_digit in ["0","1","2","3","4"]`. Check that the two groups have about the same size.
2. Mark each group with `log_event` in the route that divides: `test1_a_short`, `test1_b_long`.
3. Keep everything after the tested part equal for both.
4. Decide the main measure and how many calls before starting. With 15% on the main measure, seeing 20% takes about 900 calls per group; seeing 25%, about 250.
5. `tuning_metrics` with `group_events` counts the two groups.

## Review checklist

- [ ] Every page that listens has `sys.no_input` and `sys.no_match`, and the first time does not end the call.
- [ ] Every `instruction` says what the agent asked.
- [ ] One-word answers are among the first 6 examples.
- [ ] No page that creates something can be entered twice.
- [ ] Every tool has the three endings.
- [ ] Nothing sensitive before identification; `sensitive` and `guard` are set.
- [ ] Every ending has an `outcome`, and the events of the reports are still there.
- [ ] No sentence promises what the flow does not do.
- [ ] The answers that worked before still work on the last `rev`.

<!-- {% endraw %} -->
