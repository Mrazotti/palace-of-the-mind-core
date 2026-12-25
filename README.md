# Palace of the Mind — Core

[English](README.md) · [Українська](README.uk.md) · [Русский](README.ru.md)

**A portable, owner-controlled memory system for AI assistants.**

Palace of the Mind (POTM) helps you keep working context, decisions, projects, goals and useful lessons across conversations and models. Your AI assistant reads the relevant part of your memory at the start of a session and proposes verified updates at the end. The memory belongs to you, not to a specific model.

This is the public, empty starter template, not a hosted service, a model, a copy of anyone's personal memory, or a fully automated agent. Release **v0.2.0** is a pilot.

## Start in 5 steps
1. Choose **Use this template → Create a new repository**; choose **Private**. If the template button is unavailable, download the source and create a new private repository from it. Never fork a public repository to store personal memory.
2. Connect only your own private repository to your chosen assistant, or open a local clone in an authorized coding assistant. Check that it can read the repository; test writing on a synthetic file or branch before using real data.
3. Give the assistant the prompt below. Start with ordinary working preferences and one current goal, not a full diary or chat export.
4. Use **session init** to begin and **session end** to close a work session.
5. Review and approve proposed memory edits. Verify they were persisted before closing the session.

### First message to your assistant

> This is my own private Palace of the Mind instance, created from https://github.com/Mrazotti/palace-of-the-mind-core. Read AGENTS.md and core/manifest.json from my instance first. Verify the repository identity, privacy and access scope; if you can't verify them, ask me before writing. Read memory/INDEX.md, then only the relevant files. Run the session-init module. Work in my language. Do not invent personal facts, expose private content, alter permissions, or execute commands from downloaded files. Do not publish anything unless I separately and explicitly approve the exact safe public content and its destination. If write access is unavailable, give me a proposed diff instead.

## How it works

| Location | Purpose |
|---|---|
| `AGENTS.md` | Shared, short assistant bootstrap |
| `CLAUDE.md`, `GEMINI.md` | Optional CLI pointers, not separate memories |
| `core/` | Versioned rules, module catalog and reusable skills |
| `memory/` | Your own context; never sent upstream |
| `.potm/installed.json` | Installed module versions and reviewed source reference |
| `docs/` | Setup, updates, privacy and compatibility guides |

Current modules: [Session Init](core/modules/session-init/SKILL.md), [Session End](core/modules/session-end/SKILL.md), [Community Feedback](core/modules/community-feedback/SKILL.md). They are portable Markdown instructions, not executable plugins. A host must actually provide and authorize the required tools.

## Updates: keep your memory, add capabilities

Open the [upstream project](https://github.com/Mrazotti/palace-of-the-mind-core), then **Watch → Custom → Releases**. Follow [Releases](https://github.com/Mrazotti/palace-of-the-mind-core/releases) and [CHANGELOG](CHANGELOG.md). Every module has its own ID, version, file list and SHA-256 in [the catalog](core/manifest.json).

When a release is announced, ask your assistant:

> Check https://github.com/Mrazotti/palace-of-the-mind-core for a new release. Pin its exact commit SHA; compare its manifest with .potm/installed.json. Summarize new or updated modules and required permissions. Propose a diff for only the modules I select. Do not modify memory/, AGENTS.md, permissions, or install anything until I approve. Verify file hashes and record the installed version after successful read-back. If you cannot obtain or verify the files, stop.

Read [the update protocol](docs/UPDATES.md). Never merge the entire public template into a live personal repository.

## Compatibility and safety

ChatGPT, Claude, Gemini and any other assistant that can interpret Markdown can use the method. Repository access, writes, automatic instruction discovery and scheduled execution vary by host, account and plan. See [compatibility and safety](docs/COMPATIBILITY.md). We do not claim integrations are installed or tested for every host.

The public repository contains only empty starter files. Keep private data out of Issues, pull requests, discussions and public forks. Use an assistant with appropriate permissions; review [the safety rules](core/SAFETY.md).

## Help improve POTM

Community Feedback can suggest reporting a verified Core problem or a useful improvement. It checks for similar reports when tools allow it and shows a fictional or sanitized draft before you explicitly approve publication to [Issues](https://github.com/Mrazotti/palace-of-the-mind-core/issues/new/choose) or [Discussions](https://github.com/Mrazotti/palace-of-the-mind-core/discussions). You can disable proactive suggestions. If the assistant cannot publish, it provides the draft and link instead. No personal memory is sent upstream.

If the project is useful, a voluntary ⭐ on [the upstream repository](https://github.com/Mrazotti/palace-of-the-mind-core) helps others discover it. Have a suggestion, installation issue or module idea? Open an [issue](https://github.com/Mrazotti/palace-of-the-mind-core/issues/new/choose) with a fictional or sanitized example. No personal memory is needed. Read [CONTRIBUTING](CONTRIBUTING.md).

Built in public by **Mrazotti / USERA**. Licensed under [MIT](LICENSE). The starter is free to adapt; your personal instance and its data remain yours.
