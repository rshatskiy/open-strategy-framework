# Open Strategy Framework

An open standard that turns AI models into rigorous strategic thinking assistants.

Instead of getting generic advice like "analyze your strengths and weaknesses," you get a structured dialogue that identifies the real problem, models other players' behavior (including irrational behavior), and produces a concrete action plan with costs, risks, and checkpoints.

## Try It

### Option 1: Claude (Recommended)
1. Open [claude.ai](https://claude.ai)
2. Create a new Project → paste the contents of [`prompts/system-prompt.md`](prompts/system-prompt.md) into Project Instructions
3. Start a conversation describing your situation

### Option 2: ChatGPT
1. Go to [chatgpt.com/gpts/editor](https://chatgpt.com/gpts/editor)
2. Paste the contents of [`prompts/system-prompt.md`](prompts/system-prompt.md) into Instructions
3. Save and start chatting

### Option 3: Any LLM
1. Copy the contents of [`prompts/system-prompt.md`](prompts/system-prompt.md)
2. Paste it as the first message (or system prompt) in any LLM interface
3. Describe your situation

## What Makes This Different

| Typical AI Strategy Advice | With Open Strategy Framework |
|---|---|
| "Do a SWOT analysis" | Identifies the 2-3 factors that actually matter (80/20) |
| Assumes everyone acts rationally | Models irrational behavior: fear, ego, sunk costs, herd mentality |
| Ignores other players | Maps every significant actor, their goals, and your power balance |
| Gives 10 vague recommendations | Forces you to pick 3 concrete actions with costs |
| Presents certainty | Explicitly states what it doesn't know |
| One-size-fits-all | Adapts: concrete plans when possible, decision principles when not |

## What's Inside

```
open-strategy-framework/
├── README.md                  ← you are here
├── spec/
│   └── STRATEGY-FRAMEWORK-SPEC.md  ← formal specification with academic references
├── prompts/
│   └── system-prompt.md       ← ready-to-use system prompt for any LLM
├── examples/                  ← community case studies (contribute yours!)
└── FEEDBACK.md                ← how to give feedback
```

## The Core Idea

**Strategy** is an abstraction through which a subject carries out purposeful interaction with a complex system.

This single definition covers business strategy, career decisions, negotiations, relationships, and politics. The framework operationalizes it into a 4-phase algorithm:

1. **Who are you and what do you want?** — goals, deep motivation, alternatives (BATNA), other players and your relationships with them
2. **What forces shape the situation?** — key factors (Pareto-filtered), power dynamics, coalitions, cognitive biases of all players including yourself
3. **What does winning look like?** — target state, game type (win-win or zero-sum), defensibility, stress test
4. **What exactly to do?** — top 3 actions with costs, expected reactions, plan B, review checkpoints

## Theoretical Foundation

The framework integrates:
- **Game theory** — Nash equilibrium, repeated games, coalitions (von Neumann, Nash, Axelrod)
- **Behavioral economics** — cognitive biases, prospect theory (Kahneman, Tversky, Thaler)
- **Negotiation theory** — BATNA, ZOPA (Fisher & Ury, Raiffa)
- **Competitive strategy** — Five Forces, competitive moat (Porter, Barney)
- **Systems thinking** — feedback loops, leverage points (Meadows, Senge)
- **Decision theory** — hypothesis-driven analysis (Minto, Simon)

Full reference list with 30 academic sources: [`spec/STRATEGY-FRAMEWORK-SPEC.md`](spec/STRATEGY-FRAMEWORK-SPEC.md)

## For Developers

The specification defines:
- **Conformance levels** (MUST / SHOULD / MAY) — build a minimal or full implementation
- **Structured output schemas** — machine-readable format for each phase
- **Extension mechanism** — create domain-specific profiles (startup, healthcare, career) without modifying the core
- **Quality criteria** — 8 measurable criteria to evaluate strategy output

See the [full specification](spec/STRATEGY-FRAMEWORK-SPEC.md).

## Examples

Examples directory is ready for community case studies. Try the framework on your real case and [submit it](FEEDBACK.md).

## Contributing

Open Strategy Framework improves through real-world testing. The best contribution is trying it on a real case and telling us what worked and what didn't.

See [FEEDBACK.md](FEEDBACK.md) for how to share your experience.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, adapt, and build upon with attribution.
