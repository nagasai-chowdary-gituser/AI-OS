# AI-OS

**A personal AI agent that operates a real Windows PC.** You type or speak, and it opens apps, works in your browser, sends messages, creates files and runs reminders.

> [!IMPORTANT]
> **The full source code is not public.** I'm developing AI-OS into a product I plan to sell, so this page covers the architecture, results and design decisions instead. I'm happy to walk through the code in an interview.

## Four things worth knowing

1. **Its permanent memory is designed to resist prompt injection.** A web page or email can trick an agent into saving a fake rule. Here, a permanent rule is saved only if the user's own recent words support it.
2. **Its limits are in code, not in the prompt.** One task once took 107 model calls. Instead of asking the model to "use fewer steps", the tool layer counts every action, pauses after 40 and asks the user. The model can't miscount or ignore it. A "Max" mode removes the limit.
3. **It is built not to repeat an action after a crash.** A blind retry could send the same message twice. A failed request is retried only if nothing had been done yet. Otherwise the failure is reported to the user.
4. **It is measured, not guessed.** I found that 2 tasks had used 86% of one evening's tokens, then fixed the cause. The same test job now needs 40% fewer model calls.

## It picks the fastest way to do each job

A common design for computer-use agents is a loop: take a screenshot, guess where to click, repeat. Jarvis, the agent inside AI-OS, uses the screen only when nothing faster works.

| Way | Example | Why |
|---|---|---|
| **1. No AI call** | "Open Chrome", "battery?" | Instant, 0 tokens |
| **2. One direct action** | "WhatsApp Asha I'm late" | Finds the chat, checks the name, sends and confirms in one call |
| **3. Write code** | "Make a PowerPoint on solar energy" | Builds the file directly, without clicking through menus |
| **4. Use the screen** | An app with no shortcut | Doesn't need a special tool for that app |

- **Real buttons, not guessed pixels.** It reads the controls from Windows UI Automation and numbers them on the screenshot. The model says "press 7", and Jarvis presses that exact control.
- **Several actions in one call.** Click, type and press Enter go together, and the new screen comes back with the result.
- **The user's own apps.** It works in the Chrome profiles, WhatsApp and Gmail that are already logged in, with no separate accounts.
- **A warm process.** The model process stays alive between requests, so follow-ups start faster.
- **One conversation everywhere.** Typing, voice and the mini chat share the same conversation.

## How Jarvis-Claude works

```mermaid
flowchart TD
    A[Voice, main window, mini chat, scheduler] --> B[Orchestrator]
    B --> C{Safety gate}
    C -->|deletion or payment| X[Refused]
    C -->|simple command| F[Fast path: no model call]
    C -->|needs reasoning| D[Claude Code: warm process]
    D -->|tool call| E[My MCP server: 35 tools]
    E --> G[Windows apps, browser, WhatsApp, files]
    B --- H[(SQLite: memory, history, jobs)]
```

The model decides what to do, and my Python code does it. The model's built-in shell and file-writing tools are switched off, so every change to the computer goes through a tool I wrote. One of those tools runs Python that the model writes, after checking the code for deletions and payments.

## Measured results

The same Windows Settings task, before and after optimisation:

| | Before | After | Change |
|---|---|---|---|
| Model calls | 20 | 12 | 40% fewer |
| Tokens re-read | 618k | 357k | 42% fewer |
| Time | 53 s | 41 s | 23% faster |

- The prompt sent on each turn went from about 55.6k to 22k tokens.
- A follow-up request that uses a tool took 3.7 s with a warm process, against 6.5 s or more with a new one.
- The project has 394 automated tests.

These were measured on one PC, so treat them as examples, not benchmarks.

## Two versions, two designs

I built two versions to compare the approaches:

| Version | Brain | Design |
|---|---|---|
| **Jarvis-Claude** | Claude Code CLI | One agent with 35 tools, served by my own Python MCP server |
| **Jarvis-Ultron** | OpenAI Responses API | A planner that delegates to specialist agents for files, browser, desktop, research and messaging |

Unless it says otherwise, this page describes Jarvis-Claude.

## Known limits

- **The safety checks are pattern-based, not a sandbox.** Code the model writes runs with the user's own Windows rights. The app has a live activity feed and a STOP button that ends every running process. OS-level isolation is planned, not built.
- **It works turn by turn**, so it is not a real-time voice model.

## Tech

Python, FastAPI, WebSockets, Model Context Protocol, Claude Code CLI, OpenAI Responses API, SQLite, BM25 and embedding search, Windows UI Automation, Playwright, openWakeWord, faster-whisper

## Contact

Jonnalagadda Nagasai · https://www.jonnalagaddanagasai.me
