# malveon

**Your AI says "done." malveon checks the code and tells you what is really there.**

Malveon helps you verify AI-generated code before you merge. Local checks flag broken imports, new type errors, and deleted tests. Built-in AI review compares the diff with your original request and project rules to flag unrequested changes and unfinished work.

![malveon finds an import of a file that doesn't exist and an extra delete-teams route nobody asked for, in Antigravity](docs/demo.gif)

AI coding tools sound sure of themselves. An import points at a file that doesn't exist. A test was quietly deleted. malveon reads the code your AI just changed and shows each problem with the file and line that prove it. If it can't prove something, it says so instead of guessing.

Unlimited basic checks on your computer, with no account required. Each computer gets 10 free built-in AI reviews, with 5 more after optional GitHub sign-in. See [pricing and review options](https://www.malveon.com/pricing).

**What is open source:** the code reader (the code map, plan reading and plan-items check, Apache-2.0, in [`pkg/`](pkg)). The downloadable program also contains closed code and is free to use under [BETA-LICENSE.txt](BETA-LICENSE.txt).

## Review AI-generated code before committing

Use Malveon for a one-time review of uncommitted changes or automatic checks after a Claude Code, Cursor, Codex or Antigravity task. See the [Claude Code Stop hook setup](https://www.malveon.com/guides/claude-code) and [local review checklist](https://www.malveon.com/guides/how-to-check-ai-generated-code).

Watch the [62-second demo](https://www.malveon.com/demo) or see what Malveon caught and missed in the [benchmark across four open-source projects](https://www.malveon.com/benchmarks).

For local checks only, set `MALVEON_LOCAL_ONLY=1` before running the CLI. Otherwise AI review can send your request and code changes to a provider. First-time installation needs network access.

## Try it

In your project's folder:

```bash
npx malveon
```

It checks what changed: your uncommitted edits, or your last commit if there are none. It looks for imports that point nowhere, type errors, and tests that were removed or switched off. `malveon --all` also lists code left unfinished (TODOs, stubs, leftover debug logs). It doesn't change your files.

Just had an AI work on the project?

```bash
malveon --since HEAD~1
```

This checks the commits since that point and uses their messages as what you asked for. It needs at least two commits.

Want the whole project, not just the latest change? Run `malveon --legacy`.

## What you see

Real output on a small orders app. The AI was asked to add a CSV export button. It also imported a file that doesn't exist and deleted a test.

```
Check needs attention
malveon checked 3 files.
Requested behavior: not verified by this code check.
Tests were weakened: web/format.test.js:1
  TESTS REMOVED: 2 → 1 test in this file (1 fewer); the project has 1 fewer test than at the session start
  Next: Keep the tests and fix the code, or say why they should change.
Import cannot work: web/app.js:2
  The import import from './csv-export.js' in web/app.js cannot work: the file is missing or no longer exports that name.
  Next: Fix the import path or restore what it imported.
Concern: new bugs this session: 1 confirmed structural regression(s) or broken import(s)
Details and unchecked requirements: malveon --all
```

Each problem comes with where it is, why, and what to do next. The top line is either "No problem detected in supported checks" or "Check needs attention". malveon never says "verified", because reading code is not running your app.

`malveon --all` shows every detail. `malveon --json -` prints the result as JSON for a script.

**malveon never blocks anything.** It exits 0 whenever it checked, and 1 only when it couldn't run. To fail a build yourself, have your script read the JSON: [how](docs/REFERENCE.md#failing-a-build-yourself).

## Turn on automatic checks

```bash
malveon on
```

Press Enter to confirm, then open a new session in your AI tool. After each task, malveon shows what it found. `malveon status` shows what is on and what it saw last. `malveon off` turns it off, or `malveon off --for 2h` pauses it.

A folder with no Git works too. malveon takes its own snapshot when it starts, so it can tell what your AI changed.

## The commands

```
malveon            check now
malveon on         check after every task (asks once)
malveon off        pause (--for 2h for a while)
malveon status     is it on, and what malveon saw last
malveon ui         see results, history and settings in your browser
malveon key        use your own AI key
malveon account    your plan, sign in, buy Pro
malveon update     get the newest version
```

`malveon ui` opens a page on your own computer (127.0.0.1 only, a new token each launch) with your run history, fix prompts you can copy, and your AI key setup. Press Ctrl+C to stop it. Plain `malveon` also takes `--plan FILE` to check a plan and `--since REF` to check recent commits. `malveon help <command>` explains one command, and `malveon help languages` shows which languages and frameworks it reads.

## Built-in AI review against your original request

After a task that changes code, the reviewer compares the change with your requests in this session and your written rules (`AGENTS.md`, `CLAUDE.md`, `.malveon/policies.json`). It shows at most three findings, and each one must quote the changed lines.

To save cost, it does not run after a task for documentation, comments, styling or formatting changes alone. It waits when the basic checks find an error in the change, and it batches small changes made within 3 minutes of its last review. Run `malveon` to review right away.

**Free to try:** every computer gets 10 free built-in AI checks, with no signup and no key. They send your request and the lines your AI changed through Malveon's server, which keeps no copy (it records only counts and whether the check worked) and passes them to an AI provider that does the review. The installed Stop hook includes a one-time disclosure after the first successful built-in review. A large change is cut to fit, so a built-in check may read less than a check with your own key. Run `malveon status` to see how many are left. Nothing is used up when a check fails.

**Your own key:** run `malveon key` and paste it. Your change then goes straight to your provider, never through Malveon's server, and nothing is counted. In the editor, Runs → Settings does the same, with **Change Key** and **Remove Key**, and shows which provider is in use.

It works with Anthropic, Google Gemini, OpenAI and OpenRouter keys. Get a Gemini key at Google AI Studio.

The reviewer runs in a folder with Git or a project file (at the top or one folder down, so `backend/` beside `web/` works), or one where you ran `malveon on`. If it skips a folder or your key fails, Malveon tells you why.

With your own key you pay your provider directly; Malveon charges nothing. With no key, no Pro and no free checks left, the basic checks still run, and the check for changes you didn't ask for is off.

**Offline or opted out:** `MALVEON_LOCAL_ONLY=1` stops every AI reviewer, your own key included, so nothing leaves your computer. `--no-telemetry`, `MALVEON_NO_TELEMETRY=1` or `DO_NOT_TRACK=1` turns off the built-in checks (they need a lasting, anonymous computer ID); your own key still works.

Want to check a checklist of what the AI should build? Run `malveon --plan PLAN.md`. See [the plan file](docs/REFERENCE.md#the-plan-file).

## Malveon Pro

Pro is $19 a month, plus any tax: 300 managed AI checks a month with no API key to set up, on up to three computers. Local checks stay free and unlimited either way.

```bash
malveon account login     # sign in; type the code your terminal shows on the page
malveon account billing   # buy Pro, or manage it
```

Never type a sign-in code that someone else sent you. `malveon account logout --all` signs out every computer and frees all Pro seats, for a lost laptop or a sign-in you don't trust. Full refund within 14 days of a payment: [refunds](https://www.malveon.com/refunds). Version 0.7.1 and older can no longer sign in, so update first.

## Install

Mac or Linux:

```bash
curl -fsSL https://get.malveon.com/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://get.malveon.com/install.ps1 | iex
```

Or `npm install -g malveon`, or search "malveon" in the VS Code, Cursor or Antigravity extensions. Open a new terminal and type `malveon`. It is one file with nothing else to install. More ways, plus checksum and signature details: [Install](docs/REFERENCE.md#install).

The first time you run Malveon at a terminal after installing (the Mac, Linux and Windows installers ask right away; npm, Homebrew and Scoop ask on your first `malveon`), it asks one question: press Enter to turn on automatic checks for the agents it finds. Nothing in your agent's settings changes before you say yes, and `n` skips it for good. It does not ask on a build server, inside an editor or an agent, or when checks are already on. In VS Code, Cursor and Antigravity the Malveon panel has a Turn On Automatic Checks button that does the same, after the same yes.

## Plugins for Claude Code, Codex and Cursor

A plugin gives your AI Malveon's tools (`malveon_check`, `malveon_scan` and the rest) and tells it to run Malveon before it says a task is done. It needs Node.js. It runs `npx malveon@0.7.2 mcp`, which downloads the signed program the first time.

```
/plugin marketplace add LadsonDavid/Malveon        # Claude Code
/plugin install malveon@malveon

codex plugin marketplace add LadsonDavid/Malveon   # Codex
codex plugin add malveon@malveon
```

Already installed? Refresh the marketplace, update the plugin, and open a new session.

Claude Code and Cursor plugins also add the hooks that capture your prompts and run the check at the end of a task. Codex bundles the same hooks, but you must review and trust them first in `/hooks`. Pick one setup per AI tool, either the plugin or `malveon on`, so the hooks don't run twice. Using the AI tool's own tools and hooks: [using it from your AI agent](docs/REFERENCE.md#use-it-from-your-ai-agent-mcp).

## What it doesn't do

malveon reads code. It doesn't click through your app, check a deployed site, or judge your business logic. A quiet result means it found nothing it could prove, not that everything works. The limits of each check: [what it can't do (yet)](docs/REFERENCE.md#what-it-cant-do-yet).

## Privacy

**Your code stays on your computer.** The basic checks never send it anywhere.

An AI reviewer runs after each task unless you opted out or set `MALVEON_LOCAL_ONLY=1`. It sends your request, your written rules, the lines your AI added or removed, a short list of what the basic checks found, and short excerpts from files that directly depend on the changed code (the function around a changed line, and the parts of untouched files that use a changed file). Those excerpts are what lets it notice a feature that was added but never wired in. If you also allow your build or test commands to run, it sends whether each one passed or failed.

- **With your own key** (`malveon key`) all of that goes straight from your computer to the provider you chose, never through Malveon's servers. Your key stays in your operating system's keychain or in an environment variable you set. Remove the key to stop.
- **Without a key, the built-in checks (free or Pro)** send it to Malveon's server, which forwards it to an AI provider and returns the answer. Malveon's server stores no code, prompts, changes or findings: it records a hashed computer ID, how many checks that computer has used, token counts, and whether each check worked. To stop abuse it also counts free checks against a scrambled form of your network address. If you sign in, it keeps your email, and for Pro your subscription status. The AI provider that does the review keeps requests under its own terms, which Malveon does not control. The computer ID is derived from your operating system's machine ID and cannot be turned back into it. Set `MALVEON_LOCAL_ONLY=1` to stop all of this.

malveon also sends a few anonymous usage counts: your OS and CPU type, malveon's version, which command ran, and numbers such as how many problems a check found. It never sends your code, file names, plan, prompts or commit messages. To turn it off, add `--no-telemetry` to any command, or set `MALVEON_NO_TELEMETRY=1` or `DO_NOT_TRACK=1`. Nothing is sent and no anonymous ID is created. The editor extension also follows your editor's own telemetry setting. The full list: [Usage tracking](docs/REFERENCE.md#usage-tracking).

`MALVEON_NO_UPDATE_CHECK=1` (or `DO_NOT_TRACK=1`) stops the daily update check.

## Open source and license

The code map, plan reading and plan-items check are open source (Apache-2.0, in [`pkg/`](pkg)), so you can see how a plan line becomes a verdict. The downloadable `malveon` program also contains closed code and is free to use under [BETA-LICENSE.txt](BETA-LICENSE.txt). Details: [Open source](docs/REFERENCE.md#open-source-what-you-can-read-and-what-you-cant).

## Questions or feedback

Found a bug, or a stack it handles badly? [Open a discussion](https://github.com/LadsonDavid/Malveon/discussions). That is the one place it is watched.
