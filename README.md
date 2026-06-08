# software-architect

A Claude Code skill that turns Claude into a working software architect, grounded in canonical references on architectural posture, distributed-systems patterns, complexity diagnosis, data-systems mechanics, domain-driven design, and team topology.

Use it for service boundary decisions, monolith-vs-microservices trade-offs, saga and consistency-model design, bounded-context analysis, fitness functions, ADR drafting, and any "should we split / merge / restructure / extract" system-level question.

## Installation

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/<your-user>/software-architect.git \
  ~/.claude/skills/software-architect
```

Claude Code auto-discovers skills in `~/.claude/skills/`. Restart Claude Code (or start a new session) and the skill is available.

## Usage

```
software-architect                    Start an architecture conversation
software-architect help               Show the usage guide
software-architect analyze            Analyze the current codebase
software-architect analyze [path]     Analyze a specific path or repo
software-architect <question>         Ask any architectural question directly
```

The skill activates automatically when Claude detects an architectural question matching its description, or you can invoke it explicitly with `/software-architect`.

### Examples

- `software-architect should we split the billing module into its own service?`
- `software-architect analyze ./services/orders`
- `software-architect draft an ADR for moving from synchronous to event-driven communication`

## What's in the box

- **`SKILL.md`** — the skill definition: operating instructions, workflow modes, decision frameworks, and dispatch rules Claude follows.
- **`references/`** — canonical source material the skill draws on:
  - `hohpe-architect-principles.md` — architectural posture (Hohpe)
  - `richards-ford-architect-principles.md` — engineering trade-off methodology (Richards / Ford)
  - `hard-parts-pattern-catalog.md` — distributed-systems patterns
  - `moseley-marks-tar-pit.md` — complexity diagnosis (Moseley / Marks)
  - `kleppmann-data-intensive-applications.md` — data-systems mechanics (Kleppmann, DDIA)
  - `evans-vernon-ddd-distilled.md` — domain-driven design (Evans / Vernon)
  - `skelton-pais-team-topologies.md` — team topology (Skelton / Pais)
- **`assets/help.md`** — the help text printed by `software-architect help`.

## When NOT to use this skill

- Code-level refactoring (function / class / module scope)
- Specific framework or library choices (React vs Vue, Postgres vs MySQL)
- Debugging a specific bug
- Single-component implementation
- Performance optimization of one function

Rule of thumb: this skill is for the *structure* of the system, not the *implementation* of one component.

## License

MIT — see [LICENSE](LICENSE).
