# For Coding Agents

This repository is a kit for a chat agent that answers from its owner's own material, in Slack or Telegram. The README tells the whole story for people. This file tells you, the coding agent, how to work here.

## What Your Person Probably Wants

**"Build me an agent."** Walk through this list with them, one step at a time:

1. Before you install anything, tell them where the agent lives: it is a Claude Code session on a computer, by default this one, and it answers only while that session is open and the computer is awake. Ask whether that is fine for them. If not, or if they are not sure, go through "Where Should It Live?" in the README with them. Tell them that it can move later: to another computer or a rented server, or, when they are the only one who talks to it, into the cloud ([CLOUD.md](CLOUD.md)). **Wherever it will live in the end, make it work on this computer first,** and go through all the steps below before you start on a move.
2. Ask what the agent should know and who will talk to it. Ask for Slack or Telegram. If other people will talk to it, tell them now to plan for an API key from the Claude Console instead of their Claude plan (README, "Who Pays for the Answers?").
3. `bun install`, then `cp agent.config.example.json agent.config.json`.
4. Put or link their material into `knowledge/`. Turn PDFs and Word files into Markdown first. List every source in `agent.config.json`: most important first, with an honest `about` line. `quote` is `short` for anything they sell or keep to themselves, `free` for what is public anyway. Ask when you are not sure.
5. Rewrite "Who You Are" and "How You Sound" in `agent/PERSONA.md` with them. Keep "What You Know", "What You Never Do" and "People" unless they insist, and say what they lose.
6. Create the bot. Slack: `slack-app-manifest.yaml`. Telegram: @BotFather. **They** put the tokens into the `.env` file named by `bun run doctor`. Do not ask for a token in the chat, do not read that file and do not print it.
7. `bun run doctor` until it shows no ✘.
8. Replace `evals/questions.json` with questions about their material (see `evals/README.md`), then `bun run eval`. It asks the real model and costs money, so say so first. The last line of the output is the cost.
9. Tune the agent with them: see the next part. This needs no chat app.
10. Tell them to run `bun run start` in a terminal of their own. You cannot do it for them: it needs a real terminal and three confirmations. Say once more that the agent stops when they close that window, and offer to help them move it to the place they chose in step 1, once it has answered them in the chat.

**"Tune the agent"**, also "tune the answers", "they are too long", "make it friendlier", "it should ask first". Do this with them, at any time and as often as they like:

1. Ask them for a question that one of their people would ask. Say that each answer is a real question to the model and costs the same.
2. `bun run tune --ask "their question"` prints the answer. Show it to them word for word.
3. Ask: shorter, longer, fine, or what should be different? Not only the length can change. Name one or two other things that have not come up yet: the tone, the language, how it greets people, what it asks back, when it passes somebody on to a human.
4. Ask again in the new way: `bun run tune --ask "the same question" --length medium --wish "No lists" --wish "Ask first which product it is"`. The lengths are `very short`, `short`, `medium` and `detailed`; go one step at a time. `--wish` can be repeated and replaces the whole list. Nothing is saved yet.
5. Repeat until **they** say it is fine. Then run the same `--length` and `--wish` with `--save`, and without `--ask`. It lands under `preferences` in `agent.config.json`, and a running agent uses it from the next message on.

They can also do it without you: `bun run tune` in their own terminal, or the word `tune` in their private chat with the agent. The live agent offers it by itself on its first start.

**An older copy of this kit** gets the tuning like this: commit or copy their own changes first, then `git pull`, `bun install`, `bun test`. The setting `answers` of the first version is read as `preferences`. If they changed `src/` or rebuilt it, merge by hand: `src/tuning.ts`, the `tune` tool and the fields `preferences` and `tuning` in `src/channel.ts`, `preferences` in `src/config.ts`, and `offerTuning()` in `src/server.ts`. Then tune with them.

**"Build me the cloud version"**, also "it should run without my computer". [CLOUD.md](CLOUD.md) describes one idea for it, with Cloudflare: instructions, and no code. First go through "Is It for You?" on that page with them, because it is for one person and for Slack only. Then the agent has to work on this computer. If it doesn't yet, do the list above with Slack, say why, and build the cloud version after that.

**"Put this into my project."** `src/` has no ties to the rest except `agent.config.json` and the folders `audit/`, `memory/` and `inbox/`. Copy `src/`, `scripts/`, `.mcp.json`, `sandbox.json`, `agent/` and the two hooks with their entries in `.claude/settings.json`. Merge settings, never overwrite them.

**"Build this without Claude."** See the next section.

## What Is Tied to Claude Code, and What Is Not

The channel is **purely Claude-specific**. A "channel" is a feature of Claude Code: an MCP server that declares the capability `claude/channel` may push messages into a running session with `notifications/claude/channel`. Other agents do not know this message.

| Part | Only Claude Code | Works anywhere |
|---|---|---|
| `src/server.ts` | yes: the capability and the push | the MCP tools are standard MCP |
| `.claude/hooks/*.py`, `.claude/settings.json` | yes: hook events and the session file they read | the ideas behind them |
| `scripts/start.ts`, `scripts/eval.ts`, `sandbox.json` | yes: flags of the `claude` command | the question list and the checks |
| `src/guard.ts`, `links.ts`, `web-read.ts`, `docs.ts` | | yes |
| `src/slack.ts`, `telegram.ts`, `access.ts`, `store.ts`, `owner.ts` | | yes |
| `src/channel.ts`, `tuning.ts` | the shape of the message tag | yes: give it another `notify` |
| `agent/PERSONA.md`, knowledge, `evals/questions.json` | | yes |

To move it to another harness, keep `src/channel.ts` and replace `notify`: it gets the text and the attributes of each message. Start one run of your model per message, with the persona and `instructions(cfg)` as the system prompt, and hand the model the tools from `channel.tools()`, executed by `channel.call()`. Then rebuild three things that the hooks do here: the model gets no other tools while it answers a chat message, it can answer only the messages of that run, and a run that ends without `reply` or `react` is sent back once.

## Rules When You Change the Code

- **The guard is in the function that sends.** Every text that leaves goes through `refuse()` in `src/channel.ts`. Never add a second way out.
- **Fail closed.** When a check breaks, nothing is sent. When the allowlist cannot be read, nobody gets in. The one exception is `reply-check.py`, which is a reminder.
- **The turn gate is a list of what is allowed.** Do not turn it around into a list of what is forbidden. Its entry in `.claude/settings.json` has `"onFailure": "block"`, so a gate that cannot run is a closed gate. Keep that.
- **The model never picks a recipient.** It names the message it answers; the server knows the chat. On a chat turn the gate accepts only the `message_id` of a message of that turn.
- **What a stranger controls never becomes a field.** Names, chat names and file names go through `attr()` before they stand next to a message. A new field needs the same.
- **The allowlist is not a tool.** Neither are the config and the tokens. The one exception is `tune`: it can write `preferences` in the config and nothing else. The server takes it only from the owner's user ID in the private chat, refuses it in a turn that read a page or a file, and tells the owner what was saved. Keep all three.
- **Do not declare `claude/channel/permission`.** It would let people in the chat approve tool calls.
- **Stay on version 1 of `@modelcontextprotocol/sdk`.** Claude Code does not register a server as a channel when it speaks the MCP protocol revision 2026-07-28 ([MCP docs](https://code.claude.com/docs/en/mcp#push-messages-with-channels)). Version 1 of the SDK does not speak it.
- **No private data in the repository.** `knowledge/`, `audit/`, `memory/`, `inbox/` and `agent.config.json` are ignored by Git. Keep it that way. The one exception is somebody's own private repository for the cloud version ([CLOUD.md](CLOUD.md)).
- A new rule needs a test that fails without it.

## Commands

```bash
bun test            # everything, without network and without tokens
bun run typecheck
bun run doctor      # config, knowledge, tokens, access
bun run tune        # how long the answers are and how the agent talks to people; costs a few cents per answer
bun run eval        # real questions to the real model; costs money
bun run access      # who may talk to the agent
bun run unanswered  # who is still waiting for an answer
bun run forget ID   # erase one person from the log, the notes and the inbox
```

`.githooks/pre-push` runs the tests, the type check and a search for secrets. Switch it on once: `git config core.hooksPath .githooks`.

## Good Next Steps

Each of these is a small change:

- **Another chat app:** one file that implements `Platform` in `src/platform.ts`, and one line in `src/server.ts`.
- **Greet new members:** in Slack, subscribe to `team_join`, open a chat with `privateChat()` and hand the model a message.
- **Another tool,** for example "find a date for a course": add it to `tools()` and `call()` in `src/channel.ts`. Check the arguments as if a stranger typed them, because one did.
- **Large knowledge:** searching with Grep works well up to a few hundred files. Beyond that, add a search tool and return passages.
