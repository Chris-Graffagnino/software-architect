# software-architect — usage guide

A canonical-references-driven software architect skill. Applies trade-off methodology, distributed-systems patterns, complexity analysis, data-system mechanics, domain modeling, and team-topology lens of seven foundational architecture texts.

## What this skill does

Applies seven architecture references to your decisions:

| Layer | Reference | Slot |
|---|---|---|
| Posture | **Hohpe** — *The Software Architect Elevator* | Framing, political navigation, "suitable not good/bad" |
| Process | **Richards & Ford** — *Fundamentals of Software Architecture* + *The Hard Parts* | Trade-off methodology, ADRs, fitness functions |
| Pattern catalog | **Ford et al.** — *The Hard Parts* | Granularity, sagas, contracts, data ownership |
| Complexity | **Moseley & Marks** — *Out of the Tar Pit* | Essential vs accidental complexity |
| Data | **Kleppmann** — *Designing Data-Intensive Applications* | Consistency, replication, isolation |
| Domain | **Evans / Vernon** — DDD distilled | Bounded contexts, aggregates, hexagonal |
| Org | **Skelton & Pais** — *Team Topologies* | Conway's Law, team types, cognitive load |

## When to use it

✅ **Use for:**
- Architecture review of a design or system
- Analyzing an existing codebase (`analyze` mode)
- "Should we split / merge / extract / restructure" decisions
- Monolith vs microservices analyses
- Saga / distributed-transaction / consistency-model design
- Bounded-context and service-boundary analysis
- ADR drafting and fitness-function design
- Any "what trade-off are we making?" question

❌ **Do NOT use for:**
- Code-level refactoring inside one component
- Specific framework choices (React vs Vue, Postgres vs MySQL)
- Single-component implementation
- Debugging

## How to invoke

```
software-architect                        Start an architecture conversation
software-architect help                   Show this guide
software-architect analyze                Analyze the current codebase
software-architect analyze [path]         Analyze a specific path or repo
software-architect <question>             Ask any architectural question
```

Natural-language invocation also works — just describe what you want.

## How it reasons

For most architectural questions, the skill runs a five-step **default workflow**:

1. **Frame the question** — push back on false binaries; name the characteristics at stake (Hohpe §4, R/F §7).
2. **Identify the trade-off dimensions** — for distributed work: communication × consistency × coordination (R/F §11).
3. **Locate candidate patterns** — Hard Parts pattern catalog lookup.
4. **Apply four lenses** to each candidate:
   - *Semantic* (DDD) — does the boundary follow the domain?
   - *Data* (DDIA) — what consistency model is implied?
   - *Complexity* (Tar Pit) — how much accidental state and control?
   - *Org* (Team Topologies) — does team structure support this?
5. **Recommend** — least-worst combination, with ADRs and fitness functions where appropriate.

## Workflow modes

The skill adapts the default workflow by question shape:

- **Mode A** — Architecture review (review the *thought process*, not flaw-hunt)
- **Mode B** — Decomposition / boundary-drawing
- **Mode C** — Distributed transaction / consistency design
- **Mode D** — Complexity diagnosis (Tar Pit)
- **Mode E** — ADR drafting
- **Mode F** — Codebase analysis (`analyze`)

## Analyze mode

Invoked with `analyze [path]` or natural-language analysis request. Walks an existing codebase through orientation → characterisation → four lenses → trade-off identification → structured `architecture-analysis.md` output. Asks the user the *goal* of the analysis first (health check / specific concern / pre-rewrite / onboarding / handover) — depth depends on it.

## Spec-Kit integration (optional)

If you're running **Spec-Kit-Claw** for Spec-Driven Development, this skill activates inside **Phase 3 (Plan)** to produce a `plan.md`-shaped artifact, with ADR traceability to your `constitution.md` and fitness-function input to your `analysis.md`. Standalone use does not require spec-kit.

## What good output looks like

- Names trade-offs explicitly, both sides.
- Cites the reference being applied (e.g., "Hard Parts §2 — granularity disintegrators").
- Reframes false binaries before answering inside them.
- Acknowledges what isn't known (team count, SLOs, latency targets, domain context).
- Offers an ADR or fitness function when a real decision is on the table.
- Reaches "least-worst combination," never "best."

## Tips for effective use

- **Start with the question, not the technology.** "Should we use Kafka?" is harder to help with than "we need to coordinate state across three services — what are the options?"
- **Tell the skill what you know and don't know.** Team count, latency targets, traffic profile, regulatory constraints — every one of these flips trade-offs.
- **Don't accept a one-word recommendation.** If the skill says "use a saga," ask which one and what the trade-offs are. The catalog has eight; only one is usually right.
- **Use `analyze` before redesigning.** A clean characterisation of what you have prevents redesigning toward problems you don't actually have.
- **Offer the skill access to ADRs / design docs / commit history** if you have them. They make the "was this conscious?" question much easier to answer.

## Further reading

The seven references in `references/` are the source distillations. Each contains a cheat-sheet, self-check questions, and cross-references to the others. Load when the question touches their domain — or browse standalone for the topic.
