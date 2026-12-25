# AshenAI

**A local AI harness for Windows.** AshenAI runs capable language models on your own PC and gives them the tools, planning and supervision they need to complete real work: agentic tasks, computer use, web research, document handling, image generation, and an always-on assistant called Shen.

Models, chats and files are stored on your computer.

## What makes it a good harness

Most agent software is designed around large cloud models and expects the model to manage itself. AshenAI is designed around models that fit on a home PC, and puts the discipline in the software instead.

- **Completion is checked, not claimed.** The model saying "done" isn't enough. AshenAI tracks each requested outcome, runs your project's own tests where it can, feeds failures back to the model, and compares the final reply with the steps that really ran before you see it.
- **It gets unstuck.** Repeated steps, stalled progress and malformed tool calls are detected in code. The model is steered back with the specific problem, or the run pauses with an explanation and can be continued from where it stopped.
- **Long jobs survive.** The plan, changed files and test results are kept outside the conversation, so they aren't lost when older messages are condensed, the run is paused, or AshenAI is closed.
- **Permissions are enforced by the app.** Whether a step needs your approval is decided in code rather than left to the model's judgement, and text from web pages, files and apps is treated as data, not instructions.
- **Edits are reversible.** File changes are recorded, and Undo keeps newer edits you made elsewhere in the same file.
- **Tuned for modest hardware.** The recommended model is split between a 6 GB graphics card and system memory using settings measured on that hardware.
- **One harness for everything.** Coding, documents, research, the browser, desktop apps and Shen share the same model and tools, instead of needing a separate app for each.

## Shen, an assistant that works in the background

Most assistants wait for a prompt. Shen follows the things you tell it about and contacts you when something changes.

- **Monitoring:** follow a trip, a hobby, a product or a deadline. Shen searches in the background and reports only what is relevant.
- **Reminders and reports:** one-off reminders, recurring checks and scheduled weather reports.
- **Sourced updates:** updates link to their sources, and Shen says when it could not confirm something.
- **Low impact:** background work runs only while the PC is idle, and gives way when you return.
- **Widgets:** ask for a countdown, a moon phase or your next deadline, and Shen builds a live card for it.
- **Adjustable:** set rules in plain language, such as "message me less" or "nothing about crypto". Any chat can be hidden from Shen.

Shen shares the model you already have installed and is off until you enable it.

## Agentic work

Work mode is built for multi-step tasks. Choose a folder, describe the result you want, and AshenAI plans and carries it out.

- Create, edit and refactor code, run it, read the errors and fix them.
- Read, compare and organise files, and produce documents and spreadsheets.
- Research a topic online and cite the pages used.
- Generate images partway through a job and use them in the result.
- Schedule check-ins, so a job is picked up again at a set time.

Every step is visible while it runs. File edits can be undone, and each job is limited to its folder until you allow wider access. Running commands and code requires that wider access.

## Computer use

AshenAI can operate your PC directly. It reads the screen, moves the pointer, clicks and types in ordinary Windows apps, and can combine this with its own built-in browser in one task.

- **Off by default.** Enable it in **Settings → Plugins → Computer use**, then approve it in each chat.
- **Asks at sensitive steps**, such as sending, deleting, paying, installing or signing in.
- **Controllable.** An "always allow" setting skips most questions, with its own warning, and is off unless you choose it.
- **Interruptible.** Press Esc in any app to stop. Touching the mouse or keyboard pauses it.

Computer use is an early feature and can make mistakes. It may misread the screen, press the wrong control, or fail to recognise a risky step. Watch it while it works, and start with tasks that are easy to reverse.

## Built-in tools

| Tool | What it does |
| --- | --- |
| **Browser** | Tabs beside each chat that both you and AshenAI can use |
| **Web search** | Searches and reads public pages, with sources |
| **Office** | Creates and edits Word documents, spreadsheets and PDFs |
| **Documents** | Searches files you attach and cites the page |
| **File organiser** | Sorts folders by content and finds duplicates, with a review before anything changes |
| **Calculator** | Exact arithmetic, equation solving and unit conversion |
| **Offline wikis** | Wikipedia and other references, searchable without internet once downloaded |
| **Studio** | Creates, edits and upscales images locally |
| **Read aloud** | Speaks replies using a local voice |
| **Outside tools** | Connects other apps through MCP (experimental) |

Some tools need an extra download or have to be enabled in Settings → Plugins.

## Privacy and control

Language and image models run locally. Data leaves your PC only for features that need the internet: search queries go to a search provider, websites see the visits AshenAI makes, and connected apps receive what you approve. With those features off, chat works without a connection.

AshenAI asks before installing software or downloading files as part of a job, and states what it wants to do and why. Some permissions can be set to "always allow". Those carry more risk and are off by default.

## Requirements

| | |
| --- | --- |
| **System** | Windows 10 or 11, 64-bit |
| **Memory** | 8 GB for the smallest model. 16 GB with a graphics card, or 32 GB without one, for the recommended model |
| **Storage** | About 10 GB for the smallest model, 40 GB for the recommended one. An SSD is strongly recommended |
| **Internet** | For setup and downloads. Afterwards only for features that use the web |

**Settings → Models** reads your hardware, marks the model that suits your PC, and shows how each one would fit before you download anything.

| Graphics | What to expect |
| --- | --- |
| **NVIDIA**, GTX 900 series and newer | Used automatically for chat and images. Developed on an RTX 3060 laptop with 6 GB; other cards use the engine's own memory fitting |
| **AMD Radeon** | Chat uses the card through Vulkan after a check at first use, and moves to the processor if that fails. Not yet tested on real hardware |
| **Intel Arc** cards | The same as AMD. Not yet tested on real hardware |
| **Built-in graphics or none** | Chat runs on the processor. It works, but slowly |

Image generation without an NVIDIA card runs on the processor and is very slow.

**Recommended model: Qwen4 35B-A3B**, a mixture-of-experts model with a 64K context window that can also read images. It shares its work between the graphics card and system memory, so it runs on cards far smaller than the model itself. The first reply after loading takes longer than the ones after it, and performance drops when memory is low. For lighter systems there are **Qwen 3.5 9B** and **4B**.

Local models are less capable than the largest cloud models and can be confidently wrong. Check important results.

## Install

1. Download `AshenAI_<version>.zip` from the [latest release](https://github.com/ashen-ap/AshenAI/releases/latest).
2. Extract it to a normal folder, such as `Documents\AshenAI`. Avoid Program Files, and don't run it from inside the ZIP.
3. Run `Start AshenAI.bat`.

If Windows shows a warning, right-click the ZIP before extracting, choose **Properties → Unblock**, and extract it again. A short tour introduces the app, then you choose a model to download.

**Web search:** for regular use, add your own [Tavily](https://app.tavily.com) key, which covers 1,000 searches a month on its starter plan. Turn on Internet in a chat and open **Search settings**. Without a key, search is limited to a few tries a month.

**Updates:** AshenAI installs signed updates from **Settings → Updates** and keeps your chats, settings and models.

## Project status

AshenAI is in active development, and the release notes list what hasn't been tested yet. Computer use is an early feature, and outside tools are experimental. A companion iPhone app with an end-to-end encrypted connection is in private testing and not yet available. Optional "abliterated" models, which refuse fewer requests, are labelled as such.

AshenAI's source code isn't public yet, but the plan is to open source it in the future. For now, this repository hosts the releases.

Report problems in [Issues](https://github.com/ashen-ap/AshenAI/issues). Reports from AMD, Intel and other NVIDIA cards are especially useful: include the card, the amount of memory and the message under **Settings → Models**.
