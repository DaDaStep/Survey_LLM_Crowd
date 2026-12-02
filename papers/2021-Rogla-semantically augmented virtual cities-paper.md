# <Paper Title>

<!--
  Copy this file, then fill in every section. Do not delete section headings;
  mark fields you cannot answer as `N/A` and explain in one sentence.
  Filename convention: <first-author-last-name>-<year>-<keyword>.md
  Cross-link this file from the relevant taxonomy pages and from INDEX.md.
-->

## Citation

- **Authors**: Rogla, O.; Patow, G. A.; Pelechano, N.
- **Year**: 2021
- **Venue**: Computers & Graphics, Vol. 99, pp. 83–99
- **DOI / Link**: DOI: 10.1016/j.cag.2021.06.014; https://doi.org/10.1016/j.cag.2021.06.014
- **BibTeX key**: rogla2021procedural

## Research Problem

This paper paies attention to the difficulty of authoring meaningful, purpose-driven crowds for virtual cities in an easy, fast, and scalable way. 
Existing tools can generate character meshes, animations, path finding, and procedural city geometry, 
but assigning tasks to characters is left to the user and limited to location goals without semantic meaning. 
Conversely, most crowd simulation methods focus on low-level movement—steering, flows, densities, formations, 
or local avoidance—without giving individuals high-level purposes, coherent daily agendas, or consistent relationships with the city's semantics. 
There is a gap between procedurally generated cities and crowd behavior: little correlation exists between agents' behaviors and the city.

## Core Idea

The paper proposes a rule-based procedural framework that links a semantically augmented virtual city with the daily agendas. 
City generation extends CGA grammar to embed semantics—entrances, zones of interest, and interactable objects—directly into the geometry. 
A second rule-based grammar then generates households from real-world statistics and produces dynamic agendas for each individual, 
combining city semantics with household characteristics. 
These agendas drive a behavioral simulation that queries the city at runtime, 
so agents follow coherent daily schedules and adapt to changes such as unavailable benches or modified buildings. 

## Method

- **Input**: User-authored rule files (CGA-style rules for city geometry and semantics, and agenda rules for crowd behavior),
real-world household statistics from city open-data (e.g., household types and their frequencies),
and (optional) user edits to the generated city.
- **Representation**: The city is represented as a semantically augmented 3D environment.
CGA grammar is extended to embed semantics into geometry: entrances, zones of interest (e.g., parks), and interactable objects (e.g., benches).
The population is represented as a set of households, each containing individuals with attributes such as age, gender, and role.
  Each individual has a dynamic agenda: an ordered sequence of tasks with associated locations, times, and conditions (e.g., take children to school before work).
- **Model / Algorithm**: A procedural framework with two main modules.
  The city module uses an extended CGA interpreter to generate layout, building geometry, and semantic tags from rule files.
  The population module has three stages: (1) household generation by sampling household patterns from real-world statistics;
  (2) agenda generation using a rule-based grammar inspired by CGA, with functions to query the city (e.g., find nearest building) and
  operations to create tasks, allowing dynamic rules that trigger at simulation time;
  (3) behavioral simulation where agents execute their agendas, query the city at runtime, and adapt to changes
  (e.g., if no bench is available, walk home or run an errand).
  The system uses a game engine for path finding, local movement, animation, and rendering.
- **Output**: A fully populated virtual city where each inhabitant follows a coherent, dynamic daily agenda.
  Agents move between semantically meaningful locations, perform tasks alone or as part of a household, and exhibit consistent high-level behaviors over time.

## Semantic Level

<!-- Pick exactly one primary, optionally list secondary. -->

- [ ] Low-level (trajectories / velocity / motion primitives)
- [ ] Mid-level (activities / navigation goals / interaction rules)
- [√] High-level (natural language / social intention / world knowledge)

**Why:** The paper primarily targets high-level behavior: daily agendas, purposeful tasks, household relationships, and city semantics. 
It obviously shows that it models high-level behaviors such as planning where to go, when, and why, 
rather than low-level behaviors like talking on the phone, carrying a bag, or walking with a friend.

## Generation Mechanism

<!-- Pick exactly one primary, optionally list secondary. -->

- [√] Rule-based simulation
- [ ] Data-driven learning (supervised / imitation)
- [ ] Neural behaviour generation (RL / VAE / GAN)
- [ ] Generative models (diffusion / transformer for behaviour)
- [ ] LLM-based agents
- [ ] Multi-agent systems

**Why:** The entire generation pipeline is driven by user-authored rule files. 
City geometry and semantics are produced by an extended CGA grammar, households are sampled from real-world statistics via a cumulative density function, 
and individual agendas are generated by a CGA-inspired rule grammar with built-in functions and operations that query the city and create tasks.
There is no learning, neural generation, or LLM component; the method is purely procedural and rule-based.

## Simulation Target

- [ ] Individual virtual human
- [ ] Small groups (2–10)
- [√] Dense crowds (tens–hundreds)
- [ ] Large-scale virtual worlds (thousands+)
- [ ] Urban environments

**Why:** The paper evaluates a population of 600 individuals simulated through a day using different rule files. 
A rule file of about 70 lines is enough to assign all described behaviors to these 600 individuals, 
and the same rule file adapts to any generated city without extra user effort.

## Crowd Simulation Aspect

- **Individual behaviour**: Each individual follows a dynamic daily agenda generated by rule files.
  They move between semantically tagged locations (home, work, school, shops, parks) to perform purposeful tasks such as working, shopping, or resting.
  Behaviors depend on age-based roles (child, adult, elder) and real-time conditions.
- **Group behaviour**: The population is organized into households, and group behavior emerges from shared schedules and relationships.
  Adults with children take the kids to school before going to work, and later pick up the same children from the same school.
  Group members coordinate their whereabouts and walk close to each other when accompanying someone,
  which a purely random or probability-based system cannot handle consistently.
- **Emergent behaviour**: Emergent behaviours come from simple rule files,
  such as weekday rush-hour flows to workplaces and schools, weekend shopping patterns, and intermediate situations created by combining rule files.
- **Scalability**: Authoring scales well because a rule file of about 70 lines is enough to assign behaviors to 600 individuals,
  and the same file adapts to any generated city without extra user effort.
  However, full simulation—including pathfinding, steering, collision avoidance,
  and rendering—drops below 20 FPS when the number of agents exceeds 1000 on the tested hardware, a cost shared by any crowd system running in the Unreal engine.



## Strengths

- Bridges city generation and crowd simulation: 
Introduces a procedural framework that directly links semantically augmented virtual cities with the dynamic population that inhabits them, 
going beyond navigation meshes with randomly or manually assigned goals.
- Semantics embedded in geometry: 
Extends CGA grammar with entrances, zones of interest, and interactable objects, 
so that buildings, parks, benches, and doors are automatically tagged and usable by crowd behavior without manual annotation.
- Rule-based authoring with reuse and composition: 
A rule file of about 70 lines is enough to assign consistent behaviors to 600 individuals, and the same file adapts to any generated city. 
Rule files can be reused, combined, or extended—for example, blending weekday and weekend rules with a single added rule.
- Dynamic agendas: 
Agendas are generated procedurally from household composition and city semantics, 
with delayed-execution rules and floating tasks allowing agents to adapt at runtime, such as an elder going home when all benches are occupied.

## Limitations

- Paper-acknowledged: 
- No direct quantitative comparison with related work:
The authors state that the uniqueness of their approach prevents direct quantitative comparisons and refer readers
to qualitative comparisons in the previous-work section. 
- Agendas cannot be fully edited on the fly:
Although delayed-execution rules and floating tasks provide some dynamism,
the system does not yet allow adding, removing, or editing all agenda entries at runtime, for example as a result of interaction with other people. 
- No capacity constraints:
Agenda generation ignores boundary conditions such as maximum school or facility capacity;
the authors propose adding counters and redirecting agents to the next closest facility as future work. 
- Degenerate cases are not handled gracefully:
If an agenda requires a building type that does not exist in the city, the entry is simply ignored,which may also cause later dependent tasks to be skipped.
- Regular city layouts only:
The city layouts in the paper follow a regular structure;
more complex layouts are left as future work, although the authors note this would not require changes to semantic generation. 
- No traffic, animations, or steering:
The scope excludes character animation, path finding, group movement, obstacle avoidance, and collision resolution,
which are handled by the game engine. Traffic elements such as buses, cars, and traffic lights are proposed as future work. 
- Usability requires procedural modeling expertise:
Writing rule files currently requires familiarity with procedural modeling; a GUI-based interface is proposed as future work.

- Own critical notes:
- Rule authoring may still be non-trivial in practice:
  The claim that 70 lines suffice for 600 agents is compelling,
  but the paper does not report authoring time, error rates, or how easily non-expert users can debug rule files when behaviors go wrong.
- Evaluation is largely qualitative: Heat-maps and a handful of example paths, compared against a random baseline,
  do not establish behavioral realism against real crowd data, nor do they measure task completion, schedule adherence, or consistency at scale.

## Relation to Our Review

<!-- Tick all that apply. -->

- [√] Background
- [√] Taxonomy
- [√] Method comparison
- [√] Future direction

**Informs (adds):** 
- Q1 — How have traditional crowd simulations represented human behavior? <br>
  This paper is a representative rule-based approach: it extends CGA grammar to embed semantics into city geometry, generates households
  and daily agendas from rule files, and represents high-level behavior as time-windowed task sequences tied to semantically tagged locations.
  It can serve as a taxonomy instance of rule-driven + semantic city + agenda planning in traditional crowd simulation.
- Q2 — What limitations exist in rule-based and data-driven approaches? <br>
  As a rule-based method, its acknowledged and observable limitations directly support Q2:
  users must be familiar with procedural modeling to write rule files;
  evaluation is mainly qualitative heat-maps against a random baseline rather than quantitative alignment with real crowd data;
  behavioral richness is limited to location-based tasks, lacking conversations, queuing, or spontaneous encounters.
- Q5 — What challenges remain for realistic virtual world population? <br>
  The future work listed in the discussion maps directly onto Q5:
  on-the-fly agenda editing, facility capacity constraints, handling degenerate cases such as missing building types,
  more complex city layouts, traffic elements, integration with animation and steering, and GUI-based usability for non-expert users.

## Personal Notes

<!-- Optional: open-ended reflections, things to bring to the next meeting. -->

- **Research questions inspired**:
- **Potential limitations**:
- **Possible connections**:
