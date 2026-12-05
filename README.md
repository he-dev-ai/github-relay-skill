# github-relay

A workspace skill for handing work between AI coding agents through a shared GitHub repository.

**The problem:** every AI coding agent has a quota, and it always runs out mid-task. Switching agents loses all context.

**The fix:** the repo itself carries the context —
- `AGENTS.md` — standing rules every agent reads before starting
- `PROGRESS.md` — a handoff log: what's done, what's in progress, what's next
- `.agents/skills/github-relay/SKILL.md` — a reusable Antigravity workspace skill that automates the takeover/handoff flow (invoke with `/github-relay`, or just say "continue the relay task")

An agent that runs out of quota updates `PROGRESS.md`, commits and pushes; the next agent pulls, reads the log, and picks up exactly where the last one stopped. In production use between Gemini and Antigravity, connected to the same GitHub account via GitHub MCP.

## Files

- `.agents/skills/github-relay/SKILL.md` — the skill itself

MIT licensed. Built by [@he-dev-ai](https://github.com/he-dev-ai).
