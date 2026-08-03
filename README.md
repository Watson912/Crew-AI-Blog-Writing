# crew_personal_blog

A crewAI project using JSON-first configuration. Three agents in sequence:
a **researcher** gathers sourced facts, a **persona writer** drafts the post in a
specific author's voice, and an **editor** fact-checks it against the brief.

## Setup

```bash
uv sync                                                  # .venv (Python 3.13) + uv.lock
ollama create qwen3-32k -f ollama/qwen3-32k.Modelfile    # editor's local model
```

Then fill in `.env`:

| Key | Used by | Where to get it |
| --- | --- | --- |
| `GEMINI_API_KEY` | researcher (`gemini-2.5-flash`), writer (`gemini-2.5-pro`) | https://ai.dev/apikey |
| `SERPER_API_KEY` | `SerperDevTool`, so the researcher cites real pages | https://serper.dev (free tier) |

The editor runs locally on Ollama and needs no key.

## Running

Pass a persona file as inputs; `crewai run` prompts for the remaining `{topic}`:

```bash
crewai run --inputs "$(cat personas/mara_okonkwo.json)"
```

The finished post lands in `output/post.md`.

## Personas

A persona is a flat JSON object in `personas/`, and its keys are the placeholder
names used in `agents/personaname_personatitle.jsonc`:

```json
{
  "persona_name": "…",
  "persona_title": "…",
  "persona_backstory": "…"
}
```

Adding a persona means adding a file — no agent config changes. Placeholder names
must stay flat (`persona_name`, not `persona.name`): CrewAI's interpolation pattern
is `{[A-Za-z_][A-Za-z0-9_-]*}`, so a dotted name is silently left as literal text
rather than raising an error.

The `persona_backstory` is what actually carries the voice — write a paragraph
covering opinions, sentence rhythm, recurring metaphors, and what the persona
refuses to write. A one-line backstory produces generic prose.

## Project Structure

- `agents/` — Agent definitions (JSONC)
- `crew.jsonc` — Crew definition with tasks and configuration
- `personas/` — Persona configs, one JSON file per persona
- `ollama/` — Modelfile for the editor's 32k-context local model
- `tools/` — Custom tools (Python)
- `knowledge/` — Knowledge files for agents
- `output/` — Generated posts (gitignored)

> **Note:** `custom:<name>` tool references execute `tools/<name>.py` as local
> Python code when the crew loads. Only run crew projects from sources you
> trust.
