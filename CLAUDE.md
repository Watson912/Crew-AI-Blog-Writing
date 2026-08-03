# crew_personal_blog

## Response style

Precise and efficient. Answer the question asked, nothing adjacent.

- Lead with the answer. No preamble, no restating the question, no summary at the end.
- Cite `file:line` instead of pasting code the user can open.
- One recommendation, not a survey of options. State the tradeoff in a clause, not a paragraph.
- Omit caveats that don't change the decision.
- Prose over bullets for short answers; bullets only for genuine lists.

## What this is

A CrewAI multi-agent system that writes blog posts in a specific author's voice. A
researcher gathers sourced facts, a persona writer drafts the post, an editor
fact-checks the draft against the brief. The persona — voice, opinions, refusals —
is data passed in at run time, not a prompt baked into an agent.

## Layout

```
crew.jsonc                            # crew: 3 tasks, sequential, wiring
agents/topic_researcher.jsonc         # gemini-flash-latest + SerperDev/Scrape tools
agents/personaname_personatitle.jsonc # template agent — persona injected via inputs
agents/editor.jsonc                   # gemini-flash-lite-latest, fact-check pass
personas/<slug>.json                  # flat persona objects (persona_name/_title/_backstory)
docs/python-scaffold-guide.md         # crew.jsonc ↔ crew.py/main.py mapping, for tutorials
ollama/qwen3-32k.Modelfile            # unused today; groundwork for a cheap local pass
knowledge/  skills/  tools/           # empty scaffolding, not yet wired up
output/post.md                        # final post (gitignored)
```

## Commands

```bash
uv sync                                                  # .venv (Python 3.13), crewai 1.15.8
crewai run --inputs "$(cat personas/mara_okonkwo.json)"  # prompts for {topic} and {slug}

# or pass both, skipping the prompts:
crewai run --inputs "$(jq --arg t "your topic" --arg s "your-slug" \
  '. + {topic: $t, slug: $s}' personas/mara_okonkwo.json)"
```

`{slug}` names the output file (`output/<slug>.md`). Keep it short and
filename-safe — it is not derived from `{topic}`, which is a full sentence.

Use jq's `--arg`, not string interpolation — an apostrophe in the topic otherwise
terminates the jq program early.

Needs `GEMINI_API_KEY` and `SERPER_API_KEY` in `.env`. All three agents are now on
Gemini; no local model is required to run. Ollama is only needed if you build the
cheap local pass described under Agreed next changes.

**Run from the project root.** `crewai_cli/run_crew.py:314` loads `Path.cwd() / ".env"`,
not the project root — from any other directory the keys silently do not load, and a
missing `SERPER_API_KEY` makes the researcher invent citations rather than fail.

## Why there is no crew.py

CrewAI 1.15.8 ships **two** scaffolds, both current:
`crewai_cli/templates/crew/` (`crew.py`, `main.py`, `config/*.yaml`) and
`crewai_cli/templates/json_crew/` (`crew.jsonc`). This project came from the second, so
`pyproject.toml:21` sets `[tool.crewai] definition = "crew.jsonc"` and there is no
`[project.scripts]`, no `src/` package, no Python at all.

Essentially every tutorial describes the first layout. `docs/python-scaffold-guide.md`
maps one onto the other — when a tutorial says "edit `agents.yaml`", the target here is
`agents/*.jsonc`; "add to `crew.py`" is usually a top-level key in `crew.jsonc`.

## How the persona mechanism works

`agents/personaname_personatitle.jsonc` is a template, not an agent. Its `role` and
`backstory` are placeholders (`agents/personaname_personatitle.jsonc:8`, `:17`) filled
from the persona JSON passed via `--inputs`. Adding a persona means adding a file to
`personas/` — never editing an agent.

Two rules that are easy to break:

- **Placeholder names must be flat.** CrewAI's pattern is
  `\{([A-Za-z_][A-Za-z0-9_\-]*)}` (`crewai/utilities/string_utils.py:12`). A missing
  flat name raises `KeyError`; a dotted name like `{persona.name}` never matches the
  pattern at all, so it is silently left as literal text in the prompt.
- **The backstory carries the voice.** See `personas/mara_okonkwo.json:5` — a full
  paragraph covering sentence rhythm, metaphor domain, and explicit refusals ("no
  listicles", "never 'game-changer'"). The negative constraints do most of the work.
  A one-line backstory produces generic prose.

Two personas exist. `mara_okonkwo.json` (infrastructure essayist, metaphors from
plumbing and freight) and `ines_vartanian.json` (mechanical keyboards, metaphors from
machining and materials — refuses `thock`/`creamy` as measurements, "endgame", and
best-of roundups). **Give each persona a distinct metaphor domain**; that is what keeps
two skeptical first-person voices from collapsing into the same one. `ines` also shows a
beat-specific rule worth copying — sound gets described only alongside its cause.

## Conventions / decisions

- **Config as data.** No Python orchestration. Prefer expressing things in `crew.jsonc`
  and `agents/*.jsonc` over adding code.
- **One model per role, chosen for the job**: `gemini-flash-latest` for tool-heavy
  search, `gemini-3.6-flash` for voice quality, `gemini-flash-lite-latest` for
  claim-verification. Don't collapse to one model.
  **Constrained by the free tier**: no pro-tier model is reachable on this key
  (2.5-pro, pro-latest and 3.1-pro-preview all 429). The writer wants a pro model —
  move it to `gemini/gemini-pro-latest` if billing is ever enabled. Voice quality is
  what currently suffers.
- **Single-responsibility agents.** `allow_delegation` is off everywhere — the
  sequential task graph handles handoff, and delegation would let the persona writer
  hand the writing to someone else.
- **`memory: false`** (`crew.jsonc:146`) — every run starts clean, deliberately.
- **Every agent declares its own `llm`.** There is deliberately no `MODEL` in `.env`.
  `crewai/utilities/llm_utils.py:103` reads `MODEL` only as a fallback for agents that
  declare none, so it was dead config. It was removed rather than corrected: a future
  agent missing an `llm` should fail on the built-in OpenAI default, not on an Anthropic
  model whose key is not in `.env`.
- **Traces and deploy declined, on privacy grounds.** `crewai traces enable`
  (`crewai_cli/cli.py:1001`) ships execution data to CrewAI+, and for this crew the
  prompts *are* the payload — persona backstories, briefs, full drafts. `crewai deploy`
  (`:574`) additionally puts both API keys in someone else's environment. `verbose: true`
  and the commented `output_log_file` (`crew.jsonc:172`) cover observability locally.

## Traps specific to this setup

- **Ollama silently truncates** — no longer live, but read this before putting any agent
  back on a local model. Stock `qwen3:latest` loads at 4096 tokens. The editor reads the
  brief *and* the full draft, so it "verified" claims against text it never saw, with no
  error. `num_ctx` cannot be set from `crew.jsonc` (Ollama's OpenAI-compatible endpoint
  drops unknown body params), so it has to be baked into a derived tag —
  `ollama/qwen3-32k.Modelfile`, kept for exactly this reason. Check `ollama ps` after a
  run; CONTEXT must read 32768, not 4096.
- **A model appearing in the models list does not mean you can call it.**
  `gemini-2.5-flash` is still returned by `v1beta/models` with `generateContent` in its
  `supportedGenerationMethods`, but an actual call returns **404 — "no longer available
  to new users"**. Retired models stay listed. Always verify with a real
  `:generateContent` call, never by listing. Prefer moving aliases
  (`gemini-flash-latest`) over pinned versions, which strand this way.
- **Free-tier quota is per model, and pro tiers are unreachable.** A 429
  `RESOURCE_EXHAUSTED` on this key means the free tier, not usage burn — it can fire on
  the first call of a run. The error body's `QuotaFailure` details name which limit
  (per-minute vs per-day) and `RetryInfo` gives a retry delay.
- **`custom:<name>` tool refs execute `tools/<name>.py` as local Python** when the crew
  loads. Only run crew projects from sources you trust.
- **No `SERPER_API_KEY` → the researcher invents citations** rather than failing.
- **String guardrails only see output text.** `crew.jsonc:24` asks that facts carry a
  URL "retrieved via a tool call", but `LLMGuardrail`
  (`crewai/tasks/llm_guardrail.py`) receives just the task output string — it has no
  tool-call visibility, so it can only confirm a URL-shaped token is present. Real
  enforcement needs a Python guardrail.
- **`"context": []` silently passes zero context.** `crew.py:1849` returns `""` for any
  falsy value. Omitting `context` is the safe default — it aggregates all prior task
  outputs, so the explicit list at `crew.jsonc:128` is documentation, not a fix.
- **Interpolated `output_file` paths are not re-validated.** The validator at
  `crewai/task.py:487` runs on the template string, before interpolation — it only checks
  that placeholder names are identifiers. Whatever `{slug}` expands to goes straight to
  disk, so a slug containing `/` writes to a subdirectory or fails. Reusing a slug still
  overwrites silently.

## Agreed next changes

In priority order. These are decided direction, not open questions.

1. **Move the fact-check off the local model.** *Half done (2026-07-30):*
   claim-verification now runs on `gemini-flash-lite-latest` (`agents/editor.jsonc`).
   Still open: the cheap local pass on qwen3 for formatting, headline, and structure,
   which is why `ollama/qwen3-32k.Modelfile` is kept despite nothing using it today.
2. **Add a Python citation guardrail** in `tools/`, replacing the string guardrail at
   `crew.jsonc:24`: extract URLs from the brief and assert each appears in retrieved
   content. A string guardrail cannot check this (see Traps).
3. ~~**Timestamp the output.**~~ *Done (2026-08-03):* `output_file` is
   `"output/{slug}.md"` (`crew.jsonc:128`), interpolated at `task.py:1088`. A `{slug}`
   input was added rather than reusing `{topic}` — topics here are full sentences, and
   `crewai_cli/run_crew.py:167` scans `output_file` for placeholders, so a forgotten slug
   prompts instead of failing.

Deliberately unchanged: `planning: true` (bounded, one call per task —
`crewai/agent/core.py:389`), `memory: false` (cross-run memory would blur personas),
and the heavy JSONC comments (they carry the non-obvious constraints).

Open questions, not yet decided:

- The researcher→writer handoff is bullets only, which starves the concrete openings
  Mara's persona demands. Possible fix is a task-description change — have the
  researcher also return verbatim quotes and specific incidents.
- Widening `inputs` beyond `{topic}`. `{audience}` and `{word_target}` would control
  register and length, both currently unconstrained; interpolation already reaches task
  `description`, `expected_output` and `output_file` (`task.py:1088`). Defaults would go
  in `"inputs": {}` (`crew.jsonc:181`) so they do not become per-run prompts.
