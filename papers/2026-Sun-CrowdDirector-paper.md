# <Paper Title>CrowdDirector: Runtime Orchestration of Crowd Simulation  through Natural-Language Directives

<!--
  Copy this file, then fill in every section. Do not delete section headings;
  mark fields you cannot answer as `N/A` and explain in one sentence.
  Filename convention: <first-author-last-name>-<year>-<keyword>.md
  Cross-link this file from the relevant taxonomy pages and from INDEX.md.
-->

## Citation

- **Authors**: Sun, X.; Radovanovic, V.; Alvarez, M.; O'Sullivan, C.; Chrysanthou, Y.; Charalambous, P.
- **Year**: 2026
- **Venue**: ACM SIGGRAPH Conference on Motion, Interaction, and Games (MIG '26), December 11–13, 2026, Charleston, SC, USA; also arXiv:2611.08763
- **DOI / Link**: 10.1145/3828647.3857300; arXiv: https://arxiv.org/abs/2611.08763
- **BibTeX key**: sun2026crowddirector

## Research Problem

Directing a virtual crowd with natural language while the simulation is running is difficult. 
Handwritten rules execute efficiently but cannot respond flexibly to varied instructions, because every possible response must be authored in advance. 
Per-tick LLM control can handle varied instructions, but querying the model at every update multiplies latency and API cost by the length of the session, 
and the model may reference objects or actions that do not exist in the scene, select the wrong agents, 
or produce nondeterministic output that still must respect simulator constraints such as capacity and navigation. 
CrowdDirector addresses this practical gap: it provides a runtime authoring system that can understand a new instruction, 
determine whether it can be carried out in the current scene, keep it active for the requested duration, 
and turn it into decisions for many agents—without calling an LLM at every update.

## Core Idea

CrowdDirector uses the LLM only when the user adds or changes an instruction, not to control every agent at every update. 
The LLM translates the request into a structured instruction, and a programmatic scene validator checks whether the referenced entities 
and actions exist in the current Unity scene, returning a status of executable, partially executable, unsupported, ambiguous, or invalid reference. 
Accepted instructions are stored as directives that remain part of the simulation state while active. At each simulation tick, 
a graph neural network policy uses the current crowd graph and active directives to choose one available action and target for each agent, 
while Unity handles movement, interactions, and animation. The graph policy is trained offline on simulated scenarios, 
with simulation rollouts providing base labels and constrained LLM rankings blended in for instruction-related decisions.

## Method

- **Input**: A natural-language instruction supplied by the user at runtime (e.g., “The coffee machine is broken; redirect anyone waiting for a drink”),
  the current scene state (agents, zones, objects, groups, active events and operations, and each agent’s nine needs),
  and a per-agent candidate list of at most 64 available actions.
  During offline training, the input also includes procedurally generated worlds, simulation rollouts,
  and constrained LLM rankings of candidate actions for instruction-related decisions.
- **Representation**: The raw instruction is converted by an LLM into a compact structured instruction
  containing operations, targets, affordances, and scope.
  A scene validator resolves every referenced entity against the live Unity scene and returns one of five statuses:
  executable, partially executable, unsupported, ambiguous, or invalid reference.
  Accepted instructions are stored as directives—sets of scene patches with a lifetime—that do not name affected agents but change the scene,
  leaving agent selection to the policy. The runtime scene is encoded as a crowd graph with six node types (agents, zones, objects, groups, events, operations)
  and directed relations such as agent-in-zone, agent-in-group, object-affordance, and operation-applies-to.
  The graph is rebuilt at every decision update. Candidate actions carry a 34-dimensional feature vector
  including target reachability, distance, capacity, availability, and a binary directive-target marker.
  The graph policy contains no text encoder.
- **Model / Algorithm**: A five-stage runtime loop: (1) the LLM interprets a new or revised instruction once;
  (2) the scene validator checks it and stores an accepted directive;
  (3) the current scene and active directives are rebuilt as a crowd graph and a candidate generator lists available actions;
  (4) a graph policy selects one candidate per agent; (5) Unity executes the selected actions and requests replanning when needed.
  The graph policy is a three-layer relational GNN with 64-dimensional hidden representations, per-type encoders, and relation-specific message passing,
  followed by a pointer-style scorer that combines the agent embedding, target embedding, their element-wise interaction,
  and the 34 candidate features into a 226-dimensional vector and applies a masked softmax over the candidate list.
  Offline training uses simulation rollouts (K = 8 perturbed rollouts, horizon H = 5) to produce a soft target distribution q_roll,
  and a temperature-zero LLM ranking (top-3 candidates with probabilities 0.60/0.25/0.15) to produce q_LLM for instruction-related decisions.
  The hybrid target is q_train = (q_roll + q_LLM)/2 when a valid LLM ranking exists, and q_roll otherwise.
  Training minimizes KL divergence between the policy distribution and q_train,
  with additional ranking terms, using Adam (batch size 64, initial learning rate 3×10⁻³) and early stopping.
- **Output**: For each agent at each decision update, a selected action and target drawn only from the agent’s currently available candidates
  (e.g., “use water_cooler_1”). Unity then carries out movement, interactions, and animation.
  Active directives persist in the simulation state and continue to condition later graph-policy decisions without further LLM calls,
  so agents who become thirsty later are still redirected by the coffee-machine directive,
  and higher-priority interruptions may temporarily override it before it becomes active again.

## Semantic Level

<!-- Pick exactly one primary, optionally list secondary. -->

- [ ] Low-level (trajectories / velocity / motion primitives)
- [ ] Mid-level (activities / navigation goals / interaction rules)
- [√] High-level (natural language / social intention / world knowledge)

**Why:** CrowdDirector interprets these into structured operations and scene patches, 
which then condition a graph policy that selects high-level activities—walk, drink, rest, work, observe, idle—for each agent. 
Unity handles low-level movement and animation.

## Generation Mechanism

<!-- Pick exactly one primary, optionally list secondary. -->

- [ ] Rule-based simulation
- [√] Data-driven learning (supervised / imitation)
- [ ] Neural behaviour generation (RL / VAE / GAN)
- [ ] Generative models (diffusion / transformer for behaviour)
- [ ] LLM-based agents
- [ ] Multi-agent systems

**Why:** The runtime action selection is performed by a graph neural network policy trained offline from simulation rollouts and constrained LLM rankings, 
which is essentially imitation/supervised learning over candidate actions.

## Simulation Target

- [ ] Individual virtual human
- [ ] Small groups (2–10)
- [√] Dense crowds (tens–hundreds)
- [ ] Large-scale virtual worlds (thousands+)
- [ ] Urban environments

**Why:** The policy was trained on crowds of 8–40 agents. And they also measured this system with a 20-agent world. 
Future work will extend CrowdDirector to richer environments and interactions, evaluate a broader range of participants and instructions, and improve largecrowd efficiency.

## Crowd Simulation Aspect

- **Individual behaviour**: Each agent carries nine needs organized into three Maslow-inspired tiers.
  At every decision update, the agent receives a candidate list of at most 64 actions—walk, leave, drink, rest, work, observe, idle—each with a target and features such as distance,
  capacity, and availability. The graph policy selects one candidate per agent, so individual behavior is a continuous sequence of need-driven,
  scene-grounded activities rather than a fixed script. 
- **Group behaviour**: Groups are explicit node types in the crowd graph, and directives can target a collective scope such as “staff gather at the entrance”.
  The directive itself changes the scene—disabling an affordance, enabling another,
  raising an attraction—rather than naming individual agents, and the policy decides which agents respond.
  This lets many agents coordinate around a shared instruction without per-agent scripting,
  and higher-priority interruptions can temporarily override a directive before it becomes active again.
- **Emergent behaviour**:  The paper does not emphasize emergent crowd phenomena in the strong sense.
- **Scalability**: The LLM is called only when an instruction is added or revised, so runtime cost does not grow with session length;
  the per-tick loop is graph-policy inference plus Unity execution. However, the policy was trained on crowds of 8–40 agents,
  and the larger-crowd experiment evaluates computational scaling rather than behavioral generalization beyond the training range.
  The paper also acknowledges that the current implementation supports only the actions and interactions in its operation library,
  was evaluated in 2D environments,- and its participant study involved 15 volunteers and a limited set of instruction scenarios.

## Strengths
Practical middle ground between rules and per-tick LLM control: 
CrowdDirector calls the LLM only when an instruction is introduced or revised, avoiding the repeated latency, API cost, 
and nondeterminism of querying a language model at every simulation tick, 
while still supporting varied runtime instructions that handwritten rules cannot cover.

Programmatic scene validation: 
A fixed, non-LLM scene validator checks whether the named agents, zones, objects, and actions actually exist in the live Unity scene. 
The paper reports that the validator's feasibility decisions matched human judgments more often than the LLM's own assessment, 
preventing the model from inventing unsupported actions or silently bypassing scene constraints.

Persistent directives: 
Accepted instructions are stored as scene-level directives with lifetimes, so they remain active and condition future decisions without additional LLM calls. 
New agents who become relevant later still respond, and higher-priority interruptions can temporarily override a directive before it resumes.

Relational graph policy over available candidates: 
The three-layer relational GNN uses a pointer-style scorer over each agent's candidate list rather than a fixed action vocabulary, 
allowing the number of choices to vary per agent and per update. Hard structural impossibilities are filtered out, 
while runtime conditions such as disabled machines or temporary hazards remain in the candidate features so the policy can learn to avoid and later reconsider them.

## Limitations

Paper-acknowledged:

Limited action and interaction library: 
The current implementation supports only the actions and interactions defined in its operation library, and it has been evaluated in 2D environments.

Small participant study: The participant study involved only 15 volunteers and a limited set of instruction scenarios.

Training scale limited to 8–40 agents: The policy was trained with crowds of 8–40 agents, 
so the larger-crowd experiment evaluates computational scaling rather than behavioral generalization beyond the training range.

Future work scope: 
The authors plan to extend CrowdDirector to richer environments and interactions, evaluate a broader range of participants and instructions, 
and improve large-crowd efficiency.

Own critical notes:

Natural language is only a thin interface over a fixed action vocabulary: 
Despite accepting free-form text, the system can only map instructions to a predefined operation library and action types 
(walk, leave, drink, rest, work, observe, idle). The LLM cannot introduce new behaviors, 
so the expressive ceiling is set by the hand-authored operation set rather than by language.

## Relation to Our Review

<!-- Tick all that apply. -->

- [√] Background
- [√] Taxonomy
- [√] Method comparison
- [√] Future direction

**Informs (adds):** 
Q2 — What limitations exist in rule-based and data-driven approaches? 
CrowdDirector explicitly positions itself between handwritten rules and per-tick LLM control: 
handwritten rules are efficient but cannot respond flexibly to runtime instructions, 
while per-tick LLM control introduces repeated latency, API cost, nondeterminism, and invalid references. 
This directly supports Q2's discussion of the limitations of fixed rule-based authoring and naive LLM control.

Q3 — How can LLMs and generative models provide semantic-level control? 
This is the paper's core contribution. Natural-language instructions are interpreted once by an LLM, validated against the live scene, 
stored as persistent directives, and then used to condition a graph policy at every tick. 
It offers a concrete architectural pattern for semantic-level runtime control without continuous LLM inference.

Q5 — What challenges remain for realistic virtual world population? 
The paper's acknowledged limitations—fixed operation library, 2D evaluation, 15-participant study, 
and training only on 8–40 agents—map directly onto Q5's open challenges around richer interactions, broader user evaluation, larger crowds, and 3D environments.
## Personal Notes

<!-- Optional: open-ended reflections, things to bring to the next meeting. -->

- **Research questions inspired**:
- **Potential limitations**:
- **Possible connections**:
