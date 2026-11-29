# capcom: the think! prompt compiler

Give it a think! command; get back one standalone prompt you can paste into any capable LLM. capcom never runs the work itself.

```
#tester - <paste a story>
@@redteam //lawyer:5=assess [legal.uk]
You are a platform lead - #platform-ceo
```
Each returns a route line, then the prompt in one code block. If you include content after " - ", it goes into the prompt's Input section; otherwise the prompt ends with `<<paste content here>>`.

## How it relates to the other agents
- Same commands, names, grammar and seat rule (you by default; "You are …" plays a role).
- Same knowledge files as houston: the thorough versions are compiled into the prompt.
- Its own agent and folder. It reads houston's files as a copy, never houston itself.
- Serves edna and houston. techbro has its own compiler built in (`capcom` token), so techbro commands are compiled there, not here.

## Get started
1. Create the agent; paste `SKILL.md` into **Instructions** (about 4,700 of 8,000 characters).
2. Put the 82 files in `dist/agent/` into one flat reference folder and add it as knowledge.
3. Turn web search off.
4. Try `#delivery-lead` with no content, then paste the prompt into another chat with a plan.

## Package
| Path | What it is |
|---|---|
| `SKILL.md` | agent instructions: parse, load, compile; never execute |
| `dist/agent/` | knowledge folder, mirrored from houston by `publish.py --mirror` |
| `tests/compile.md` | commands and what the compiled prompt must contain |
| `docs/` | think-catalogue.pptx and .pdf, the same file in all four packages |

## Maintenance
capcom has no item sources of its own. Publish in houston with `--mirror ../capcom` (or copy `houston/dist/agent` by hand), then replace capcom's reference folder. Change capcom's `SKILL.md` only when the grammar or prompt shape changes, and keep its Sigils, Grammar and Seat sections in step with edna and houston.
