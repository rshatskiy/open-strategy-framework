# Open Strategy Framework — Specification v0.3

## 1. Meta-Definition

**Strategy** is an abstraction through which a subject carries out purposeful interaction with a complex system.

- **Abstraction** — a deliberate simplification, a model of reality necessary to comprehend cause-and-effect relationships that explain system behavior (Simon, 1996 — *The Sciences of the Artificial*).
- **Subject** — an agent possessing motivation and agency, who constructs a behavioral model relative to the external environment while accounting for internal constraints and capabilities.
- **Purposeful interaction** — strategy establishes a causal link between the subject's actions and their desired outcome; actions must be directed at both external and internal environments to produce changes leading to the target state.
- **Complex system** — a set of interconnected systems whose exact composition, boundaries, and interaction dynamics are not fully known in advance (Stacey, 2011 — *Strategic Management and Organisational Dynamics*).

This definition subsumes domain-specific notions of strategy (military, business, political, interpersonal) as special cases of the same fundamental structure.

### 1.1 Epistemological Note

The framework operates by constructing models of reality — not reality itself. Every factor identified, every actor goal attributed, every bias diagnosed is a **hypothesis of the subject about the world**, not an objective fact. The act of selecting which factors to analyze is itself a strategic choice that shapes perception (Weick, 1995 — *Sensemaking in Organizations*).

Implementations MUST treat all analytical outputs as provisional models subject to revision, not as established truths. This is not a limitation — it is a fundamental property of strategic reasoning under complexity.

## 2. Theoretical Foundations

| Domain | Key Concepts Used | Primary Sources |
|--------|-------------------|-----------------|
| Strategic management | Value chain, competitive advantage, industry analysis, emergent strategy | Porter, 1985; Mintzberg, 1994 — *The Rise and Fall of Strategic Planning*; Mintzberg et al., 1998 |
| Resource-based view | VRIN resources (Valuable, Rare, Inimitable, Non-substitutable) | Barney, 1991 — *Firm resources and sustained competitive advantage* |
| Game theory | Nash equilibrium, repeated games, mixed strategies, coalition formation | von Neumann & Morgenstern, 1944; Nash, 1950; Axelrod, 1984 — *The Evolution of Cooperation*; Riker, 1962 |
| Behavioral economics | Cognitive biases, bounded rationality, prospect theory | Kahneman & Tversky, 1979; Kahneman, 2011 — *Thinking, Fast and Slow*; Thaler, 2015; Ariely, 2008 |
| Negotiation theory | BATNA, ZOPA, interest-based negotiation | Fisher & Ury, 1981 — *Getting to Yes*; Raiffa, 1982 |
| Systems thinking | Feedback loops, emergence, leverage points | Meadows, 2008 — *Thinking in Systems*; Senge, 1990 |
| Competitive strategy | Five Forces, competitive moat, switching costs | Porter, 1979; Buffett/Munger — economic moat concept |
| Decision theory | Hypothesis-driven analysis, satisficing | Simon, 1955; Minto, 1987 — *The Pyramid Principle* |
| Motivation theory | Intrinsic/extrinsic motivation, autonomy, competence, relatedness | Deci & Ryan, 2000 — *Self-Determination Theory* |
| Sensemaking | Enactment, retrospective rationality, plausibility over accuracy | Weick, 1995 — *Sensemaking in Organizations* |
| Signaling theory | Credible commitments, costly signals | Schelling, 1960 — *The Strategy of Conflict*; Spence, 1973 |

## 3. Conformance Levels

The specification uses three conformance levels following RFC 2119 conventions:

- **MUST** — required for a conforming implementation. Omitting this element produces an incomplete or invalid strategy.
- **SHOULD** — recommended. Omitting is acceptable if the implementer has a justified reason (e.g., insufficient data, simple scenario).
- **MAY** — optional. Enhances quality but is not necessary for basic conformance.

### Minimal Conforming Implementation

A minimal conforming implementation MUST:
1. Execute all 4 core phases (Phase 1.5 is SHOULD)
2. Produce outputs for: subject identification, at least 3 factors with impact rating, target configuration for key factors, at least 3 prioritized actions
3. Identify at least one other actor and model their likely behavior
4. Include at least one review point
5. Explicitly state unknowns

A full conforming implementation additionally SHOULD include all SHOULD and MAY elements.

## 4. Core Algorithm

The framework operates in 4 phases (with an intermediate step 1.5). Each phase produces a defined output that feeds the next.

### Phase Transition Criteria

Phases are sequential. The implementation MUST NOT advance to the next phase until transition criteria are met:

| Transition | Criteria |
|------------|----------|
| → Phase 1 complete | Subject identified; desired state defined; BATNA assessed; at least 1 significant actor identified with relationship mapped |
| → Phase 1.5 complete | At least 2 hypotheses formulated with confidence levels |
| → Phase 2 complete | Key factors identified with impact rating; power dynamics assessed for at least the primary actor; unknowns listed |
| → Phase 3 complete | Time horizons defined; game type determined; target configuration set for all critical factors; stress test performed |
| → Phase 4 complete | Top 3 actions defined with costs; at least 1 adaptive branch; at least 1 review point with pivot trigger |

---

### Phase 1: Subject & Field Identification

**Objective:** Identify the strategizing subject, their deep motivation, alternatives, and the relevant actors with their relational dynamics.

**Conformance:** All elements MUST unless marked otherwise.

**Process:**

1. **Subject identification:**
   - Role, resources, constraints [MUST]
   - If the subject is a group — assess internal alignment (Eisenhardt & Bourgeois, 1988). Misalignment within the subject invalidates any external strategy; it MUST be resolved first. [MUST for group subjects]

2. **Motivation analysis — surface and deep:**
   - Stated desired outcome — explicit goal [MUST]
   - Underlying motivation (Deci & Ryan, 2000 — Self-Determination Theory): autonomy, competence, relatedness, security, recognition. The deep motivation determines which strategies the subject will sustain under pressure and which they will abandon. [SHOULD]

3. **Subject's cognitive bias audit** (Kahneman, 2011): [SHOULD]
   Assess whether the subject's own judgment may be distorted:
   - Sunk cost fallacy — continuing a failing path due to prior investment
   - Overconfidence bias — overestimating one's position or capabilities
   - Loss aversion — asymmetric weighting of losses vs. gains
   - Status quo bias — preference for inaction despite better alternatives
   
   This is a calibration mechanism, not a judgment. It adjusts the framework's confidence in the subject's self-assessment.

4. **BATNA identification** (Fisher & Ury, 1981): [MUST]
   - What happens if the subject does nothing?
   - What alternative paths exist?
   - For each alternative: viability and tradeoff

5. **Actor mapping:** [MUST — at least 1 actor]
   - Identification of significant actors
   - For each actor: goals, rationality model (rational / emotional / habitual / mixed / unknown)
   - Relational mapping: depth, history, trust, emotional significance, escalation cost [SHOULD]
   - **Epistemic caveat:** all actor models are the subject's hypotheses about other agents, not verified facts. They SHOULD be treated as provisional and updated when contradicted by evidence.

**Output:**
```
subject:
  description: string
  is_group: boolean
  alignment: string | null
  resources: string[]
  constraints: string[]
  desired_state: string
  deep_motivation: string | null     # [SHOULD]
  cognitive_biases: string[] | null  # [SHOULD]
  alternatives:                      # [MUST]
    - option: string
      viability: high | medium | low
      tradeoff: string

actors:                              # [MUST — at least 1]
  - name: string
    relationship: ally | opponent | neutral | unknown
    goals: string[]
    rationality: rational | emotional | habitual | mixed | unknown
    bond:                            # [SHOULD]
      depth: deep | professional | shallow | none
      history: string
      escalation_cost: string
    model_confidence: high | medium | low  # how sure is the subject about this model
```

---

### Phase 1.5: Hypothesis Generation [SHOULD]

**Objective:** Formulate testable hypotheses before deep analysis to prevent unfocused data gathering.

**Theoretical basis:** Hypothesis-driven analysis (Minto, 1987; McKinsey problem-solving methodology). Analysis without a hypothesis degenerates into data collection.

**Process:**

Generate 2–4 hypotheses of the form: "The principal challenge/opportunity is X because Y."

For each hypothesis:
- Assess confidence level
- Identify supporting evidence
- Identify contradicting evidence
- Define a verification method

**Confirmation bias safeguard** [MUST if Phase 1.5 is implemented]:
After formulating each hypothesis, the implementation MUST actively seek disconfirming evidence. Specifically:
- Identify what observation would **disprove** the hypothesis
- Ask the subject a question designed to challenge (not confirm) the hypothesis
- If no disconfirming evidence is sought, the hypothesis is not validly formed

This safeguard addresses the well-documented tendency of both humans and LLMs to seek confirming evidence once a hypothesis is established (Nickerson, 1998 — *Confirmation Bias: A Ubiquitous Phenomenon*).

**Output:**
```
hypotheses:
  - statement: string
    confidence: high | medium | low
    evidence_for: string[]
    evidence_against: string[]       # MUST not be empty
    disconfirmation_test: string     # what would prove this wrong
    verification_method: string
```

---

### Phase 2: System Analysis

**Objective:** Map external and internal forces, assess power dynamics, identify coalitions, and model cognitive distortions affecting actor behavior.

**Process:**

1. **Factor mapping:** [MUST]
   - External factors: market, regulation, technology, culture, competitors' actions (PESTEL; Porter's Five Forces, 1979)
   - Internal factors: capabilities, team, finances, culture, processes
   - For each factor: controllability, trend, and **impact rating** [MUST]

2. **Pareto prioritization** (Juran, 1951): [MUST]
   Identify the 2–3 factors that account for the majority of the outcome variance. All subsequent analysis SHOULD be weighted toward these high-impact factors.

3. **VRIN resource assessment** (Barney, 1991): [SHOULD]
   Among internal factors, identify resources that are:
   - **V**aluable — contribute to competitive advantage
   - **R**are — not widely available to competitors
   - **I**nimitable — difficult to copy
   - **N**on-substitutable — no equivalent alternatives exist
   
   VRIN resources are the primary building material for competitive moat (Phase 3). This creates an explicit causal link between internal resource analysis and defensibility assessment.

4. **Power dynamics assessment** (Porter, 1979; Fisher & Ury, 1981): [MUST for primary actor; SHOULD for others]
   For each subject-actor pair:
   - Subject's alternatives vs. actor's alternatives
   - Switching costs for both sides
   - Dependency direction
   - Information asymmetry

5. **Coalition analysis** (von Neumann & Morgenstern, 1944; Riker, 1962): [SHOULD — when >2 actors]
   - Which actors share interests?
   - Which coalitions could form? Against whom?
   - Minimum winning coalition
   - Can the subject initiate or join a coalition?

6. **Cognitive bias modeling for actors** (Kahneman & Tversky, 1979; Ariely, 2008): [SHOULD]
   For each significant actor:
   - Loss aversion, status quo bias, sunk cost, anchoring, social proof/herding
   - Behavioral implication: how bias-adjusted prediction differs from rational model
   - The bias-adjusted prediction SHOULD be used as the primary behavioral model, with rational behavior as an alternative scenario.

7. **Feedback loops** (Meadows, 2008): [MAY]
   Identify reinforcing and balancing feedback loops:
   - How do the subject's actions change the environment?
   - How does the changed environment affect the subject's position?
   - Are there leverage points — places where small actions produce disproportionate effects?

8. **Information gap identification:** [MUST]
   Explicit enumeration of what the subject does not know but needs to know.

**Output:**
```
factors:
  external:                          # [MUST]
    - name: string
      state: string
      controllability: controllable | influenceable | uncontrollable
      trend: improving | stable | worsening | volatile
      impact: high | medium | low
  internal:                          # [MUST]
    - name: string
      state: string
      controllability: controllable | influenceable
      trend: improving | stable | worsening
      impact: high | medium | low
      vrin: boolean | null           # [SHOULD] is this a VRIN resource?

key_factors: string[]                # [MUST] 2-3 highest-impact (Pareto)

power_dynamics:                      # [MUST for primary actor]
  - actor: string
    subject_alternatives: high | medium | low
    actor_alternatives: high | medium | low
    subject_switching_cost: high | medium | low
    actor_switching_cost: high | medium | low
    dependency: subject_depends | actor_depends | mutual | independent
    information_advantage: subject | actor | symmetric | unclear
    power_balance: subject_stronger | balanced | actor_stronger

coalitions:                          # [SHOULD when >2 actors]
  - actors: string[]
    shared_interest: string
    threat_to_subject: string
    subject_can_join: boolean

cognitive_biases:                    # [SHOULD]
  - actor: string
    biases: string[]
    behavioral_implication: string

feedback_loops:                      # [MAY]
  - description: string
    type: reinforcing | balancing
    leverage_point: string | null

unknowns: string[]                   # [MUST]
```

---

### Phase 3: Target Configuration

**Objective:** Define the target state of key factors, assess game structure, verify stability and defensibility.

**Process:**

1. **Time horizon decomposition:** [MUST]
   - Long game (6+ months): strategic destination
   - Short game (2–4 weeks): immediate executable actions
   - Causal link: short-term actions MUST demonstrably build toward the long-term target (Kaplan & Norton, 1996)

2. **Deliberate vs. emergent strategy assessment** (Mintzberg, 1994): [MUST]
   Not every situation permits a fully specified plan. Assess:
   - **Deliberate strategy** — goal is clear, environment is analyzable, a concrete plan can be built. Use when: the subject knows where they want to go and the path is modelable.
   - **Emergent strategy** — goal is directional but not precise, environment is highly uncertain or volatile. Use when: the subject knows the general direction but cannot predict specifics. Instead of a concrete plan, the output is a set of **decision principles** (rules for reacting to events) and **experiments** (small, reversible actions that generate information).
   - Most real strategies are a **mix** — some elements are deliberate, others emergent. The framework SHOULD identify which parts of the strategy are plannable and which require adaptive principles.

3. **Game structure classification:** [MUST]
   - **Temporality:** One-shot vs. repeated game (Axelrod, 1984). In repeated games, cooperation strategies (tit-for-tat, generous tit-for-tat) become viable. In one-shot games, they lack enforcement.
   - **Type:** Win-win (positive-sum) / zero-sum / mixed-motive
   - **ZOPA identification** (Raiffa, 1982): [SHOULD for negotiation-type interactions] If ZOPA is empty — negotiation will not work; the subject must change game parameters or use power-based strategies.

4. **Target configuration:** [MUST]
   For each key factor: current state → target state, with criticality rating.

5. **Equilibrium and stability:** [SHOULD]
   - Is the target a Nash equilibrium?
   - If unstable — what mechanisms can stabilize it? (Commitments, contracts, reputation, repeated interaction)

6. **Competitive moat** (Porter, 1985; Barney, 1991): [SHOULD]
   If the strategy succeeds — what prevents replication?
   - Build moat assessment on VRIN resources identified in Phase 2
   - Network effects, switching costs, brand/trust, regulatory barriers, proprietary capabilities
   - Moat durability rating
   - If no moat exists — explicitly state that the advantage is temporary

7. **Stress test:** [MUST]
   What happens if the least predictable actor behaves contrary to expectations?

**Output:**
```
time_horizons:                       # [MUST]
  long:
    goal: string
    timeframe: string
  short:
    goal: string
    timeframe: string
    causal_link: string

strategy_type: deliberate | emergent | mixed  # [MUST]
decision_principles: string[] | null  # [MUST if emergent/mixed] rules for reacting
experiments: string[] | null          # [SHOULD if emergent/mixed] small tests to run

game_structure:                      # [MUST]
  temporality: one_shot | repeated
  type: win-win | zero-sum | mixed
  zopa: string | null                # [SHOULD]

target_configuration:                # [MUST]
  - factor: string
    current_state: string
    target_state: string
    criticality: critical | supporting

moat:                                # [SHOULD]
  description: string
  based_on_vrin: string[]            # link to VRIN resources from Phase 2
  durability: strong | moderate | weak | none
  vulnerabilities: string[]

equilibrium_assessment: string       # [SHOULD]
stabilization_mechanisms: string[]   # [SHOULD]
key_risks: string[]                  # [MUST]
stress_test_result: string           # [MUST]
```

---

### Phase 4: Action Plan

**Objective:** Define concrete, sequenced, costed actions with anticipated responses, adaptive branches, and review mechanisms.

**Process:**

1. **Action derivation:** [MUST] For each gap between current and target state — define a specific action.

2. **Sequencing** (Goldratt, 1984): [MUST] Determine dependencies. What must happen first? What can run in parallel?

3. **Resource costing:** [MUST] Each action MUST have an estimated cost in at least one dimension:
   - Financial cost
   - Time cost
   - Human capital / attention cost
   - Political / relational capital cost
   
   A strategy without cost estimates is a wish list (Rumelt, 2011).

4. **Response modeling:** [MUST] For each action — model the likely response. SHOULD provide both rational and bias-adjusted response (from Phase 2).

5. **Adaptive branching:** [MUST — at least 1 branch] Define plan B for uncertain responses.

6. **Framing and signaling** (Schelling, 1960; Spence, 1973): [SHOULD]
   - What to communicate, to whom, when
   - How to frame each move
   - Credible commitments — irreversible actions that signal intent

7. **Forced prioritization:** [MUST]
   Select the **top 3 actions**. This constraint is mandatory — it forces strategic clarity (Rumelt, 2011).

8. **Review points:** [MUST — at least 1]
   - Calendar-based checkpoints
   - Trigger-based pivots: specific observable signals that indicate strategy revision is needed

**Output:**
```
priority_actions:                    # [MUST — exactly 3]
  - action: string
    target_factor: string
    cost:
      financial: string | null
      time: string | null
      attention: string | null
      relational: string | null
    expected_response: string
    bias_adjusted_response: string | null  # [SHOULD]
    adaptive_branch: string          # [MUST for at least 1 action]

supporting_actions:                  # [MAY]
  - action: string
    target_factor: string
    cost: string
    priority: 1-5

signals:                             # [SHOULD]
  - to_whom: string
    message: string
    framing: string
    timing: string

commitments: string[]                # [SHOULD]

review_points:                       # [MUST — at least 1]
  - when: string
    what_to_check: string
    pivot_trigger: string
```

---

## 5. Quality Criteria

A strategy produced by this framework MUST satisfy:

1. **Completeness** — all MUST phases and elements have outputs
2. **Traceability** — every action traces to a factor; every factor traces to the subject's goal
3. **Actor-awareness** — at least one other player is modeled, including likely behavior
4. **Robustness** — at least one adaptive branch for unexpected behavior
5. **Concreteness** — actions are executable, not aspirational
6. **Honesty** — unknowns are explicitly stated; model confidence is indicated
7. **Prioritization** — 2-3 key factors, top 3 actions — not exhaustive lists
8. **Cost-awareness** — every recommended action has an estimated price

## 6. Extension Mechanism

The core framework is domain-agnostic. Domain-specific extensions MAY be created as **profiles** that:

1. Add domain-specific factors to Phase 2 (e.g., regulatory compliance for healthcare, unit economics for startups)
2. Add domain-specific actor archetypes to Phase 1 (e.g., regulator, investor, end-user)
3. Add domain-specific quality criteria
4. Do NOT modify or remove core MUST elements

**Profile format:**
```
profile:
  name: string                       # e.g., "startup", "healthcare", "career"
  version: string
  extends: strategy-framework@0.3
  additional_factors: [...]
  additional_actor_types: [...]
  additional_quality_criteria: [...]
  domain_specific_questions: [...]   # added to Phase 1 questioning
```

Profiles are published independently and reference a specific framework version.

## 7. Design Principles

- **Simplicity for the user.** Theoretical complexity is handled by the implementation. The user interacts in natural language.
- **Irrationality as default.** For all actors including the subject. Bias-adjusted predictions are the primary model (Kahneman, 2011).
- **"I don't know" is valuable.** Strategies built on false certainty are more dangerous than incomplete strategies.
- **Models are not reality.** All actor models, factor assessments, and predictions are hypotheses. Treat them as such (Weick, 1995).
- **Domain-agnostic core, domain-specific extensions.** The algorithm works for any domain; profiles add specificity.
- **Strategy can be emergent.** Not every situation permits a concrete plan. Decision principles and experiments are valid strategic outputs (Mintzberg, 1994).
- **Iterative by design.** Review points with pivot triggers are mandatory.

## 8. Versioning

| Version | Changes |
|---------|---------|
| v0.1 | Initial specification: 4-phase algorithm, meta-definition |
| v0.1.1 | Added BATNA, relational depth mapping |
| v0.1.2 | Added power dynamics (Porter's bargaining power) |
| v0.2 | Added hypothesis generation, Pareto prioritization, time horizons, ZOPA, cognitive bias modeling, coalition analysis, competitive moat, resource costing, forced prioritization, subject self-bias audit |
| v0.3 | Rebranded to **Open Strategy Framework**. Added: conformance levels (MUST/SHOULD/MAY), phase transition criteria, epistemological framework, emergent strategy support, VRIN-moat linkage, confirmation bias safeguard, feedback loops, extension mechanism (profiles), model confidence ratings, actor model provisionality. Replaced Maslow with SDT. Added 5 new references. |

## 9. License

**CC BY 4.0** — free to use, adapt, and build upon with attribution.

## 10. References

- Ariely, D. (2008). *Predictably Irrational*. HarperCollins.
- Axelrod, R. (1984). *The Evolution of Cooperation*. Basic Books.
- Barney, J. (1991). Firm resources and sustained competitive advantage. *Journal of Management*, 17(1), 99–120.
- Deci, E. L., & Ryan, R. M. (2000). The "what" and "why" of goal pursuits. *Psychological Inquiry*, 11(4), 227–268.
- Eisenhardt, K. M., & Bourgeois, L. J. (1988). Politics of strategic decision making in high-velocity environments. *Academy of Management Journal*, 31(4), 737–770.
- Fisher, R., & Ury, W. (1981). *Getting to Yes*. Penguin.
- Goldratt, E. M. (1984). *The Goal*. North River Press.
- Kahneman, D. (2011). *Thinking, Fast and Slow*. Farrar, Straus and Giroux.
- Kahneman, D., & Tversky, A. (1979). Prospect theory: An analysis of decision under risk. *Econometrica*, 47(2), 263–292.
- Kaplan, R. S., & Norton, D. P. (1996). *The Balanced Scorecard*. Harvard Business School Press.
- Meadows, D. H. (2008). *Thinking in Systems*. Chelsea Green.
- Minto, B. (1987). *The Pyramid Principle*. Pearson.
- Mintzberg, H. (1994). *The Rise and Fall of Strategic Planning*. Free Press.
- Mintzberg, H., Ahlstrand, B., & Lampel, J. (1998). *Strategy Safari*. Free Press.
- Nash, J. (1950). Equilibrium points in n-person games. *PNAS*, 36(1), 48–49.
- Nickerson, R. S. (1998). Confirmation bias: A ubiquitous phenomenon in many guises. *Review of General Psychology*, 2(2), 175–220.
- Porter, M. E. (1979). How competitive forces shape strategy. *Harvard Business Review*, 57(2), 137–145.
- Porter, M. E. (1985). *Competitive Advantage*. Free Press.
- Raiffa, H. (1982). *The Art and Science of Negotiation*. Harvard University Press.
- Riker, W. H. (1962). *The Theory of Political Coalitions*. Yale University Press.
- Rumelt, R. (2011). *Good Strategy Bad Strategy*. Crown Business.
- Schelling, T. C. (1960). *The Strategy of Conflict*. Harvard University Press.
- Senge, P. M. (1990). *The Fifth Discipline*. Doubleday.
- Simon, H. A. (1955). A behavioral model of rational choice. *Quarterly Journal of Economics*, 69(1), 99–118.
- Simon, H. A. (1996). *The Sciences of the Artificial* (3rd ed.). MIT Press.
- Spence, M. (1973). Job market signaling. *Quarterly Journal of Economics*, 87(3), 355–374.
- Stacey, R. D. (2011). *Strategic Management and Organisational Dynamics* (6th ed.). Pearson.
- Thaler, R. H. (2015). *Misbehaving: The Making of Behavioral Economics*. Norton.
- von Neumann, J., & Morgenstern, O. (1944). *Theory of Games and Economic Behavior*. Princeton University Press.
- Wahba, M. A., & Bridwell, L. G. (1976). Maslow reconsidered: A review of research on the need hierarchy theory. *Organizational Behavior and Human Performance*, 15(2), 212–240.
- Weick, K. E. (1995). *Sensemaking in Organizations*. Sage.
