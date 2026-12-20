# AI-OS

A personal AI agent that operates a real Windows PC. You type or speak, and it opens apps, works in your browser, sends messages, creates files and runs reminders.

I built two versions to compare two designs:

| Version | Brain | Design |
|---|---|---|
| **Jarvis-Claude** | Claude Code CLI | One agent with 35 tools, served by my own Python MCP server |
| **Jarvis-Ultron** | OpenAI Responses API | A planner that delegates to specialist agents for files, browser, desktop, research and messaging |

> The full source is private because this is becoming a product. I'm happy to walk through the code in an interview.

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

The model decides what to do. My Python code does it. The model's own shell and file-writing tools are switched off, so it can only change the computer through tools I wrote.

## Measured results

The same Windows Settings task, before and after optimisation:

| | Before | After |
|---|---|---|
| Model calls | 20 | 12 |
| Tokens re-read | 618k | 357k |
| Time | 53 s | 41 s |

Other results:
- The prompt sent on each turn went from about 55.6k to 22k tokens.
- A follow-up request that uses a tool took 3.7 s with a warm process, against 6.5 s or more with a new one.
- 394 automated tests.

These were measured on one PC, so treat them as examples, not benchmarks.

## Engineering decisions

- **The step limit lives in the tools, not the prompt.** One request once took 107 model calls. A model can miscount or ignore an instruction, so the tool layer counts each call and pauses at 40 to ask the user. A "Max" mode removes the limit.
- **Numbered controls instead of guessed pixels.** Windows UI Automation finds the real buttons, each gets a number on the screenshot, and the model picks a number.
- **No repeated actions after a crash.** A failed request is retried only if nothing had been done yet, so a message is never sent twice.
- **Permanent rules must come from the user.** A rule is saved only if the user's own recent words support it, which filters out instructions planted in web pages.
- **A silent microphone is proved, not guessed.** Noise suppression makes a working mic look dead in a quiet room, so the app switches only when another mic hears sound and the chosen one does not.

## Known limits

- The safety checks are pattern-based. They are not a sandbox, so the app also has a live activity feed and a STOP button that ends every running process.
- It works turn by turn, so it is not a real-time voice model.

## Tech

Python, FastAPI, WebSockets, Model Context Protocol, Claude Code CLI, OpenAI Responses API, SQLite, BM25 and embedding search, Windows UI Automation, Playwright, openWakeWord, faster-whisper

## Contact

Jonnalagadda Nagasai · https://www.jonnalagaddanagasai.me
