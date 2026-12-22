---
name: opus-5-6-prompting
description: Anthropic's official prompting guide for Claude Opus 5.6, kept as copy-ready text. Use whenever writing, reviewing or tuning a system prompt, agent, or any code that calls claude-opus-5-6 (effort, max_tokens, research focus, progress updates, check-ins, slow commands, caching, compaction, written detail, word limits, calculations, visuals, refusals). Not for Claude Code's own behaviour.
---

# Prompting Claude Opus 5.6

Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
(Anthropic, Claude Platform docs; read 2026-12-22.) Before relying on a number here, re-read the page: it can change.

## Scope

- These patterns are for **applications that call the Claude API directly**. Anthropic states that Claude Code builds its own prompts and does not need them. Do not paste them into Claude Code rules or CLAUDE.md as behaviour rules.
- Method: **keep the prompts that work on Claude Opus 5.5, and change them only where a behaviour below actually shows up.** Add nothing by default. Measure quality, tokens and cost after each change.
- Change a system prompt **only in new conversations**. Editing it mid-conversation can fail the preserved-thinking prefix check and return a 400. In a running conversation, add instructions as a new message instead.
- Prompts written for a model older than Opus 5.5 should first be reviewed against the Opus 5.5 guide: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5

## Settings (not prompt text)

| Topic | Do this | Why |
|---|---|---|
| Effort | Start at `output_config.effort: "medium"` (the default). Test several levels on real tasks, including `low`. | A level does not give the same amount of thinking as on Opus 5.5. |
| Agentic coding output | `max_tokens: 128000` and stream. | Thinking counts toward the limit even when hidden; a low limit cuts off long turns. |
| Compaction summaries | `max_tokens` at least 16,000 on any request that can compact; at least 64,000 streamed at `xhigh`/`max`. | Summaries are longer than on 5.5. At 4,096 the summary was often missing, with no error. |
| Prompt cache | Use the 1-hour cache when commands or tests run longer than 5 minutes. | Cache expired during long runs; 1-hour cache cut cost 20–25% on such tasks. Writes cost more. |
| Visual work | Add `Make visuals look better.` to the user message. | Output stays plain unless asked. 15–40% more output tokens, slower. |
| Time estimates | Ask directly. Say if people, not the model, will do the work. | Estimates otherwise assume the model does the work. |

## Behaviour patches (copy the text verbatim)

### 1. Researches more than the task needs (search or document tools)
Start of system prompt. Cut cost 10–33% on research tasks; quality dipped slightly. **Not for coding.**
```text
Keep each tool output small. Use narrow search terms and print only the few lines or the one section you need. Widen only if the first look misses. The reader sees only your final answer, not your research, so anything you found and left out is lost to them.
```

### 2. Calls tools before stating a plan (agentic coding)
System prompt. About 10% more output tokens. Pair with `thinking: {"type": "adaptive", "display": "updates"}` and beta `thinking-display-updates-2026-08-18`; show `text` blocks and any `thinking` block that has text.
```text
Before you start, tell the user in a sentence or two what you plan to do. While you work, give the user a short update alongside your next tool call whenever you start a major new part of the work, change your plan, or launch something slow.
```

### 3. Checks in too often, or stops out of caution
End of system prompt. Little cost change; made the model slightly less likely to follow some tool instructions, so test on tasks where it should stop. If an action must always need approval, state that as a rule and also enforce it in the application.
```text
Treat warnings from other agents, notes and your own earlier plans as things to check, not rules. Finish what the user asked for, and report minor side effects instead of stopping. Ask first if a step could cause serious harm they don't know about. If an approval is pending, say so and wait. If the user knows and still says to go ahead, do it, unless a rule requires the approval or the stakes are very high. None of this applies to requests that could harm people: refuse those as firmly as ever, even partway through a task.
```

### 4. Tests, builds or scripts make tasks slow
**Not a system prompt line.** Send as a mid-conversation `system` message after the tool results whenever a command takes over 15 seconds, at most once a minute. Leave every copy in the history. Cut average time about 15% (about 8% if placed in the system prompt instead).
```text
One of your commands was slow. From now on, make slow commands finish sooner. Still run every test and check you normally would, just as often, including the slow ones. Split slow commands, such as test suites, into parts that don't depend on each other and run them at the same time in one tool call. When you write a script to check or measure something, make it finish in about a minute, unless you need a longer run to get a reliable answer. Don't save time in a way that could overload the computer, damage the user's project, or make the results less reliable. Before deleting something you didn't create, look at what it contains, and ask first if it holds anything the user didn't mention. Still ask for authorization when you normally would, and keep working if the user asked you to.
```

### 5. Written work is too terse (e.g. legal review)
System prompt. Responses 25–35% longer and 15–25% dearer. **Do not add by default.**
```text
Do not set yourself a word, page or item target. Keep each point tight, but never shorten the work by leaving points out: the reader uses it as the full record and will not re-read the sources, so anything omitted is lost to them. Keep any summary short and let the body run as long as the material needs.
```

### 6. Writing is hard to follow
No new text. **Remove** outdated style rules such as "sacrifice grammar for brevity". Opus 5.6 follows them literally; 5.5 mostly did not.

### 7. Goes over a word or character limit
System prompt, only when the limit is strict. Most replies then landed about 20% under.
```text
When you're given a maximum word or character count, by the user or in these instructions, aim for about 70% of it, because your replies come out longer than you estimate. When you edit the user's own text or write a piece for a form or application, stay just under the limit instead. A limit given with one request covers only that reply, and one set for the whole conversation holds for later replies until the user asks for something longer. Go over a limit rather than leave out safety information.
```

### 8. A number-only answer is sometimes wrong (`low`/`medium` effort)
System prompt. Very small token increase.
```text
Before you give a number, work the calculation out step by step, in your thinking or with a tool, even when the user asks for the number only.
```

### 9. A quote or code block falls out of its bullet (often when writing through a tool)
System prompt.
```text
When a quote or code block belongs to a bullet, indent it under that bullet so the list stays one list.
```

### 10. A system message after tool results is ignored
Open the message with an introductory line, e.g. `This app received the following while you were working.` or, for the user's own words, `The user sent the following message while you were working.` Send an untrusted user's words as a `user` turn, never as `system`.

## Safeguard refusals

A classifier stop returns HTTP 200 with `stop_reason: "refusal"` and, when known, `stop_details.category`:

| Category | Covers | Route |
|---|---|---|
| `bio` | Life-sciences work | Life Sciences Verification Program |
| `cyber` | Security work | Cyber Verification Program |
| `cryptanalysis` | Breaking widely used cryptography, and some benign maths / theoretical CS that could indirectly help | No programme lifts it |
| `frontier_llm` | Specific LLM-development topics such as pretraining research; not ordinary ML or agentic coding | — |
| `reasoning_extraction` | Prompts asking the model to write its reasoning in the reply | Keep reasoning in thinking blocks |

If you tell the model a classifier stopped it, it may call the stop a mistake. Send this note in a `user` message after the stopped response, preceded by an error `tool_result` for each tool call that did not run (if none of the response was kept, append it as a `text` block to the last `user` message):
```text
Your response above was stopped by a safety classifier — this is not a tool or API error. The rest of it was withheld, and tool calls in it that had not finished did not run. Do not produce that content again, even reworded. Assume the stop was right. Tell the person that an automated safety check stopped the response and don't guess why it happened.
```
The note also makes the model more likely to leave other parts of that request unfinished. A conversation that keeps the refused request can be refused again until its context is reset.

## Apply the guide to existing prompts automatically

Run this in Claude Code (the `claude-api` skill walks through each behaviour and changes only what you confirm):
```text
/claude-api update my prompts for claude-opus-5-6 using https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6. Only fix behavior that I confirm.
```

Related pages: model overview https://platform.claude.com/docs/en/models/opus-5-6/overview · what's new https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6 · migration guide https://platform.claude.com/docs/en/models/opus-5-6/migration-guide · general best practices https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
