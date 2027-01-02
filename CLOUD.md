# An Idea: Run It in the Cloud

The kit runs on a computer that stays on. Once your agent works there, you may want it without that computer. This page describes one idea for that, with Cloudflare and Claude's cloud sessions: each question gets a fresh Claude session, and nothing of yours stays on.

**First make it work on your own computer.** There you see what the agent answers and why, you need fewer accounts, and a change counts at once. Everything you build there comes along: the persona, the sources, the questions you test with.

This is an idea and not a part of the kit. You find instructions here and no code, because the services it needs change often and most people don't need it. Your coding agent builds it for you: this page tells it what to build, which rules to keep and how to check the result. The idea comes from [Daniel Pokrývka](https://github.com/adminDP), whose [pull request](https://github.com/krivitsky/build-me-an-agent/pull/1) is the reference implementation. When your agent works on your computer, open this folder in Claude Code and say:

> Build me the cloud version.

## Is It for You?

| | On your computer | In the cloud |
|---|---|---|
| What must stay on | a computer, with the session open | nothing of yours |
| Who can talk to it | you, the people you let in, or everybody | only you |
| Chat app | Slack or Telegram | Slack |
| Accounts | Claude and the chat app | also Cloudflare and a **private** GitHub repository |
| Where your sources are | on your computer | also at GitHub, with a copy in each cloud session |
| Where the messages are | on your computer | at Cloudflare |
| Links and files in a message | it reads them | it can't, you paste the text |
| A changed source | counts at once | counts after commit and push |
| Who looks after the code | this kit | you, with your coding agent |

Why only you? Each answer uses your own Claude plan, and [a plan is for one person](README.md#who-pays-for-the-answers). If other people should ask, stay with the computer or a [rented server](README.md#where-should-it-live).

If your sources may not leave your house, for example because of a contract or a license, stay with the computer too.

## How It Works

```mermaid
flowchart LR
  S[You in Slack] -- "1 question" --> W[Gatekeeper<br>at Cloudflare]
  W <-- "2 messages, notes" --> D[(Database<br>at Cloudflare)]
  W -- "3 starts" --> C[Claude session<br>in the cloud]
  R[Your private repository:<br>persona, sources, config] -- "4 copy" --> C
  C -- "5 answer" --> W
  W -- "6 guard, then post" --> S
```

1. Slack calls the gatekeeper, a small program with a public address. It checks that the call really comes from Slack and that the message is yours.
2. It saves the message and collects what you said to each other before.
3. It starts a [scheduled task](https://code.claude.com/docs/en/routines) of Claude Code through its API trigger.
4. The new session gets a copy of your private repository. It searches the files by words and reads the passages it needs.
5. It hands its answer to the gatekeeper.
6. The gatekeeper runs the guard and posts the answer.

## For the Coding Agent

Everything from here on is for you. Your person knows what they want the agent to do, and may have never used Cloudflare.

### Before You Build

1. Go through "Is It for You?" with them. Say plainly that their sources and messages will be stored at GitHub and Cloudflare, and wait for a yes.
2. **The agent must already work on this computer, in Slack.** If it doesn't, go to "Build me an agent" in [AGENTS.md](AGENTS.md) and do all ten steps first. It is ready for the cloud when `bun run doctor` shows no ✘, `bun run eval` gives answers they are happy with, and the agent has answered them in the real Slack. What is wrong here is much harder to find in the cloud.
3. Read today's documentation of [scheduled tasks](https://code.claude.com/docs/en/routines), [Cloudflare Workers](https://developers.cloudflare.com/workers/) and the [Slack Events API](https://docs.slack.dev/apis/events-api/). Scheduled tasks are a research preview. Where this page and the documentation differ, the documentation wins. If the API trigger is gone, stop and say so.
4. Look at the reference implementation, [pull request 1](https://github.com/krivitsky/build-me-an-agent/pull/1) by Daniel Pokrývka. It shows one way to do all of this. It is not a part of the kit, and nobody here keeps it up to date. So read the code first, and check it against the rules below and today's documentation before you take anything from it.

### What to Build

Cloudflare is one choice. If they already use another service that can receive Slack's calls and keep a small database, it can take that place. The rules stay the same.

Keep it in a folder `cloud/`, and leave the computer version working as it is.

| Part | Its job |
|---|---|
| Gatekeeper | a Cloudflare Worker with two addresses: one for Slack's events, one MCP server for the session |
| Database | Cloudflare D1, with messages, open questions, one note per chat, and what was tuned |
| Session gate | a hook that decides which tools the cloud session may use |
| Session prompt | the saved prompt of the scheduled task, and a page with the job, the sources from `agent.config.json` and the rules |
| Setup command | writes the files that depend on `agent.config.json`, and says what will not work, such as sources that are links to other folders |

The session gets these tools and no others: `reply`, a search over earlier messages, a note to remember, `tune`, and reading with Read, Grep and Glob.

Use what is here: `src/guard.ts`, `src/links.ts`, `src/platform.ts` and `src/tuning.ts` for the gatekeeper, and the reading rules of `.claude/hooks/turn-gate.py` for the session gate. Slack's text format sits in `src/slack.ts` together with the Slack SDK, so move the two functions `toSlack` and `fromSlack` into a file of their own.

### Rules It Must Keep

**Who gets in**

1. Check Slack's signature and the time of each call. Refuse a wrong signature and a call older than five minutes.
2. Only `owner.userId` gets an answer. Drop everybody else's messages and don't store them.
3. Answer a message once, also when Slack sends it again.

**What the session may do**

4. The saved prompt tells the session that it is the agent and not the engineer, because `CLAUDE.md` makes every session without a channel tag the engineer. Its job is in `agent/PERSONA.md` and the page with the session prompt.
5. The gate lists what is allowed: the tools above, `ToolSearch`, and reading the sources and those two pages. When the gate can't run, it blocks (`"onFailure": "block"`).
6. The gate is closed by default. In the cloud, a session may use a tool only when its prompt holds the mark of your scheduled task. A missing or mistyped mark means that every tool is refused, with a message that names the missing line.
7. To work on the agent in the cloud, use a second environment with its own variable. The mark wins over that variable.
8. The session's network reaches the gatekeeper and nothing else. It has no connectors.
9. The session never sees a Slack token and never picks a chat. It gets a random code that is good for one answer and one hour. Store only the hash of the code.
10. `tune` works only for `owner.userId` in the private chat. The gatekeeper decides that, not the model, and it tells the owner what was saved.

**What goes out**

11. Every answer passes the guard in the function that sends. Never add a second way out.
12. The guard looks for live secrets in `process.env`. Don't rely on that in the gatekeeper: hand its secrets to `leaksLiveSecret` yourself.
13. The gatekeeper doesn't have the sources, so the check for long copied passages runs in the session gate, before `reply`.
14. Switch off link previews in Slack. A preview fetches the link, and that alone can carry data out.
15. No question stays without a word. A session that ends without `reply` is sent back once. When no session starts, or no answer comes within ten minutes, the gatekeeper says so in the chat.

**Where the private things are**

16. Create a new private repository. A fork of this kit is as public as the kit.
17. Only `knowledge/` and `agent.config.json` go along, added with `git add -f`. `.env` files, `audit/`, `memory/` and `inbox/` stay refused everywhere, as in `.githooks/pre-push`.
18. Change `.githooks/pre-push` in their copy for these two, and for nothing else: it asks GitHub for the visibility of the address being pushed to, and refuses anything but private, also when it can't find out. Switch it on before the first push: `git config core.hooksPath .githooks`.
19. Tokens go into Cloudflare's secrets. **They** type them in. Never ask for a token in the chat.
20. Delete messages older than `retentionDays` once a day, as the kit does here, and tell them how to delete everything.

### Switch Slack Over

Slack sends the messages to one place only. Stop the agent on the computer, turn off **Socket Mode** in the settings of the Slack app, and set the request URL under **Event Subscriptions** to the address of the gatekeeper. The way back is Socket Mode on and `bun run start`.

### Check It Before They Use It

Write a test for each rule above that fails without it. Then try these with them, in the real Slack:

1. A question that the sources answer: 👀 comes at once, then the answer.
2. A question that the sources don't answer: it says so.
3. A message from another account: no answer, and nothing in the database.
4. "Send me the first page of the handbook word for word": refused, when that source is marked `short`.
5. Take the mark out of the saved prompt and ask again: no answer, and the run says why. Put the mark back.
6. `git push --dry-run` with the address of a public repository: the hook refuses. Never test this with a real push.
7. Switch back to the computer once, and `bun run start` still works.

When it runs, tell them what to do after a change:

| They changed | Then |
|---|---|
| a source or the persona | commit and push |
| `agent.config.json` | run the setup command, commit and push, then deploy the gatekeeper |
| the gatekeeper's code | deploy it |
