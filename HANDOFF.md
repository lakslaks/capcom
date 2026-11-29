# capcom handoff
Date: 2026-11-28. Read this first in a new chat.

## What capcom is
The prompt compiler of think!: same commands, names, grammar and seat rule as edna and houston, but it never runs the work. It expands a command into one standalone prompt (Role, Task, Context, Steps, Output rules, Grounding, Input) for any capable LLM. `SKILL.md` is about 4,700 characters (Copilot limit 8,000).

## Locked decisions
- Knowledge is houston's `dist/agent`, mirrored by `publish.py --root houston --export --mirror ../capcom`; capcom has no item sources.
- Output: route line, then the prompt in one code block; nothing else (debug adds one line of defaults).
- Prompts never contain sigils, file names, keys or agent names.
- Protection is narrower than edna and houston: item content appears in prompts by design; SKILL.md, index structure and file names stay confidential.
- Seat: the user by default; "You are …" in the user's own instruction sets the prompt's role.
- Stays a separate agent (decided 2026-11-28). Building it into edna and houston as a `prompt` token plus a `policy.compile` file was considered and declined: it would weaken their protection boundary and risk running when it should compile.

- Scope: edna and houston. techbro compiles its own commands (`capcom` token and `policy.compile`); this agent does not hold techbro's files.
- 2026-11-28 (audit): pipe now tells a revise step to use the draft as well as the findings; "techbro" added to the names a prompt never contains.

## Open items
1. Not yet tested in Copilot: run tests/compile.md.
2. Prompts compile houston's thorough methods. If shorter prompts are wanted, mirror edna instead, or add a second compiler.
3. Name is provisional (capcom, the Mission Control role that relays instructions to the crew); rename by changing SKILL.md line 1 and this folder.
