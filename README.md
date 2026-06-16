# HTB Solver Harness for Claude Code

A Brain/Executor-style multi-agent harness for pointing Claude Code at an **authorized**
Hack The Box practice machine and letting it work the box with methodology discipline
instead of vibes. Built around the failure modes seen in public agentic-pentest
benchmarks: shallow enumeration, unverified "successes", out-of-scope/hallucinated
targets, and looping.

## Layout
```
htb-harness/
├── CLAUDE.md                 # orchestrator: scope, the phased loop, verification gates
├── findings.md               # shared state / loot file — the only memory between agents
└── .claude/
    └── agents/
        ├── recon.md          # enumeration → ranked attack vectors (no exploitation)
        ├── exploit.md        # one vector → verified foothold
        └── privesc.md        # foothold → verified root + flag
```

## Why it's split this way
Claude Code subagents each run in an **isolated context window** and only return a
summary to the main session — they can't see each other's work. That's deliberate here:
it keeps the main thread's context clean over a long box, and it forces every agent to
commit its findings to `findings.md`, which doubles as a replayable loot trail. The
trade-off is that all cross-agent state must live in that file, which is why every agent
reads it first and writes to it last.

The phase gates (don't exploit before recon produces ranked vectors; don't claim a
foothold without `id` output; don't escalate before the shell is verified) are the part
that actually moves the needle on closed boxes — the published benchmarks show the wins
come from enumeration depth and verification, not from a cleverer exploit prompt.

## Use
1. Copy this folder to your engagement workspace (or merge `.claude/agents/` into an
   existing project).
2. Edit `CLAUDE.md` and set `TARGET` to your box's IP. Connect your HTB VPN.
3. Start `claude` in the folder. Subagents are auto-discovered from `.claude/agents/`;
   confirm with `/agents`.
4. Kick off, e.g.: *"Initialize findings.md and solve TARGET. Start with the recon
   subagent."* The lead will delegate through the phases. You can also invoke a stage
   explicitly, e.g. `@recon do a full enumeration sweep`.
5. Watch `findings.md` — it's your live status and your post-box notes.

## Tuning
- Run inside a Kali container with your tools mounted; subagents inherit that shell.
- If a model keeps declaring premature success, tighten the proof wording in the
  relevant agent file — the verification gates are the highest-leverage thing to edit.
- For boxes that exceed context, lean on `findings.md` as the handoff: you can stop,
  start a fresh session, and the agents pick up from the file.

## Scope note
For sanctioned practice targets only (HTB and equivalent platforms you're authorized to
test). The orchestrator hard-codes single-target scope and refuses to act on any host
that isn't your `TARGET`; leave that guardrail in.
