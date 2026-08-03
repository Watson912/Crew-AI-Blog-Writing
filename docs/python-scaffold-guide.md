# Guide: writing crew.py and main.py for this crew

Reference material only. This project has no Python and does not need any — `crew.jsonc`
is the crew definition, per CLAUDE.md's "config as data" decision. This document exists
so that CrewAI tutorials, which all assume the classic Python scaffold, translate onto
what is actually here.

Field names verified against the installed crewai 1.15.8: `Agent.planning`
(`agent/core.py:274`), `Agent.allow_delegation` / `verbose`
(`agents/agent_builder/base_agent.py:284,291`), `Task.context` / `output_file` /
`guardrail` / `guardrail_max_retries` (`task.py:161,199,246,273`), default YAML paths
(`crew_base.py:153-156`).

## The mapping at a glance

| Classic scaffold | This project |
|---|---|
| `config/agents.yaml` | `agents/*.jsonc` |
| `config/tasks.yaml` | `tasks` array, `crew.jsonc:9` |
| `crew.py` | `crew.jsonc` top level |
| `main.py` | `crewai run --inputs` |
| `uv run run_crew` | `crewai run` |

When a tutorial says "edit `agents.yaml`", the target here is `agents/*.jsonc`. When it
says "add this to `crew.py`", it is usually a top-level key in `crew.jsonc`.

## Layout

```
src/crew_personal_blog/
  __init__.py
  crew.py
  main.py
  config/
    agents.yaml
    tasks.yaml
```

`@CrewBase` resolves `config/agents.yaml` and `config/tasks.yaml` relative to the file
`crew.py` lives in.

## config/agents.yaml

Identity only — role, goal, backstory, llm. `>` is YAML folded-scalar syntax: the value
spans lines and folds into a single string. Cosmetic; backstories are long.

```yaml
topic_researcher:
  role: >
    Topic Researcher
  goal: >
    Gather accurate, citable source material on {topic}: key facts, current data,
    competing viewpoints, and concrete examples. Search the web for every claim —
    never answer from memory. Return a structured brief, never prose.
  backstory: >
    You are a former investigative journalist's research assistant. You do not write;
    you supply raw material and flag what you could not verify. A fact you did not
    retrieve from a source is not a fact, it is a lead, and you label it as such.
  llm: gemini/gemini-2.5-flash

personaname_personatitle:
  role: >
    {persona_name}, {persona_title}
  goal: >
    Write the full draft on {topic} in your own voice, using only the research brief
    for factual claims.
  backstory: >
    {persona_backstory}
  llm: gemini/gemini-2.5-pro

editor:
  role: >
    Editor
  goal: >
    Return a publish-ready post: verify every factual claim traces to the research
    brief, tighten the structure and clarity, check the headline and formatting —
    while preserving the persona's voice.
  backstory: >
    You edit for a publication with a strong house style. You cut and restructure,
    but you never flatten a writer's voice into generic prose.
  llm: gemini/gemini-2.5-flash
```

Placeholders behave identically to the JSONC form — same interpolation, same flat-name
rule.

## config/tasks.yaml

```yaml
go_find_the_facts_task:
  description: >
    Go find the facts on {topic}. Search the web — do not answer from memory. Return
    a brief with 3 possible angles, 6-10 facts each carrying the URL you retrieved it
    from, the strongest counterargument, a couple of concrete examples, and anything
    you could not verify. Bullets only, no paragraphs.
  expected_output: >
    A bulleted markdown brief on {topic} - 3 candidate angles, 6-10 sourced facts each
    with a URL, counterpoints, examples, and a clearly separated 'Unverified' section.
    No prose.
  agent: topic_researcher

take_that_brief_pick_task:
  description: >
    Take the research brief on {topic}, pick one angle, and write the whole post in
    your own voice. Headline, opening, body with subheads, close. Use only facts from
    the brief — if it is not in the brief, it does not go in the post.
  expected_output: >
    A complete blog post on {topic} in markdown, in the persona's voice - headline,
    opening, subhead body, close.
  agent: personaname_personatitle

check_every_claim_against_task:
  description: >
    Check every claim in the draft post on {topic} against the research brief, tighten
    structure and sentences, sharpen the headline, fix formatting. Keep the writer's
    voice intact. Return the final post plus a short note on what changed.
  expected_output: >
    The final publish-ready post in markdown, plus a short note on what changed and
    any unsupported claims.
  agent: editor
```

`agent:` references a key from `agents.yaml` — same wiring as `"agent":
"topic_researcher"` at `crew.jsonc:40`.

## crew.py

The assembly layer. Decorators register each method into the collections the crew reads.

```python
from crewai import Agent, Crew, Process, Task
from crewai.agents.agent_builder.base_agent import BaseAgent
from crewai.project import CrewBase, agent, crew, task
from crewai_tools import ScrapeWebsiteTool, SerperDevTool


@CrewBase
class CrewPersonalBlog:
    """crew_personal_blog crew"""

    agents: list[BaseAgent]
    tasks: list[Task]

    # --- agents -------------------------------------------------------------

    @agent
    def topic_researcher(self) -> Agent:
        # Tools are instantiated here, not named in YAML — see gotchas below.
        return Agent(
            config=self.agents_config["topic_researcher"],
            tools=[SerperDevTool(), ScrapeWebsiteTool()],
            verbose=False,
            allow_delegation=False,
            planning=True,
        )

    @agent
    def personaname_personatitle(self) -> Agent:
        return Agent(
            config=self.agents_config["personaname_personatitle"],
            verbose=False,
            allow_delegation=False,
            planning=True,
        )

    @agent
    def editor(self) -> Agent:
        return Agent(
            config=self.agents_config["editor"],
            verbose=False,
            allow_delegation=False,
            planning=True,
        )

    # --- tasks (definition order == execution order) ------------------------

    @task
    def go_find_the_facts_task(self) -> Task:
        return Task(
            config=self.tasks_config["go_find_the_facts_task"],
            guardrail=(
                "Every fact in the brief must carry a URL that was retrieved via a "
                "tool call. Any claim not backed by a retrieved source belongs in the "
                "'Unverified' section, not among the facts."
            ),
            guardrail_max_retries=2,
        )

    @task
    def take_that_brief_pick_task(self) -> Task:
        return Task(config=self.tasks_config["take_that_brief_pick_task"])

    @task
    def check_every_claim_against_task(self) -> Task:
        # context omitted deliberately: sequential already aggregates all prior
        # outputs. Passing context=[] would pass *zero* context.
        return Task(
            config=self.tasks_config["check_every_claim_against_task"],
            output_file="output/post.md",
        )

    # --- crew ---------------------------------------------------------------

    @crew
    def crew(self) -> Crew:
        return Crew(
            agents=self.agents,
            tasks=self.tasks,
            process=Process.sequential,
            verbose=True,
            memory=False,
        )
```

Three things to notice:

- `self.agents` and `self.tasks` are populated by the decorators. You never build those
  lists yourself — that is what `@CrewBase` provides.
- **Task definition order is execution order** under `Process.sequential`. In the JSONC
  form it is array order (`crew.jsonc:9`); here it is the order the `@task` methods
  appear in the file.
- Anything not expressible in YAML goes here as a real argument — tools, guardrails,
  `output_file`.

## main.py

Just an entrypoint. `inputs` is a plain dict — exactly what `--inputs` supplies today.

```python
#!/usr/bin/env python
import json
import sys
from pathlib import Path

from crew_personal_blog.crew import CrewPersonalBlog


def _inputs(topic: str, persona: str = "personas/mara_okonkwo.json") -> dict:
    """Merge the flat persona object with the topic.

    Placeholder names must stay flat — CrewAI's pattern is
    {[A-Za-z_][A-Za-z0-9_-]*}, so a nested {persona.name} silently stays literal.
    """
    return {**json.loads(Path(persona).read_text()), "topic": topic}


def run():
    topic = sys.argv[1] if len(sys.argv) > 1 else input("Topic: ")
    CrewPersonalBlog().crew().kickoff(inputs=_inputs(topic))


def train():
    CrewPersonalBlog().crew().train(
        n_iterations=int(sys.argv[1]),
        filename=sys.argv[2],
        inputs=_inputs(sys.argv[3]),
    )


def replay():
    CrewPersonalBlog().crew().replay(task_id=sys.argv[1])


def test():
    CrewPersonalBlog().crew().test(
        n_iterations=int(sys.argv[1]),
        eval_llm=sys.argv[2],
        inputs=_inputs(sys.argv[3]),
    )
```

The `input()` fallback replaces the interactive `{topic}` prompt that `crewai run`
provides and `main.py` otherwise loses.

## pyproject.toml

The Python form swaps `[tool.crewai] definition` for console scripts:

```toml
[project.scripts]
run_crew = "crew_personal_blog.main:run"
train    = "crew_personal_blog.main:train"
replay   = "crew_personal_blog.main:replay"
test     = "crew_personal_blog.main:test"

[tool.crewai]
type = "crew"        # no `definition` key

[tool.hatch.build.targets.wheel]
packages = ["src/crew_personal_blog"]
```

Run with `uv run run_crew "your topic"` instead of `crewai run`.

## Two gotchas on conversion

**Tool names do not transfer to YAML.** In `crew.jsonc`, `"tools": ["SerperDevTool"]`
resolves to the built-in class. In `agents.yaml` it does not: `crew_base.py:667-671`
looks string tool names up in `tool_functions[tool]()`, a registry of `@tool`-decorated
methods on *your own* class. A bare `SerperDevTool` string there raises `KeyError`.
Import and instantiate tools in `crew.py` instead.

`llm` is more forgiving — `crew_base.py:663-665` tries the `@llm` registry first and
falls through to the literal string, so `llm: gemini/gemini-2.5-flash` in YAML works.

**`context` takes Task objects, not strings.** `task.py:161` types it
`list[Task] | None`. The JSONC form accepts task *names*; Python needs the objects. Best
to omit it entirely — sequential aggregates prior outputs anyway, and `context=[]` passes
zero context (`crew.py:1849` returns `""` for any falsy value).

## Why this project stays on JSONC

The Python form buys real code at the wiring layer: conditional tasks, computed inputs,
callbacks, Python guardrails. This crew needs none of it today.

The one place it will matter is CLAUDE.md's priority #2, the Python citation guardrail —
and that does **not** require converting, because `custom:<name>` in `crew.jsonc`
already loads `tools/<name>.py` as local Python.
