# Flow format

<!-- {% raw %} -->

The format `tuning_flow_read` returns and `tuning_flow_edit` takes. Fields that are not listed here are refused.

- [Page](#page) · [Routes](#routes) · [Event handlers](#event-handlers) · [Collecting a value](#collecting-a-value) · [Keypad](#keypad)
- [Actions](#actions) · [Conditions](#conditions) · [Variables in texts](#variables-in-texts) · [Agent settings](#agent-settings) · [Limits](#limits) · [Validation errors](#common-validation-errors)

## Page

```json
{
  "key": "confirm_person",
  "display_name": "Confirmar a pessoa",
  "instruction": "O agente perguntou se fala com a pessoa procurada. Decida se é ela ou outra pessoa. Resposta curta vale: \"é\" ou \"sim\" quer dizer que é ela; só \"não\" quer dizer que não é.",
  "entry_fulfillment": [
    { "type": "speak", "template": "Olá! Eu falo com {{ contact.name }}?" }
  ],
  "listen": { "enabled": true, "timeout_ms": 6000 },
  "routes": [
    { "description": "A pessoa diz que é quem o agente procura",
      "examples": ["sim", "é", "sou eu", "isso", "pode falar", "é ele"],
      "target_page": "offer" },
    { "description": "Outra pessoa atendeu, ou o número está errado",
      "examples": ["não", "não sou eu", "é engano", "ela não está", "ele saiu", "número errado"],
      "target_page": "leave_message" }
  ],
  "event_handlers": [
    { "event": "sys.no_input", "target_page": "confirm_person_again" },
    { "event": "sys.no_match", "target_page": "confirm_person_again" }
  ]
}
```

| Field | What it is |
| --- | --- |
| `key` | Stable name, `^[a-z][a-z0-9_.]{1,60}$`. Reports use it: do not rename a page without need |
| `display_name` | Name people see |
| `instruction` | What the model is deciding on this page. No variables: `{{ }}` goes as written. Of no use on a page that does not listen |
| `entry_fulfillment` | [Actions](#actions) that run, in order, every time the page is entered |
| `listen` | `enabled`; `timeout_ms`, how long the person has to **start** speaking; `speech_hints`, words that help speech recognition; `dtmf`, see [Keypad](#keypad) |
| `parameters` | [Values to collect](#collecting-a-value) |
| `routes` | [Where to go](#routes) |
| `event_handlers` | [Silence, not understood, failures](#event-handlers) |
| `play_and_continue` | `{"enabled": true, "seconds": 1}`: speaks, lets the audio reach the person and goes on without listening |
| `sensitive`, `guard` | `sensitive: true` requires `guard: {"condition": "...", "target_page_on_fail": "..."}`. The guard is checked every time the page is entered |

**`timeout_ms` on phone calls** works from 2,000 to 10,000 ms, and part of the outgoing lines still wait a fixed 4 seconds. Do not design a flow that depends on a long wait. After the person starts, the turn ends with a pause of about 0.8 s.

**`speech_hints`** empty means that the examples of the routes of the page are used as hints, up to 240 characters.

**A page that does not listen** must end the call or have a route with a condition or without one. It continues to the next page in the same turn: the speech of both comes out together, after everything has run.

**`play_and_continue`** cannot be used together with `listen`, with an action that ends the call or with a required parameter, and its routes cannot have actions: put them on the next page. It works on phone calls; in other channels the pages simply follow each other.

## Routes

A route always has a `target_page`, and may have `fulfillment` (actions that run when it is chosen, before the next page).

| Route | When it is taken |
| --- | --- |
| `description` + `examples` | The model decided that the person said that. Only on pages that listen |
| `intent` | Same, with an intent shared by several pages. Not together with `description` |
| `condition` only | On entering the page, before listening, if it is true |
| `description` + `condition` | The model chose it **and** the condition is true; if it is false, the answer counts as not understood |
| only `target_page` | On a page that does not listen, always. On a page that listens it becomes an option for the model, described by the target page |

Order is priority: the first route that applies wins. On a page that does not listen, put the route without condition last.

`description` says what the person said or wanted, not where the route goes. It reaches the model in full. Only the first 6 `examples` do.

## Event handlers

`{ "event": "...", "target_page": "...", "fulfillment": [ ... ] }`

| Event | When |
| --- | --- |
| `sys.no_input` | The person said nothing |
| `sys.no_match` | The answer fits no route, or the confidence was below `minimum_confidence` |
| `sys.maximum_retries` | Silence or "not understood" passed the maximum of the call, or a value reached `maximum_attempts` |
| `sys.fulfillment_error` | A tool failed or took too long. Its result is not saved |
| `sys.llm_error` | The AI model failed |
| `sys.session_error` | The flow could not go on |

The handler of the page is used first, then the one of the agent. The agent must have `sys.no_input`, `sys.no_match` and `sys.maximum_retries`. Without a handler for `sys.fulfillment_error` or `sys.llm_error`, the call goes to `sys.no_match`.

- On a page, `target_page` is required. Pointing to the same page enters it again: it speaks again and **runs its actions again**.
- On the agent, `target_page` may be left out: the actions of the handler run and the page listens again, without repeating its question.
- Before removing or renaming a page, look for it in the handlers of the agent too.

## Collecting a value

```json
{
  "key": "ask_zip",
  "display_name": "Pedir o CEP",
  "entry_fulfillment": [],
  "listen": { "enabled": true, "timeout_ms": 8000 },
  "parameters": [
    { "name": "cep", "entity": "cep", "required": true,
      "prompt": "Qual é o seu CEP?", "maximum_attempts": 2 }
  ],
  "routes": [ { "condition": "params.cep is_not_empty", "target_page": "find_address" } ],
  "event_handlers": [
    { "event": "sys.no_input", "target_page": "ask_zip" },
    { "event": "sys.maximum_retries", "target_page": "talk_to_person" }
  ]
}
```

- While a required value is missing, the answer goes to the value and not to the routes. The page needs a route with a `condition` over that value.
- The question goes in `prompt`, not in a `speak`: only the prompt is repeated when the answer is not valid.
- A value that already exists is not asked again. To ask again, `clear_parameter` first.
- `entity` is one of `sys.text`, `sys.number`, `sys.boolean`, `sys.date`, `sys.time`, `sys.currency`, `sys.phone`, `sys.cpf`, `sys.cnpj`, `sys.email`, or an entity of the flow:

```json
{ "key": "cep", "kind": "regex", "pattern": "^[0-9]{8}$" }
```
```json
{ "key": "period", "kind": "list",
  "values": [ { "value": "manhã", "synonyms": ["de manhã", "cedo"] },
              { "value": "tarde", "synonyms": ["à tarde", "depois do almoço"] } ] }
```

A `list` accepts the exact value, a synonym inside a sentence and one wrong letter in words of 5 letters or more. If the answer fits two values, it asks again. With `llm_entity_match: true` in the agent, the model tries to choose a value of the list when that fails.

## Keypad

`"listen": { "enabled": true, "dtmf": { "enabled": true, "max_digits": 8, "timeout_s": 10 } }`

The person types instead of speaking. Needs a required parameter on the page. `max_digits` from 1 to 20; `timeout_s` from 3 to 25 (default 10), before the first digit and between digits; `#` finishes. Phone calls only.

## Actions

Used in `entry_fulfillment` and in the `fulfillment` of routes and handlers.

| `type` | Fields | What it does |
| --- | --- | --- |
| `speak` | `template` | Says the text |
| `play_audio` | `audio` | Plays a recorded audio of the account, by id (`tf123`) |
| `set_parameter` | `name`, `value` | Saves a value: text, number, `true`, `false`, or a text with variables |
| `clear_parameter` | `name` | Removes it |
| `increment_parameter` | `name`, `by` | Adds to a counter (default 1) |
| `call_tool` | `tool`, `arguments`, `save_result_as`, `timeout_ms` | Calls a tool of the agent and waits. The result is read as `params.<save_result_as>.…` |
| `log_event` | `name`, `value` | Marks a business event for the reports. The person hears nothing |
| `delay` | `duration_ms` | Waits in silence |
| `transfer` | `target` | Transfers the call to a named destination, such as `Comercial`. A person registers the names in the transfer tool of the agent: ask which ones exist. **Ends the flow** |
| `end_session` | `outcome` | Hangs up and records the outcome: a short name of your choice, always the same for the same ending, such as `CONFIRMED`. **Ends the flow** |
| `handoff_fastvoice` | `agent_id`, `greeting`, `summary`, `fallback`, `params` | Passes the call to a FastVoice agent of the account. `fallback`, said if it fails, is required. **Ends the flow** |

Nothing runs after an action that ends the flow.

`log_event`: `name` is `^[a-z][a-z0-9_]{1,99}$`, without variables. `value` is optional: a number, or one variable without filter, `"{{ params.amount }}"`, for reports that add up amounts.

`call_tool`:

```json
{ "type": "call_tool", "tool": "find_offer",
  "arguments": { "document": "{{ contact.extra1 }}" },
  "save_result_as": "offer", "timeout_ms": 5000 }
```

The names of the tools of the agent come in `tools` of `tuning_flow_read`. A tool that is not there cannot be called.

## Conditions

`params.offer.total > 0 AND NOT params.already_paid == true`

- Values: `params.<name>`, `contact.<field>`, `system.phone`, `session.turn`, numbers, `true`, `false`, `null`, text in quotes, lists of literals.
- Operators: `==` `!=` `>` `>=` `<` `<=` `contains` `not_contains` `in` `not_in` `is_empty` `is_not_empty`, with `AND`, `OR`, `NOT` and parentheses.
- No braces here: `params.total`, not `{{ params.total }}`. Text needs quotes: `params.period == "manhã"`.
- A path that does not exist is `null`. `null == false` is true, so check first with `is_not_empty`.
- `>` and `<` with something that is not a number are false.
- Items of a list are read by position: `params.offer.options.0.id`.

## Variables in texts

`{{ params.x }}`, `{{ contact.name }}`, `{{ agent.x }}` work in speech, prompts, `set_parameter`, tool arguments and handoff texts. They do **not** work in `instruction`, in the global prompt or in route descriptions.

| Root | What it has |
| --- | --- |
| `contact` | The person of the campaign: `name`, `phone`, `codcli`, `extra1` to `extra8`. Empty when the call has no contact |
| `params` | Everything collected, saved with `set_parameter` or returned by a tool |
| `agent` | Fixed variables of the agent, set by a person in the editor |
| `system` | `system.phone`: the phone without spaces and punctuation |

Filters: `| currency` (R$ 1.234,56), `| date` (dd/mm/yyyy), `| first_digits:3` and `| last_digits:2` (1 to 20, separated by spaces, to be read one by one). Any other filter is an error. A variable without value is said as nothing: have a route for that case.

An audio id has to be written whole (`tf123`). An id built with a variable does not play.

## Agent settings

In `set_agent`; what you leave out stays.

| Field | What it is |
| --- | --- |
| `global_prompt` | Goes to the model on every page. Keep it to what holds for the whole call |
| `minimum_confidence` | Below it the answer is `sys.no_match`. Default 0.7 |
| `llm_entity_match` | See [Collecting a value](#collecting-a-value) |
| `settings` | `max_no_input` and `max_no_match` (default 2), `max_transitions_per_turn` (default 25, up to 200) |
| `event_handlers` | The handlers of the agent. The list you send replaces the current one |

## Limits

| | |
| --- | --- |
| Examples per route that reach the model | 6 |
| What the person said that reaches the model | 500 characters |
| Pages entered in one turn | 25 (`max_transitions_per_turn`) |
| Pages in a row with `play_and_continue`, without listening | 10 |
| `timeout_ms` of a tool | 500 to 30,000 (default 5,000) |
| `delay` | 30 s each, 60 s per turn |
| `play_and_continue.seconds` | 1 to 25 |

## Common validation errors

| `errors` says | What to do |
| --- | --- |
| `route target "…" not found`, `handler target "…" not found` | A page was removed or renamed, or the name is wrong. With `where` in `$.agent.event_handlers`, it is a handler of the agent |
| `interactive page has no handler for "sys.no_input"` | Add the handler on the page |
| `non-interactive page "…" must end …` | Add an ending, listening or a route without condition |
| `collects a required parameter but has no route with a condition` | Add `params.<name> is_not_empty` |
| `descriptive route requires a page with listen enabled` | Use a condition, or make the page listen |
| `sensitive page "…" requires a guard` | Add the guard |
| `call_tool references undeclared tool` | The agent does not have it: a person adds it in the editor |
| `invalid condition: …` | Usually text without quotes, or braces |

<!-- {% endraw %} -->
