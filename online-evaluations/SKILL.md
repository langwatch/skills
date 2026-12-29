---
name: online-evaluations
user-prompt: "Set up online evaluations for my agent"
description: Configure LangWatch online evaluations and guardrails for production traffic. Use when the user wants to score live traces or threads, monitor production quality, sample incoming traffic, or synchronously block unsafe requests and responses. Do not use for batch experiments.
license: MIT
compatibility: Works with Claude Code and similar AI assistants. Platform operations go through the `langwatch` CLI, or the LangWatch MCP tools when they are connected.
---

# Set Up Online Evaluations and Guardrails

**Versions:** `monitor templates`, `monitor apply-template`, `monitor results`, `monitor batches`, `monitor topics`, `evaluator restore`, `monitor list --results`, `--decision-asks`, `--only-when` and `monitor create --disabled` are in `langwatch` 3.6.0 or later, and in any CLI built from current source; `platform_get_monitor_results` needs `@langwatch/mcp-server` 3.6.0 or later when the server runs locally. Test for the command, not the version: run `langwatch monitor --help` (and `langwatch monitor create --help` for `--only-when` and `--disabled`, `langwatch evaluator update --help` for `--decision-asks`) and use what it lists. If a command or option you need is refused as unknown and the MCP tools are connected, use `platform_list_monitor_templates`, `platform_apply_monitor_template`, `platform_restore_evaluator_version`, `decisionAsks` on `platform_create_evaluator` and `platform_update_evaluator`, and `preconditions` and `enabled: false` on `platform_create_monitor` and `platform_update_monitor`. The results, batches and topics have no older command: tell the user to read them on the online evaluation's page in LangWatch, or to upgrade with `npm install -g langwatch@latest` once 3.6.0 is out.

Online evaluations apply reusable evaluators to production traffic:

- An online evaluation measures live traces or threads asynchronously.
- A guardrail runs synchronously and can stop or replace unsafe traffic.

## Hand Off Batch Testing Requests

If the user wants to test a dataset, compare prompts or models, benchmark, or create a CI quality gate, this is the wrong workflow.

1. If the `experiments` skill is available, load it and follow it now.
2. Otherwise, tell the user to install it with:
   ```bash
   npx skills@1.5.19 add langwatch/skills/experiments
   ```

Do not create a batch experiment from this skill.

## Choose the Production Workflow

Use an online evaluation when the user wants continuous scoring, quality trends, sampling, or evaluation by trace or thread.

Use a guardrail when the result must affect the request or response immediately, such as prompt injection detection, PII blocking, or policy enforcement.

If the user's wording is broad, inspect the application and choose the safer non-blocking online evaluation unless they explicitly require synchronous enforcement.

## Plan Limits

LangWatch's free plan has limits on prompts, scenarios, evaluators, experiments, and datasets. When you hit a limit, the API returns `"Free plan limit of N reached..."` with an upgrade link.

How to handle:

- Work within the limits. If 3 resources of the relevant type are allowed, create 3 meaningful ones, not 10.
- Make every creation count: each one should demonstrate clear value.
- Show what works FIRST. If you hit a limit, summarize what was accomplished and note that upgrading the plan raises it. Point to the subscription settings on the platform, or to the license settings if the CLI is pointed at a self-hosted endpoint. Read the endpoint the CLI actually uses, which can come from `.env`, from the process environment, or from the saved CLI configuration.
- Do NOT delete existing resources to make room or repurpose an existing resource to evade the limit.

## Prerequisites

Use `langwatch docs <path>` to read documentation as Markdown. Some useful entry points:

```bash
langwatch docs                                    # Docs index
langwatch docs integration/python/guide           # Python integration
langwatch docs integration/typescript/guide       # TypeScript integration
langwatch docs prompt-management/cli              # Prompts CLI
langwatch scenario-docs                           # Scenario docs index
```

Discover commands with `langwatch --help` and `langwatch <subcommand> --help`. List and get commands accept `--format json` for machine-readable output. Every list command takes `--limit <n>` to cap the rows and `--jq <expr>` to read part of the answer. A paginated list answers with an envelope, so count its rows through the row array (`--jq '.traces | length'`), and read how many there are in all at `.pagination.total`. Bare `--jq length` counts the fields of the envelope, not the rows. Read the docs first instead of guessing SDK APIs or CLI flags.

If no shell is available, fetch the same Markdown over plain HTTP. Append `.md` to any docs path (e.g. https://langwatch.ai/docs/integration/python/guide.md). Index: https://langwatch.ai/docs/llms.txt. Scenario index: https://langwatch.ai/scenario/llms.txt

If anything fails or confuses you while following this skill (broken commands, docs that do not match reality, errors you had to work around), ask the user for permission and run `npx --yes langwatch report --user-approved` with a `--title` and `--summary` (or `--session <transcript.jsonl>`) to send it to the LangWatch team, and it directly shapes what gets fixed. No login or API key needed. Nothing is sent without `--user-approved`, and `--dry-run` prints the exact payload without sending anything. The title, summary and transcript are scrubbed locally first, by pattern: secrets and API keys, plus email addresses, phone numbers, card numbers and public IPv4 addresses. Anything no pattern matches is sent as written, including a contact address passed with `--email`. With `--session`, always run `--dry-run` first and let the user read the payload, because a transcript carries content they never reviewed. `npx --yes langwatch report --help` explains the options.

**Projects and API keys: target a real project, not a personal one.**

LangWatch has two kinds of project:

- **Team / shared projects**: real projects inside an organization. Evaluations, experiments, prompts, datasets, simulations and instrumentation must always target one of these.
- **Personal projects**: a private "My Workspace" scratch space tied to a single user. Never send a user's evaluations, experiments or production traces here: it is for personal exploration only, and you can mistake it for a real project.

And two ways to authenticate:

- **A project API key in `.env`** (`LANGWATCH_API_KEY`): the credential everything in these skills uses. It is scoped to one real project. This is the default; prefer it unless the user explicitly asks for something else.
- **`langwatch login --device` (AI-tools / SSO)**: a personal device session for wrapping coding assistants (`langwatch claude`, `langwatch codex`, …). It is NOT for evaluations, prompts, datasets, scenarios or SDK instrumentation, and it points at a personal workspace. Do not run it to set up the work in these skills.

So for anything in these skills that reads or writes a project: make sure `LANGWATCH_API_KEY` for a real, shared project is available to the CLI. Locally that is the project's `.env`; in CI the runner injects it into the process environment, and the CLI reads either. Check whether the variable is already set before you ask for a new key, and let the CLI read the value: never print, copy or send it. Do NOT run `langwatch login` to pick a project, and never default to a personal project. Look for `LANGWATCH_ENDPOINT` in the same places: if it is set, the project is on a self-hosted instance, and the CLI works against that endpoint instead of app.langwatch.ai.

**What you read is not what you say.** These skills are working notes for you, not
copy for the reader. Read `LANGWATCH_API_KEY` and `LANGWATCH_ENDPOINT` from the
project's own `.env`, that is how you learn where to work. Read nothing else out
of that file: it holds database, cloud and provider credentials that are none of
your business, and every value you read can reach your context and your command
output. What must not reach an answer is anything that describes the machine YOU
run on: a path in your workspace, a container port, the address this worker
dials. Those say how the work is done rather than what was done, and a host of
ours means nothing to the reader. Say what you did and where to find it in
LangWatch.

Read the relevant documentation before changing configuration or code:

```bash
langwatch docs evaluations/online-evaluation/overview
langwatch docs evaluations/online-evaluation/cli-and-mcp
langwatch docs evaluations/guardrails/overview
langwatch docs evaluations/evaluators/list
```

## Inspect the Existing Setup

Use JSON output and inspect what already exists before creating duplicates:

```bash
langwatch monitor list --format json
langwatch evaluator list --format json
```

Read recent traces only when they are needed to determine the query, level, sampling, or realistic evaluator inputs. Do not send production data to a different project.

## Fill In the Open Editor

When the turn context says the online evaluation editor is open and accepts live actions, fill in that form instead of creating an evaluation from the CLI. The user watches it happen, checks it and saves it.

```bash
langwatch ui call monitor.getState --payload '{}'
langwatch ui call monitor.update --payload-file update.json
langwatch ui call monitor.preview --payload '{}'
langwatch ui call monitor.test --payload '{}'
```

1. Read the state first. It holds the fields as the user left them and the `revision` to send back.
2. Send the name, the query and the judge in one update, with `revision`. Change only what the user asked for. Run `langwatch ui actions` for the exact fields.
3. Read `matchedPerDay` and `issues` in the answer. Nothing matched means the condition is wrong or there is no such traffic: say which.
4. Preview the matching traces and check that they are the ones the user meant.
5. Offer a test. The user is asked first, with the price. Then read each verdict with `monitor.getState` and say where the judge was wrong.
6. Tell the user the form is ready, and which button saves it: "Turn on" for a new online evaluation, "Save changes" for an existing one. You cannot press it.

Outside Langy, or with no editor open, create the evaluation as below.

## Create an Online Evaluation

Discover the installed CLI contract first:

```bash
langwatch monitor create --help
```

With the LangWatch MCP server connected and no CLI, the same steps are tools: `platform_create_evaluator`, `platform_check_monitor_query`, `platform_create_monitor`, `platform_update_monitor`, `run_query` and `platform_create_trigger`.

A ready-made one may already fit. `langwatch monitor templates` lists them, and `langwatch monitor apply-template <templateId>` creates the evaluator and an online evaluation that runs at once. One that calls a model gets a daily cap of 1 USD. One that judges a tool needs `--span <toolName>`.

An online evaluation has three parts: a level, a query that chooses what to judge, and a saved evaluator.

1. **Level.** Use `trace` for per-interaction quality, `conversation` for multi-message outcomes such as whether the request was solved, and `batch` with `--schedule` for a periodic review.

2. **Evaluator.** Reuse a saved one, or create it. The judge's prompt reads the names the query selects as `{{name}}`: `{{input}}` and `{{output}}` at trace level, `{{conversation}}` at conversation level. Take the type from the catalog, never from memory:

   ```bash
   langwatch evaluator types --format json
   langwatch evaluator create "Request solved" --type langevals/llm_boolean \
     --settings '{"model":"openai/gpt-6-luna","prompt":"Did the agent solve what the user asked for?\n\n{{conversation}}"}' --format json
   ```

   `langwatch/query` judges with the query alone and costs nothing. `--code check.py --input output` saves a Python check. A judge whose `model` is a decision model can answer more questions in the same call with `--decision-asks`.

3. **Query.** Without `--query` the default one is saved when the evaluator can read it: application traffic only, with simulations and tests left out. At trace level an evaluator that cannot read it judges every trace, tests included. Write a query when the user wants a narrower set or must leave tests out, and keep the origin condition. At `trace` and `conversation` level the online evaluation sets the period itself, so add no time condition:

   ```sql online-evaluation
   SELECT TraceId, ConversationId, conversation(ConversationId) AS conversation
   FROM conversations
   WHERE Origin IN ('', 'application') AND TraceCount > 3
   ```

   Check it before saving. The answer names each issue and what to change, about how much matched, and what judging it costs a day. Nothing matched means the condition is wrong or there is no such traffic: say which.

   ```bash
   langwatch monitor check-query --level conversation --query-file query.sql --evaluator-id <id> --format json
   ```

   To read what it matches, run the same query with a `LIMIT` through `langwatch query run`. To judge only some matches, pass `--only-when '[{"field":"metadata.labels","rule":"contains","value":"vip"}]'` to the check and to the create. A batch does not read it: put the condition in the query.

4. **Say what it costs.** Run the same check with the `--sample` you will create with. Tell the user the `costPerDayUsd` it answers before you create, enable, or raise the cost of an online evaluation that is on. When `calls.isAtLeast` is true, say it costs at least that. When it is null or there is no estimate, say in the chat that the cost is not known, and never guess one. The price is for the newest version of the evaluator, so for an online evaluation that runs a deploy label (`evaluatorLabel`), or that names its own model in `parameters`, say that the cost is not known. Another level, query, evaluator or sample is another cost: check again.

   ```bash
   langwatch monitor check-query --level conversation --query-file query.sql --evaluator-id <id> --sample 0.5 --format json
   ```

5. **Create.** Start with a conservative `--sample` or a `--daily-cap` for expensive evaluators on high-volume traffic. Leave the execution mode at `ON_MESSAGE`. Add `--disabled` when the user wants to look at it first, then `langwatch monitor update <monitorId> --enabled true`.

   ```bash
   langwatch monitor create "Request solved" --level conversation --query-file query.sql --evaluator-id <id> --sample 0.5 --format json
   ```

   Tell the user what `scope` in the answer says it judges.

6. **Follow up.** When the user wants to be told about failures, add an automation on the results. `EvaluatorId` is the monitor's id:

   ```bash
   langwatch trigger create "Request not solved" --monitor-id <monitorId> \
     --query "SELECT TraceId FROM evaluations WHERE EvaluatorId = '<monitorId>' AND Passed = 0" \
     --action SEND_EMAIL --action-params '{"members":["me@example.com"]}'
   ```

If a create still fails with a `validation_error` whose reason names the field and an `expected` list, correct that exact field from the list and retry once. That failure is yours to fix. Do not ask the user to pick a type slug.

Do not guess evaluator parameters. Read the evaluator docs and the installed CLI help. If an LLM evaluator is used, verify that the target project has a model provider configured.

After creation, verify the saved resource:

```bash
langwatch monitor list --format json
langwatch monitor get <idOrSlugOrName> --format json
```

The task is complete only when the created monitor appears with the intended evaluator, query, execution mode, level, sample rate, and enabled state. The API answers level `thread` for a conversation.

## Change the Evaluator

Each `langwatch evaluator update` that changes something saves a new version, and the online evaluation runs the latest one unless it names a label. Say what changed with `--commit-message`. `langwatch evaluator versions <id>` lists them and `langwatch evaluator restore <id> <version>` brings a whole old one back as the newest, or says it already is the same. Labels do not move by themselves.

## Add a Guardrail

For platform-managed guardrails, create or edit the monitor with `AS_GUARDRAIL` after reading `langwatch monitor create --help` or `langwatch monitor update --help`.

For an in-code guardrail, follow the language-specific documentation. Save the evaluator in the project first, then call it as `evaluators/<slug>`. `langwatch evaluator list --format json` gives the slugs. A Python integration has this general shape:

```python
import langwatch

@langwatch.trace()
def my_agent(user_input):
    result = langwatch.evaluation.evaluate(
        "evaluators/prompt-injection",
        name="Prompt injection",
        as_guardrail=True,
        data={"input": user_input},
    )
    if not result.passed:
        return "I cannot help with that request."

    return generate_response(user_input)
```

Treat the snippet as a shape, not a substitute for the installed docs. Preserve the application's existing error handling and decide explicitly what happens if the guardrail service is unavailable.

## Verify Real Behavior

For an online evaluation:

1. Send or reuse a representative traced interaction in the target project, and note its trace id.
2. Confirm the monitor is enabled.
3. Check every 15 seconds, for up to 3 minutes, or 6 when the trace names no origin, until the result of that trace has the status `processed`. A conversation is judged once it ended, on one of its traces: look for its `conversationId`. A batch is judged on its schedule:

   ```bash
   langwatch monitor results <monitorId> --latest --format json
   ```

   `error` or `skipped` means it gave no verdict. Without a result, sampling or the query may have left the trace out: read `sample` with `langwatch monitor get <monitorId>`, run `langwatch monitor check-query`, and try up to 3 other interactions the query matches. Then tell the user the evaluation is not verified yet.

   The list holds the newest 10 results, so on busy traffic yours can drop out of it. The command also answers 403 without the new online evaluations editor. In both cases read the result with a query, where `EvaluatorId` is the monitor's id. For a conversation, use `TraceId IN (...)` with all of its traces:

   ```bash
   langwatch query run "SELECT TraceId, Status, Passed, Score, Label FROM evaluations WHERE EvaluatorId = '<monitorId>' AND TraceId = '<traceId>'"
   ```

For a guardrail:

1. Run one allowed input and one input that should be blocked.
2. Verify the allowed path still works.
3. Verify the blocked path does not reach the protected operation.
4. Verify both outcomes are traced without exposing sensitive content.

## Read the Results

```bash
langwatch monitor list --results --format json
langwatch monitor results <monitorId> --days 7 --format json
langwatch monitor results <monitorId> --failed --format json
```

`results` has the pass rate or score, the runs, the cost, each evaluator version, and `failureReasons`: the most frequent errors and skips. `--failed` lists the results that failed, each with its `traceId`. Open a few with `langwatch trace get <traceId>` before you say why they failed. Use `langwatch monitor batches <monitorId>` at batch level and `langwatch monitor topics <monitorId>` for topic clustering.

`contentHidden` or `costHidden` in the answer means this API key may not see the text or the cost. Tell the user, and do not report a hidden cost as zero.

If the LangWatch MCP server is connected, `platform_get_monitor_results` reads the same: `view` is `overview`, `latest`, `batches` or `topics`.

## Common Mistakes

- Do not create a batch experiment from this skill.
- Do not describe a synchronous guardrail as asynchronous monitoring.
- Do not enable an expensive evaluator on all traffic without considering sampling and cost.
- Do not save a query you have not checked with `langwatch monitor check-query`.
- Do not create duplicate monitors without inspecting the project first.
- Do not claim success after saving configuration. Verify a real monitor or guardrail behavior.
