# Assistant compatibility

This project uses ordinary Markdown and JSON. It does not bundle a language model, require paid APIs, or install connectors.

| Host | Typical start | What to verify |
|---|---|---|
| ChatGPT | Connect a private GitHub account/repository if your plan and interface support it; paste the bootstrap prompt. Alternatively, provide approved private file copies. | Read access, write operations, tool permissions, context limits. |
| Claude Code | Open a verified private clone and ask it to read AGENTS.md. CLAUDE.md points to the same workflow. | Fresh Git revision, sandbox, write access and separate worktree. |
| Gemini / Gemini CLI | Provide the same private files or repository connection if supported; Gemini CLI pointer is GEMINI.md. | Whether the host can read and write the specific private repository and verify the revision. |
| Other assistants | Feed the bootstrap instructions and relevant context manually or through authorized tools. | Same tests; never grant access merely because instructions mention a tool. |

These are suggested onboarding methods, not a claim that every connector or plan has been tested. File pointers do not guarantee automatic loading. On a read-only host, ask for a proposed Markdown or Git diff and apply it privately yourself.

## Suggested smoke test (synthetic only)

- Create a new private instance; verify its visibility.
- Ask the assistant to read one fictional marker from a throwaway private file.
- Explicitly authorize replacing it with a different fictional marker on a test branch.
- Verify the changed file and exact revision in a separate session; then test session init and session end instructions.
- Do not use real personal data until the workflow and access limits are understood.

Community Feedback needs no additional infrastructure. Public issue search, issue creation, issue comments and Discussions are different capabilities: verify each action on the actual host, account and authorization scope. If an operation is unavailable, provide a draft and link for manual use; never claim publication without a successful result.

A subscription to releases is only a notification channel. Scheduled morning briefings, Telegram, voice and tasks/calendar require separate host/integration configuration, authorization and testing. This repository triggers none of them.
