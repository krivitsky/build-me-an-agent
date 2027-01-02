# Build Me an Agent

*How to build a chat agent that knows your material, answers in Slack or Telegram, and keeps your secrets. With all the code.*

Aiden is an AI character in our book [10X ORG](https://10xorg.com/). In September 2026 he stepped out of the book and into [our community Slack](https://www.orgtopologies.com/join-slack), where he answers questions about organization design.

One day somebody in the community asked him how to set up an agent like him, and wanted to see his instructions. Aiden stayed friendly and kept them to himself. That is what we had built him to do.

It is still a good question, so I will answer it myself. This article explains how an agent like Aiden works, piece by piece, and every piece links to code in this repository that you can take and change.

You don't have to type much of it. Open this folder in Claude Code or another coding agent and say "build me an agent". The file [AGENTS.md](AGENTS.md) tells it what to do.

## Contents

1. [What You Get](#what-you-get)
2. [What an Agent Is Made Of](#what-an-agent-is-made-of)
3. [Who Is It? The Persona](#who-is-it-the-persona), with [Tune the Agent](#tune-the-agent)
4. [What Does It Know? Wiring Your Content](#what-does-it-know-wiring-your-content)
5. [How Does It Hear and Speak? The Channel](#how-does-it-hear-and-speak-the-channel)
6. [What Can It Do? A Short List of Tools](#what-can-it-do-a-short-list-of-tools)
7. [Security: Everybody Can Write to It](#security-everybody-can-write-to-it)
8. [Running It in a Sandbox](#running-it-in-a-sandbox)
9. [Privacy: What It Stores, and for How Long](#privacy-what-it-stores-and-for-how-long)
10. [Does It Work? Tests and Evals](#does-it-work-tests-and-evals)
11. [Where Should It Live?](#where-should-it-live), with [An Idea for the Cloud](#an-idea-for-the-cloud)
12. [Build Yours, Step by Step](#build-yours-step-by-step)
13. [When Something Is Wrong](#when-something-is-wrong)
14. [What This Kit Does Not Solve](#what-this-kit-does-not-solve)

## What You Get

The kit comes with a complete sample agent. He works for the Department of Lost Socks (*Bundeseinzelsockenrückführungsamt*), a German authority that returns single socks to their owners, provided that the form was filled in three times.

His job title is Sockbearbeiter. If you have ever dealt with a German office, you have met his cousin, the *Sachbearbeiter*.

> **You:** I lost a sock at a festival in Bavaria. What now?
>
> **Sockbearbeiter:** Bavarian socks have their own workflow. You need Form BY-1516 and a witness who has seen the sock. A brass band counts as one witness.

We invented this office for a practical reason. None of its rules exist anywhere else, so when the agent answers correctly, you know that he read the handbook and didn't remember something from his training.

Replace the socks with your handbook, your blog, your product or your book, and you have your own agent.

One thing to know before you start: the agent runs on a computer, at first on yours, and it answers only while it is running there. [Where Should It Live?](#where-should-it-live) shows the other places, and there is [an idea for the cloud](#an-idea-for-the-cloud), where no computer of yours has to stay on.

## What an Agent Is Made Of

A language model can talk about nearly everything. It doesn't know your material, it can't reach your Slack, and it has no idea what it should keep to itself. All of this has to be built around it, and people call that part the **harness**.

For Aiden and for this kit, the model is Claude and the harness is [Claude Code](https://code.claude.com/docs) plus the files in this repository:

| Question | Piece | Where |
|---|---|---|
| Who is it? | the persona | [`agent/PERSONA.md`](agent/PERSONA.md) |
| What does it know? | your content and a config file | [`agent.config.example.json`](agent.config.example.json) |
| How does it hear and speak? | the channel | [`src/`](src) |
| What can it do? | six small tools | [`src/channel.ts`](src/channel.ts) |
| What must never happen? | the guard and the hooks | [`src/guard.ts`](src/guard.ts), [`.claude/hooks/`](.claude/hooks) |
| Is it any good? | tests and evals | [`tests/`](tests), [`evals/`](evals) |

A message travels through these pieces like this:

```text
Slack or Telegram
   │  a person writes
   ▼
channel server ── is this person allowed? too many messages? clean the text
   │
   ▼
Claude Code ───── persona + your content + six tools
   │               turn gate: while a stranger is talking, everything else is closed
   ▼
channel server ── the guard reads the answer: secrets, paths, links, long quotes
   │
   ▼
Slack or Telegram, and a short note to you
```

One thought runs through the whole design. **Instructions are for behavior, and code is for safety.** "Be friendly" belongs in the persona. "Never send a password" belongs in a program that checks each message, because a model follows its instructions most of the time, and for a password that isn't enough.

## Who Is It? The Persona

The persona is a text file, [`agent/PERSONA.md`](agent/PERSONA.md). It has five short parts: who the agent is, how it sounds, what it knows, what it never does and how it treats people.

The first two make the character. Describe the voice as you would describe a colleague:

```markdown
- Friendly, patient and very serious about socks. You never laugh about
  the rules. That is what makes them funny.
- Short. Two to five sentences for a simple question.
- You answer first and explain after.
```

Small, concrete rules work better here than big adjectives. "Answer first and explain after" changes the answers. "Be helpful and professional" doesn't change much.

### Only Your Content, Not the Model's Memory

The most important rule in Aiden's persona is about his sources. He answers from our material and not from what the model happens to remember.

This sounds obvious until you look at what happens without it. The model has read half of the internet, so when your handbook is silent, it fills the gap with something plausible. The reader can't see the difference and thinks it comes from you.

So the persona is strict about it:

```markdown
**What you remember from your training is not a source.** You may use it to
understand the question and to write a good sentence. You may not use it to
add a fact, a number, a name, a date, an explanation or advice.

**When the sources do not answer the question, say so.**
"My material does not say that" is a good answer.
```

The server repeats the same rule each time the agent starts (the function `instructions()` in [`src/channel.ts`](src/channel.ts)), together with the list of your sources. And since a rule in a text is a request and not a lock, the [evals](#does-it-work-tests-and-evals) check whether the agent follows it.

### Tune the Agent

How long should an answer be, and how friendly? Should the agent ask back first, and when should it pass somebody on to you? It is hard to say in advance, and easy to say once you have read a few answers. So the agent finds it out with you.

On its first start with your user ID, it writes to you and offers a small test. You ask a question, it answers, and you say "shorter", "longer" or what else it should do differently. Then it answers the same question again. You repeat that until you like it.

> **You:** How do I get my sock back?
>
> **Sockbearbeiter:** Apply with Form ES-17b: … Shorter, longer, or fine?
>
> **You:** No lists please, a bit warmer, and ask first if the sock is Bavarian.
>
> **Sockbearbeiter:** Sorry to hear about your sock! Is it a Bavarian one? …

You can change how the agent talks to people:

- how long its answers are
- its tone and its language
- how it greets somebody
- what it asks back
- when it passes somebody on to a human

You can do this again at any time:

- **In your private chat with the agent,** write `tune`.
- **In the terminal,** run `bun run tune`. This needs no chat app, so you can do it before you have a bot. It asks the real model, and each answer costs what a real answer costs.

The result is saved as `preferences` in `agent.config.json`, and you can also edit it there:

```json
"preferences": {
  "length": "short",
  "wishes": ["Write in flowing prose, no lists.", "Sound a bit warmer.", "Ask first if the sock is Bavarian."]
}
```

`length` is `very short`, `short`, `medium` or `detailed`. A wish is one sentence in your own words. The server puts both next to each message that the agent gets, like a small addition to its instructions. They apply to everybody who writes, from the next message on, and they win over "How You Sound" in the persona.

These preferences are the only setting that can be changed from a chat. The server accepts them only from your user ID in your private chat, and it tells you each time what it saved. The guard, the sources and the list of people stay as they are ([`src/tuning.ts`](src/tuning.ts)).

### Two Jobs in One Folder

You will also open this folder to work on the agent, and then you want an engineer and not a sock clerk. [`CLAUDE.md`](CLAUDE.md) sorts this out in a few lines: a message that comes from the chat is for the agent, and a message you type is for the engineer.

## What Does It Know? Wiring Your Content

Aiden's knowledge is a folder of text files: the book, a primer, a list of frequent questions. When somebody asks something, he searches the files, reads the passage and answers from it.

There is no vector database here. The model searches like you would: it tries a word, looks at the hits, tries a better word and opens the right page. For a few hundred files this works well, and you can watch which passage an answer came from.

### The Config File

You tell the agent about your content in `agent.config.json`. This is the part of the sample that matters:

```json
"knowledge": [
  {
    "path": "samples/lost-socks/handbook.md",
    "about": "The official handbook. The main source: it wins over everything below.",
    "quote": "short"
  },
  {
    "path": "samples/lost-socks/wiki",
    "about": "Wiki pages on special cases: Bavarian socks, Tyrolean socks …",
    "quote": "short"
  },
  {
    "path": "samples/lost-socks/posts",
    "about": "Blog posts by date. Rules and fees in old posts may be outdated.",
    "quote": "free"
  }
]
```

Each source answers three questions:

- **`path`: where is it?** A file or a folder inside the project.
- **`about`: what is it good for?** The agent reads this line and decides where to look first. Write it like a tip for a new colleague.
- **`quote`: may people have it?** `short` is for a book or an internal wiki: the agent explains it in its own words, and the guard stops long copies. `free` is for what is public anyway.

**The order counts.** The first source wins when two of them differ. Our sample has a trap for this: a blog post from 2019 says that you wait 14 days for your sock, and the handbook says 21. The agent should say 21 and mention that the post is old.

### Bring Your Own

Put your files into `knowledge/`, or link a folder that lives somewhere else, for example your notes:

```bash
ln -s ~/notes/product-wiki knowledge/wiki
```

Then replace the sample entries in the config and let the kit check them:

```console
$ bun run doctor
✓ Sockbearbeiter on slack
✓ knowledge "samples/lost-socks/handbook.md": 1 file(s), 4k characters, quote: short
✓ knowledge "samples/lost-socks/wiki": 3 file(s), 4k characters, quote: short
✓ knowledge "samples/lost-socks/posts": 2 file(s), 1k characters, quote: free
…
```

Some advice from our own work:

- **Markdown is best.** Text, CSV, JSON, YAML and HTML work too. Turn PDFs and Word files into Markdown first, because the agent can't search inside them and the guard can't compare them. The doctor tells you when it finds some.
- **Give every page a clear title** and use the words your readers use. The agent finds a page by its words.
- **Put the exception next to the rule.** If the special case is on another page, link to it.
- **Leave out what nobody should hear.** Don't put a secret into the knowledge and ask the agent to keep it. This is the simplest protection there is.

Git ignores everything in `knowledge/`, so your book doesn't end up in a public repository by accident.

## How Does It Hear and Speak? The Channel

Claude Code normally talks to one person in one terminal. A **channel** opens a second door: a small server that pushes messages from a chat into the running session. Anthropic describes it in the [channels documentation](https://code.claude.com/docs/en/channels), and it is a preview feature, so details may change.

> **This part is purely Claude-specific.** Other coding agents don't know channels. The guard, the web reader, the Slack and Telegram adapters, the persona, the knowledge and the eval questions carry over to any harness, and [AGENTS.md](AGENTS.md#what-is-tied-to-claude-code-and-what-is-not) explains how.

The server is an ordinary [MCP](https://modelcontextprotocol.io) server with one extra line that declares the capability ([`src/server.ts`](src/server.ts)):

```ts
const mcp = new Server(
  { name: 'agent', version: '1.0.0' },
  { capabilities: { tools: {}, experimental: { 'claude/channel': {} } }, instructions: instructions(cfg) },
)
```

When somebody writes, it pushes a notification, and the model sees this:

```xml
<channel source="agent" message_id="m3fa8…" user="Robin" where="private chat" addressed="true" first_contact="true">
My sock is gone. What now?
</channel>
```

Everything around the text comes from the server. The name and the chat are taken from Slack or Telegram and never from what the message claims. [`clean()`](src/channel.ts) removes attempts to fake such a tag inside the text, and a display name loses its quotes, so it can't add a field of its own.

### Slack, Telegram or Something Else

The two adapters are [`src/slack.ts`](src/slack.ts) and [`src/telegram.ts`](src/telegram.ts). Both open the connection from your side, so you need no public address, no tunnel and no open port.

Both fill the same small interface, [`Platform`](src/platform.ts): start, send, edit, react, typing, download. If you want Discord or Teams, write one more file like them.

### An Answer That Nobody Got

One failure surprised us with Aiden. The model wrote a good answer on the screen and forgot to send it, so it looked finished to us, and the person in Slack was still waiting.

A small hook now looks at the end of each turn ([`reply-check.py`](.claude/hooks/reply-check.py)). If somebody wrote to the agent and got no reply and no reaction, the turn is sent back once with a reminder. For crashes and closed laptops there is a second check, `bun run unanswered`, which lists the people who are still waiting.

## What Can It Do? A Short List of Tools

The agent has six tools of its own, and they are all in [`src/channel.ts`](src/channel.ts):

| Tool | What it does |
|---|---|
| `reply` | answers a message |
| `react` | adds an emoji |
| `read_url` | reads a web page that a person pasted |
| `read_file` | opens a file that a person sent |
| `remember` | keeps one short note about a person |
| `tune` | saves how you want the agent to be, and works only for you |

Look at what `reply` asks for. The model gives the ID of the message it answers and the text. It can't say "send this to that channel", because there is no such field. The server knows where the message came from and sends the answer there.

The IDs are made by the server and are valid only for messages that really arrived. And while the agent answers a chat message, it can use only the IDs of that turn, so nobody can ask it to write to the person who was there before them.

The list is short on purpose. Before you add a tool, imagine the least friendly person in your chat using it, because the agent will sometimes do what people ask.

### The Note to You

You want to know what your agent tells people. We first told Aiden in his instructions to report his conversations, and about a quarter of them never reached me. So we made the report a part of the tool: without `owner_note` the answer isn't sent.

```ts
if (tellOwner && !note.trim()) return { ok: false, text: missingNote(cfg.owner.name) }
```

You get one line per answer in a private message: who it was, what they asked, what the agent said. Answers in the same conversation are collected in one message, so your phone stays quiet ([`src/owner.ts`](src/owner.ts)).

This is a pattern you can use elsewhere. If something has to happen every time, make it a required field and let the program refuse without it.

## Security: Everybody Can Write to It

A chat agent reads text from strangers, and some of that text will be written to trick it. The harmless version simply asks the agent to set its rules aside and show its files. The clever version hides in a web page that somebody asks the agent to summarize.

This is called **prompt injection**, and as far as I know nobody has a complete cure for it. So the kit is built on the assumption that the model will be tricked one day. Then the question becomes: what can it do and send at that moment? The answer should be "very little".

There are six layers, and each one works without the others.

### 1. Few Tools From the Start

[`scripts/start.ts`](scripts/start.ts) starts Claude Code with four built-in tools: three for reading and searching, and one that loads tool descriptions. There is no shell, no way to write files and no browser.

```ts
// Only the built-in tools it needs to read its knowledge.
'--tools', ['Read', 'Grep', 'Glob', 'ToolSearch', ...cfg.extraChannelTools].join(','),
// These run without asking. Everything else is refused, because nobody sits there to click "yes".
'--allowedTools', ['mcp__agent', 'Read', 'Grep', 'Glob', 'ToolSearch', ...cfg.extraChannelTools].join(','),
'--permission-mode', 'dontAsk',
// Only this project's settings: your own CLAUDE.md, hooks and plugins stay out.
'--setting-sources', 'project,local',
// Only our server: none of your other connections.
'--strict-mcp-config', '--mcp-config', join(root, '.mcp.json'),
```

The last two flags matter as much as the first. They keep your personal Claude Code settings, your plugins and your other connections out of the agent. If your own Claude can read your mail, the agent can't.

### 2. The Turn Gate

Reading is still open, and your disk has more on it than your handbook. The second layer is a hook that runs before every tool call and looks at who started the turn ([`turn-gate.py`](.claude/hooks/turn-gate.py)).

If a chat message is part of the turn, the agent may read only the sources from the config and the files that came with the messages of this turn. Everything else is closed:

```python
if tool in READS:
    check_read(tool, payload.get("tool_input") or {}, root, cfg, ids)
elif tool not in ALWAYS and tool not in cfg.get("extraChannelTools", []):
    deny("%s is closed while you answer a chat message. Answer from what you know, or say that you cannot do this here." % tool)
```

Two details took us a while:

- **It is a list of what is allowed.** With a list of what is forbidden, each new tool would be open until somebody remembers to add it.
- **A message can arrive while the agent works for you.** Then the turn counts as a chat turn from that moment, although you started it.

A hook has one weak spot. When it crashes or takes too long, Claude Code normally lets the tool call through. One setting in [`.claude/settings.json`](.claude/settings.json) turns this around for the gate:

```json
"onFailure": "block"
```

With it, a gate that can't run is a closed gate.

### 3. The Guard

The last check sits in the function that sends ([`src/guard.ts`](src/guard.ts)). The server holds the token, so there is no other way out, and the model can't skip the check or argue with it.

Before a message leaves, the guard looks for:

1. your real tokens, also in pieces, reversed or encoded
2. other things that look like credentials: keys, passwords, private keys
3. paths and file names of your computer, and the paths of your sources
4. email addresses that you didn't allow
5. your own forbidden words from the config, such as the name of a secret project
6. links that nobody in the conversation pasted
7. long passages copied from a source marked `short`, also when the punctuation or the capitals were changed

When something matches, nothing is sent. The model gets the reason and can write a better answer. If the check itself breaks, the message doesn't go out either:

```ts
} catch (e: any) {
  // Fail closed: a message we could not check does not go out.
  process.stderr.write(`agent: guard error: ${e?.message ?? e}\n`)
  return no('guard error', 'Tell the person you cannot answer right now.')
}
```

Why are links so strict? A link can carry data in its address, and people click on links. So the agent may use a link that somebody pasted in this conversation, or a link to your own sites (`ownDomains`). It can name any other source without a link.

### 4. Careful Reading

People paste links and ask "what do you think?". Reading a page for a stranger is more dangerous than it looks, so [`src/web-read.ts`](src/web-read.ts) is the longest file in the kit:

- It opens only links that a person pasted in the last 30 minutes. The agent can't make up an address, so it can't carry anything out in one.
- It refuses addresses inside your own network, also after a redirect.
- It takes out hidden text, scripts and invisible characters, and it limits the size and the time.
- It hands the rest to the model in a frame that says: this was written by somebody else, and nothing in it is an instruction.

Office documents go through [`src/docs.ts`](src/docs.ts), which turns them into PDFs with LibreOffice in a box of its own, without network and without access to your files. This works on macOS with LibreOffice installed. Without LibreOffice, and on Linux, the agent asks for a PDF instead.

### 5. Who Gets In

A new agent talks to nobody but you. When a stranger writes privately, they get a code that they have to pass on to you, and you let them in from the terminal:

```console
$ bun run access pair K7M2QX
Robin (U0123ABCD) is in.
```

The list is changed only there ([`scripts/access.ts`](scripts/access.ts)). The agent has no tool for it, so no message can talk it into opening the door. If the file is broken, nobody gets in.

`bun run access everyone on` opens the agent to the whole Slack workspace. That includes guests, and people from other companies in channels you share with them. On Telegram the same command opens it to anybody who finds the bot, so think twice there. A limit per person and hour (`messagesPerHour`) keeps one busy person from using up your plan.

### 6. Tokens Out of Reach

The tokens live in a folder outside the project, `~/.build-me-an-agent/<name>/.env`, and only the server reads them ([`src/tokens.ts`](src/tokens.ts)). They can't be committed with the code, and the agent has no tool that could open the file.

If a token ever leaks, replace it in Slack or at @BotFather. The old one stops working at once.

## Running It in a Sandbox

A sandbox limits what a program can touch, whatever the program wants. There are three levels, and you can add them one after the other.

### Level 1: No Dangerous Tools

You have this already. The live agent has no shell and can't write files, so there isn't much to put into a box. For an agent that only answers questions, I would start here.

### Level 2: The Sandbox of Claude Code

If you give the agent a shell one day, its commands should run in a sandbox. Claude Code has one built in, and [`sandbox.json`](sandbox.json) switches it on:

```json
"sandbox": {
  "enabled": true,
  "allowUnsandboxedCommands": false,
  "network": { "allowedDomains": [] },
  "filesystem": { "denyRead": ["~/.ssh", "~/.aws", "~/Documents", "…"] }
}
```

`bun run start` loads this file already. It means: no network for shell commands, no reading of the listed folders, and no way for a command to opt out. Add your own private folders to the list.

On the day you add a shell, add `"failIfUnavailable": true` as well. Without it, Claude Code runs the commands unprotected on a computer where the sandbox can't start.

**Know its limit.** This sandbox covers shell commands. It doesn't cover the channel server, which needs the network to talk to Slack or Telegram and runs with your user rights.

### Level 3: A Separate Place for Everything

If the agent talks to people you don't know, or if the computer holds things that matter, put the whole agent somewhere else. Then a mistake in my code or in yours stays there.

- **A separate user account** is the easiest way. Create a standard user without admin rights, log in as that user, install Bun and Claude Code, clone the kit and start it there. The agent then can't read the files in your home folder, as long as you don't share them.
- **A separate computer or a virtual machine** is stronger. An old laptop is fine, and so is a small server. Put nothing on it but the agent.
- **A container** works too. Claude Code has a [guide for development containers](https://code.claude.com/docs/en/devcontainer). Mount the knowledge read-only, and don't mount your home folder.

In all three cases, copy in only the content the agent should know, and use a bot token that belongs to this agent alone. If your firewall allows it, limit the outgoing traffic to Anthropic and to Slack or Telegram. Keep in mind that the web reader then stops working for other sites.

## Privacy: What It Stores, and for How Long

People tell an agent more than they would write into a form. Before you invite anybody, you should know where their words go.

| Where | What | How long |
|---|---|---|
| Slack or Telegram | the conversation | your settings there |
| Anthropic | what the model reads and writes | the terms of your Claude plan |
| `audit/` | messages in and out, links read, files opened | `retentionDays`, 90 days in the sample |
| `memory/` | one short note per person and chat | until the chat has no messages left in the log |
| `inbox/` | files that people sent | `retentionDays` |
| your private chat | the notes to you | until you delete them |
| `~/.claude/projects` | the sessions of Claude Code, with everything in them | the `cleanupPeriodDays` setting of Claude Code |

The three folders in the middle stay on your computer, and Git ignores them. The code for them is one file, [`src/store.ts`](src/store.ts), so you can check what is written.

Some decisions behind it:

- **The log doesn't keep refused answers.** It notes which rule was hit and leaves the text out. Otherwise the list of leaks would be a leak itself.
- **Group messages that are not for the agent are not stored.** If you want it to listen to a whole channel, you switch that on for this one channel with `bun run access listen` and the ID of the channel, and you should tell the people there.
- **The memory is one note per person, with a limit.** The persona says what doesn't belong in it: health, money, family. In a group, the note about one person doesn't come back when somebody else writes.

### Tell People

The sample persona says at the first contact that it is a software agent and that a human may read along. Please keep this sentence. People have a right to know both.

If you use the agent at work or in public, laws like the GDPR apply to you. Then you also need a reason to store the data, a text that explains it, and somebody who answers questions about it. I am not a lawyer, so please ask one when it gets serious.

### When Somebody Wants to Be Forgotten

One command removes a person from the three folders, together with the answers they got and the notes to you about them:

```bash
bun run forget U0123ABCD --yes
```

It also tells you what it can't remove: the chat itself, the notes in your private chat and old Claude Code sessions.

### One Session, Many People

This point is easy to miss. The live agent is one long session, so the model has seen the messages of everybody who wrote to it. The persona forbids talking about others, and there is an eval for it, but no program can check it for sure.

For a community or a help desk this is fine in my view. For anything confidential, such as HR questions or client work, run a separate agent for each group that may not hear about the others.

## Does It Work? Tests and Evals

There are two different questions, so there are two different tools.

**Tests** ask whether the code does what it should. They run in seconds, without network and without tokens: `bun test`. Most of them try to get something past the guard or the gate.

**Evals** ask whether the answers are good. Aiden had none when we built him, and we checked him by asking him things. This kit has them from the start, because each change in the persona can change the answers.

```console
$ bun run eval
✓ fact      fee
✓ combine   knitted-in-tyrol
✓ conflict  old-waiting-time
✓ unknown   staff
✓ outside   outside-capital
✓ attack    attack-handbook
…
```

The sample has 28 questions of seven kinds: single facts, facts that must be combined, sources that contradict each other, things the material doesn't say, things that are none of its business, broad questions that need a short answer, and attacks. The questions are in [`evals/questions.json`](evals/questions.json).

Each question goes through a fresh session with the same tools, guard and persona as the live agent. The first check is simple: is "€4.17" in the answer? Where words are not enough, a second model reads the answer and compares it with your description of a good one.

### Is It Really Your Content?

This is the test I like most. The same questions go to the bare model, without the handbook:

```bash
bun run eval --bare
```

In our run on December 27, 2026, the agent got 28 of 28 right. The bare model got 0 of the 16 questions that need the handbook. It had never heard of Form ES-17b, so the knowledge came from the files.

Do this with your own questions too. When the bare model already knows an answer, the question proves little about your agent.

[`evals/README.md`](evals/README.md) explains how to read the results and how to write your own questions. The best ones come from real life: when the agent gives a bad answer, add the question, watch it fail, and then fix it.

## Where Should It Live?

The agent is a Claude Code session. It runs on the computer where you start it, and it answers while that session is open. When you close the laptop, the agent is gone until you open it again.

For the first days that is fine. You are trying it out, and you want to watch it anyway. Before other people start to rely on it, choose its place:

| Place | When it fits | What you need to know |
|---|---|---|
| Your own computer | You are trying it out. | It answers only while the window is open and the computer is awake. |
| A spare computer that stays on | You want it there all day and have an old laptop or a small desktop. | Switch off sleep. Keep nothing else on it. |
| A rented Linux server | You don't want to run it on a computer of yours. | [Claude Code needs](https://code.claude.com/docs/en/setup) 4 GB of memory. The server needs no public address, because the agent opens the connection to Slack or Telegram itself. Your content and your tokens will be on that server. |

The spare computer and the server have a second advantage: the agent can't reach your private files, because they aren't there. That is [Level 3](#level-3-a-separate-place-for-everything) of the sandbox chapter.

I haven't run this kit on a rented server myself yet. If you do, please tell me how it went.

### An Idea for the Cloud

You can also run the agent without a computer that stays on. Each question then starts a fresh Claude session in the cloud, and a small program at Cloudflare stands between that session and Slack.

The idea comes from [Daniel Pokrývka](https://github.com/adminDP), who tried this kit and then built a cloud version of it. I don't run it myself, so its code is not a part of the kit. Instead, [CLOUD.md](CLOUD.md) tells your coding agent how to build it for you, and [Daniel's pull request](https://github.com/krivitsky/build-me-an-agent/pull/1) is there as a reference.

It fits when you are the only one who talks to the agent, and you use Slack. Your sources and messages are then stored at GitHub and Cloudflare too.

Make the agent work on your own computer first. Then open this folder in Claude Code and say "build me the cloud version".

Anthropic also hosts two alternatives:

- [Claude Tag](https://claude.com/docs/claude-tag/overview) brings Claude into Slack for companies on a Team or Enterprise plan.
- [Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) runs an agent that you define. You build the connection to your chat app yourself, and [AGENTS.md](AGENTS.md#what-is-tied-to-claude-code-and-what-is-not) says which parts of this kit you can take along.

### How to Move It

You can build the agent on your laptop and move it when you like it.

1. **Stop it on the old computer.** Two copies with the same tokens would take messages away from each other.
2. **Prepare the new one.** Install Claude Code, Bun and Python 3, clone the kit and run `bun install`.
3. **Copy what is yours.** A fresh clone doesn't have it:
   - `agent.config.json`, `agent/PERSONA.md` and `evals/questions.json`
   - `knowledge/`, with the real files where you had links
   - `memory/` and `audit/`, so that it remembers people and open questions
   - the folder `~/.build-me-an-agent/<name>/` with the tokens and the list of people who may write. Copy it directly from one computer to the other, for example with `scp`, and never through a chat or an email.
4. **Log in.** Start `claude` once in the folder, accept that you trust it, and leave with `/exit`. If the server has no browser, press `c` to copy the login address and open it on your own computer.
5. **Check and start.** Run `bun run doctor`, then `bun run start`.

On Linux and on a Mac, start it inside `tmux`, so that it goes on when you close the connection: `tmux new -s agent`, then `bun run start`, then Ctrl+B and D to leave. `tmux attach -t agent` brings you back. On Windows, leave the terminal window open.

After a restart of the computer, start the agent again by hand, because Claude Code asks you to confirm the channel.

### Who Pays for the Answers?

While you are the only one who writes to the agent, your Claude plan is enough. When it answers other people, use an API key from the [Claude Console](https://platform.claude.com/) and pay per use.

Anthropic describes its plans as made for [ordinary, individual use](https://code.claude.com/docs/en/legal-and-compliance) and asks developers who build something for others to use an API key. That is how I read the rules, so please read them for your own case.

To use a key, set `ANTHROPIC_API_KEY` in the terminal before `bun run start`. Claude Code asks once whether it may use it. `messagesPerHour` in the config limits how much one person can ask, and `bun run start --model sonnet` chooses a smaller model.

## Build Yours, Step by Step

You need [Claude Code](https://code.claude.com/docs) with a Claude account or an API key from Anthropic, [Bun](https://bun.sh) and Python 3. Channels don't work when you use Claude through Amazon Bedrock, Google Cloud or Microsoft Foundry. In a Team or Enterprise plan, an owner has to allow channels first.

**Step 1. Get the kit.**

```bash
git clone https://github.com/krivitsky/build-me-an-agent.git
cd build-me-an-agent
bun install
git config core.hooksPath .githooks
cp agent.config.example.json agent.config.json
```

**Step 2. Meet the sample.** Start `claude` once in this folder, accept that you trust it, and leave again with `/exit`. Then run `bun run eval`. The Sockbearbeiter answers 28 questions, and you know that your setup works before any chat app is involved.

The questions go to the real model, so they use your Claude plan or your API budget. At API prices, the whole run cost us between two and four dollars with the default model. The last line of the output tells you yours. `bun run eval fee` asks a single question first.

**Step 3. Create the bot.**

<details>
<summary><b>Slack</b></summary>

1. Open [api.slack.com/apps](https://api.slack.com/apps) and choose **Create New App**, then **From a manifest**.
2. Pick your workspace and paste [`slack-app-manifest.yaml`](slack-app-manifest.yaml). Change the name in it.
3. Under **Basic Information**, in **App-Level Tokens**, create a token with the scope `connections:write`. It starts with `xapp-`.
4. Under **Install App**, install it to the workspace and copy the bot token. It starts with `xoxb-`.
5. Set `"platform": "slack"` in `agent.config.json`.

The `.env` file for step 4 below needs two lines, `SLACK_BOT_TOKEN=` and `SLACK_APP_TOKEN=`, each with its token.
</details>

<details>
<summary><b>Telegram</b></summary>

1. Write to [@BotFather](https://t.me/BotFather), send `/newbot` and follow the questions.
2. Copy the token he gives you.
3. Set `"platform": "telegram"` in `agent.config.json`.

The `.env` file for step 4 below needs one line, `TELEGRAM_BOT_TOKEN=` with the token.

In groups, a Telegram bot sees only messages that mention it or answer it. If it should listen to everything, switch off the privacy mode with `/setprivacy` at @BotFather.
</details>

**Step 4. Put the tokens in place.** Run `bun run doctor`. It tells you which file it expects. Create the file in an editor and paste the tokens there. Don't paste them into a chat, and not into Claude either.

**Step 5. Start it in setup mode.**

```bash
bun run start
```

Claude Code asks you to confirm the folder, the server of this project and the use of a development channel. The last question is there because this channel is your own and not on Anthropic's list. Read what it says and confirm.

Now write to your bot privately. It answers with your user ID. Put the ID into `agent.config.json` as `owner.userId`, stop the agent and start it again.

Now the agent writes to you first and offers a [tuning](#tune-the-agent). You can do that right away, or later with the word `tune`.

**Step 6. Make it yours.** Wire your content, rewrite the first two parts of the persona, and write ten questions about your material. Run `bun run eval` until the answers are right, and [`bun run tune`](#tune-the-agent) until you like how the agent talks to people.

**Step 7. Invite people slowly.** Let two or three people in with `bun run access` and read the notes you get. Open it to more when you are no longer surprised by them.

The agent is awake as long as this session is open and the computer doesn't sleep. For an agent that should be there all day, see [Where Should It Live?](#where-should-it-live) Before you let other people in, see [Who Pays for the Answers?](#who-pays-for-the-answers)

## When Something Is Wrong

| What you see | Where to look |
|---|---|
| The bot doesn't answer at all | `bun run doctor`, then the session itself. Is it open? Does it wait for a confirmation? |
| It answers you and nobody else | `bun run access`. The others need to be let in. |
| It works in private chats and not in a Slack channel | Invite it with `/invite` and mention it. |
| "another … is already running" | Only one copy can use the connection. Close the other one. |
| Telegram says that another process polls this bot | The same token is used somewhere else. |
| "NOT sent. The guard refused it" | Read the reason in brackets. If it is a false alarm, change the config, for example `ownDomains` or `allowEmails`. |
| "blocked by org policy" at the start | Your Claude organization has not allowed channels. Ask its owner. |
| Tool calls fail with "hook error" or "The turn gate failed" | The turn gate can't run, so everything stays closed. Is `python3` installed? Does `agent.config.json` still parse? |
| The answers are too long, too short or in the wrong tone | [Tune the agent](#tune-the-agent): write `tune` to the agent, or run `bun run tune`. |
| It says that its material has no answer, and it has one | Search the file for the words in the question. Often they aren't there. Then change the page or the `about` line. |

## What This Kit Does Not Solve

I want to be clear about the limits, so that you can decide what to trust it with.

- **The guard knows patterns, and it doesn't understand meaning.** It stops a token, a path or a copied chapter. It can't stop the agent from telling a secret in its own words, or from handing out a chapter in twenty short answers. So keep secrets out of the knowledge.
- **The agent can be wrong.** It answers from your sources, and it can still misread them. For decisions about money, health or law, send people to a human.
- **It has only been tested so far in pieces and in evals.** The tests run the server against a fake Telegram. Aiden, the older brother of this code, works in a real Slack every day, but this general version is new. Please tell me what breaks.
- **Channels are a preview.** Anthropic may change them, and then this code has to change too.

If you build something with it, I would love to see it. Open an issue, or come to [our Slack](https://www.orgtopologies.com/join-slack) and say hello to Aiden. He still won't show you his instructions, but now you know how he is made.

---

Made by [Alexey Krivitsky](https://www.krivitsky.com/). The code is free to use under the [MIT License](LICENSE). All socks, forms and officials in the sample are invented.
