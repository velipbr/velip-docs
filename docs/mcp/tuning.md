# Velip AI Tuning

*Let Claude, ChatGPT or another MCP client work on the tuning of your AI agents: read what they do, record tests and numbers, and prepare changes to the flow of FastFlow agents.*

Velip AI Tuning is a **separate MCP connection** from the one that sends messages. It has its own address, it is created only by signing in, and it never sends SMS, WhatsApp, e-mail or calls, nor changes campaigns.

| | Messaging | AI Tuning |
| --- | --- | --- |
| URL | `https://vox20.velip.com.br/mcpserver/velip` | `https://vox20.velip.com.br/mcpserver/tuning` |
| How it starts | OAuth sign-in or a token created in the panel | OAuth sign-in only |
| What it reaches | SMS, voice, WhatsApp, e-mail, campaigns | AI agents: records, flow, call numbers |

A token of one address is refused by the other (`401`).

## Connect

1. In your client, add a custom connector (remote MCP server) with the URL `https://vox20.velip.com.br/mcpserver/tuning`.
2. Sign in with your Velip user, choose the access level and type the code sent to your e-mail. There is no token to copy.

An AI platform other than Claude, ChatGPT, Cursor, Antigravity or an application on your computer must be allowed first: see [Other AI platforms](sign-in.md#other-ai-platforms).

Who can connect: users allowed to create or edit agents, in an account with the APIs enabled. The page **Ai Tuning** of the panel shows the same steps under *Connect an AI*.

## Access levels

| Level | What the AI can do |
| --- | --- |
| Read only | Read the records, what the flow says and the numbers of the calls |
| Read and record | The same, plus records: problems, evidence, tests, numbers and proposals |
| Read, record and adjust the flow | The same, plus changing and testing a **copy** of the flow of a FastFlow agent |

The last level is never preselected and is only offered to Claude, ChatGPT and applications installed on your computer. Change or remove the access at any time in **Integrations > MCP Server**.

## Who decides

The AI proposes; a person decides. Decisions, publishing, going back to a version, closing a record and starting an A/B test wait on the page **Ai Tuning**, which shows every difference before anything goes on the air.

The one exception is **direct publishing**: a person can turn it on for one agent, for 30 days. The AI then publishes by itself only simple changes that pass every check of the server; anything else becomes a normal request. It is off by default.

## Tools

| Tool | Level | What it does |
| --- | --- | --- |
| `tuning_guide` | Read | The FastFlow guide below, by topic. No data of the account |
| `tuning_records` | Read | Lists the records, or returns one |
| `tuning_agent` | Read | Versions, report markers and what each page of the flow says |
| `tuning_metrics` | Read | Counts calls by period, version and group of an A/B test |
| `tuning_create` | Record | Opens a record: one problem of one agent |
| `tuning_add` | Record | Evidence, possible solution, result, note or a proposal |
| `tuning_edit` | Record | Corrects a text of this connection |
| `tuning_test_save` | Record | Creates or updates a test |
| `tuning_metric_add` | Record | Records numbers with period, version and sample |
| `tuning_flow_read` | Flow | Pages of the flow, ready to edit |
| `tuning_flow_edit` | Flow | Changes the copy of the flow and returns errors and attention points |
| `tuning_flow_test` | Flow | Runs lines through the flow with the AI model of the agent. Your systems are never called: you give the answer of each tool |
| `tuning_audio_create` | Flow | Creates a recorded audio with the voice of the agent |
| `tuning_flow_submit` | Flow | Asks a person to publish the change or to go back to a version, or discards the change |

Addresses and credentials of the flow are never returned: `[url:…]` and `[hidden:…]` stand for them. Send these marks back exactly as they came. The AI cannot write new ones, nor change tools, voice, name or AI model of the agent.

## Typical sequence

1. `tuning_records` with the agent, to see what is already known.
2. `tuning_create` for a new problem, or continue an open record.
3. `tuning_flow_read` with the pages to change, then `tuning_flow_edit`.
4. `tuning_flow_test` with short lines, the way people answer: `"sim"`, `"não"`, `"quanto?"`.
5. `tuning_flow_submit` with `action: "publish"`. A person reviews and publishes.

## Guide for the AI agent (skill)

[FastFlow agent guide](fastflow-agent/SKILL.md): how to build or adjust a FastFlow flow with these tools, with the [flow format](fastflow-agent/reference/flow-format.md) and [design and testing](fastflow-agent/reference/design.md). It is written for the AI agent, in the *Agent Skills* format. To install it as a skill, copy the folder [`docs/mcp/fastflow-agent`](https://github.com/velipbr/velip-docs/tree/main/docs/mcp/fastflow-agent) to the skills folder of your agent (in Claude Code, `.claude/skills/`). Without installing, the agent gets the same text from the tool `tuning_guide`.

## Limits

| Limit | Value |
| --- | --- |
| Reads per connection | 60 per minute |
| `tuning_agent` and `tuning_metrics` | 12 per minute |
| `tuning_flow_test` | 6 per minute, 10 lines each; 1,000 lines per day for the account |
| Writes per connection | 20 per minute, 300 per day |
| `tuning_audio_create` | 20 per day for the account |

Every write takes a `request_id`: repeating it with the same content returns the first result instead of saving twice.

## Related

- [MCP overview](overview.md)
- [MCP authentication](authentication.md)
