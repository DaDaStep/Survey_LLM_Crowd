# <Paper Title>Simulating real‐life scenarios to better understand the spread of diseases under different contexts

<!--
  Copy this file, then fill in every section. Do not delete section headings;
  mark fields you cannot answer as `N/A` and explain in one sentence.
  Filename convention: <first-author-last-name>-<year>-<keyword>.md
  Cross-link this file from the relevant taxonomy pages and from INDEX.md.
-->

## Citation

- **Authors**: Blanco, R.; Patow, G.; Pelechano, N.
- **Year**: 2024
- **Venue**: Scientific Reports, Vol. 14, Article 2694
- **DOI / Link**: DOI: 10.1038/s41598-024-52903-w; https://doi.org/10.1038/s41598-024-52903-w
- **BibTeX key**: blanco2024simulating

## Research Problem

Current statistical models for simulating pandemics miss the most relevant information about close, atomic interactions between individuals, 
which is the key aspect of virus spread, and they lack a proper visualization of such interactions and their impact. 
In computer graphics and crowd simulation, many models typically simulate reasonable paths between random or semi-random locations 
without any possibility of analyzing specific individual behavior. 
This paper therefore addresses the need for a crowd simulation framework that accurately simulates interactions in a city environment at the individual level, 
records and analyzes the spread of human diseases by mimicking agents' daily routines.

## Core Idea

The paper proposes a two-stage, semantically linked city–crowd framework for simulating disease spread at the individual level. 
In the first stage, a Unity-based city with semantically augmented places and smart objects drives agents through consistent daily agendas; 
the simulation records all agent–agent and agent–environment interactions, including close contacts, entries/exits from enclosed spaces, and occupancy over time. 
In the second stage, these recorded contacts are reused with configurable epidemiological parameters—such as mask usage, mask type, protection factors, 
and mobility restrictions—to run fast Doob–Gillespie-like contagion simulations. 
A visual tool shows agents, masks, and infection states in a realistic city, helping policymakers communicate the impact of decisions to the general public. 
The framework's main contributions are a modular, 
traceable crowd simulation that supports detailed contagion analysis and a visual decision-support tool for comparing scenarios.

## Method

- **Input**: A semantically augmented virtual city (apartments, offices, restaurants, supermarkets, roads, and smart objects),
  a population of agents assigned to households and roles, role-based daily/weekly agendas, and epidemiological parameters.
  These parameters include the initial infected percentage (5% in experiments), close-contact distance threshold (δ=1.5 m), contact duration threshold (τc =5 s),
  enclosed-space exposure threshold (τs =60 min), transmission probability (γ=0.05),
  mask protection factors (75–98% for valid masks, 10% for no mask, and a 50% reduction for incorrectly worn masks), and mobility-restriction scenarios.
- **Representation**: The city is represented in Unity as 3D geometry with semantic information stored in places and objects.
  Each place contains the behavioral instructions agents retrieve when interacting with it—movements, rotations, animations, waiting times,
  and interactions with other objects. Agents are represented with capsule colliders for collision detection and obstacle avoidance,
  and each agent has an agenda: a list of timed tasks and place interactions. Recorded interactions are stored as timestamped events
  such as ENTERCOLLIDER_PLACE, EXITCOLLIDER_PLACE, ENTERCOLLIDER_AGENT, and EXITCOLLIDER_AGENT, together with agent IDs, object/place IDs,
  and the list of agents present in a place at the time of an entry/exit. 
- **Model / Algorithm**:A two-stage framework. In the first stage, crowd simulation instantiates agents in apartments, assigns agendas based on roles
  and city semantics, and runs a continuous/discrete time loop using Unity's Update() method. Agents follow their agendas, move through the city,
  interact with smart objects, and trigger agenda events when the main clock reaches scheduled times.
  Collisions between agents longer than the threshold are recorded as close contacts; entries and exits from enclosed places are recorded with occupancy lists.
  In the second stage, the recorded contacts and place occupancies are processed by a Doob–Gillespie-like stochastic disease-propagation simulation.
  Contagion can occur through direct close contact with an infected agent or through sharing an enclosed place with infected agents
  beyond the exposure threshold. For close contact, a random value ρ∈[0,99] is compared with Mp (Ai )⋅Mp (Aj )⋅100; for enclosed-space exposure, 
ρ is compared with Mp(Ai)⋅VL⋅100. The simulation is rerun with different mask-usage and restriction scenarios without rerunning the full crowd simulation.
- **Output**: Time-series curves of infected population percentage over a 5-day simulation for each scenario and mask condition;
  comparative analysis of unrestricted, slightly restricted, and severely restricted mobility scenarios;
  contact-tracing logs that allow following individual agents through their daily whereabouts and identifying likely infection sites;
  and a visual 3D city in Unity showing agents, mask usage (correctly worn blue mask, incorrectly worn red mask under the chin),
  and infection status highlighted by a yellow-to-red border.
  The recorded interaction data can be reused to evaluate multiple epidemiological scenarios quickly.

## Semantic Level

<!-- Pick exactly one primary, optionally list secondary. -->

- [ ] Low-level (trajectories / velocity / motion primitives)
- [√] Mid-level (activities / navigation goals / interaction rules)
- [ ] High-level (natural language / social intention / world knowledge)

**Why:** Agents follow role-based daily/weekly agendas, move between semantically tagged places, 
and retrieve behavior instructions from smart objects to perform tasks such as working, shopping, dining, or queueing. 
Agent–agent and agent–environment interactions are explicitly recorded as close contacts and place entries/exits.

## Generation Mechanism

<!-- Pick exactly one primary, optionally list secondary. -->

- [√] Rule-based simulation
- [ ] Data-driven learning (supervised / imitation)
- [ ] Neural behaviour generation (RL / VAE / GAN)
- [ ] Generative models (diffusion / transformer for behaviour)
- [ ] LLM-based agents
- [ ] Multi-agent systems

**Why:** Agents receive role-based daily/weekly agendas, follow timed tasks, and retrieve stored behavioral instructions 
from semantically augmented places and smart objects. Unity handles movement, collision detection, and interaction recording, 
while disease propagation is computed by a parameterized stochastic Doob–Gillespie-like model. 


## Simulation Target

- [ ] Individual virtual human
- [ ] Small groups (2–10)
- [ ] Dense crowds (tens–hundreds)
- [√] Large-scale virtual worlds (thousands+)
- [√] Urban environments

**Why:** The experiment builds a small virtual city composed of 9 buildings containing apartments, restaurants, supermarkets, and offices, 
populated by 5,376 agents who live in households and interact with the city’s semantic elements.

## Crowd Simulation Aspect

- **Individual behaviour**:Each agent is assigned to an apartment/household and a role (office worker, restaurant worker, supermarket worker, retired/unemployed).
  It follows a role-based daily/weekly agenda: leaving home, going to work, having lunch/dinner, visiting supermarkets, etc.
  Inside semantically augmented places, the agent retrieves stored behavioral instructions and performs atomic steps—
  e.g., in a restaurant: queue at the welcome desk, sit at an assigned table, wait for the waiter, order, eat, and pay at the cash register.
  Agents carry masks (correctly worn, incorrectly worn, or none), can become infected, and can be traced individually through their whereabouts and contacts.
- **Group behaviour**: Because agendas and place semantics are consistent,
  agents repeatedly encounter the same small set of people at home, work, and nearby services, which creates realistic group-level contact patterns.
  In fact, their framework is intended for tracing interactions up to the individual level, not to perform a whole-population statistical simulation.
- **Emergent behaviour**: The main emergent phenomenon is the population-level spread of infection over time.
  Contact and enclosed-space exposure rules produce infection curves with an incubation-driven slope change after about the third day.
  Mask usage, incorrect mask wearing, and mobility restrictions produce clearly different infection percentages
- **Scalability**: The experiment simulates a city of 9 buildings and 5,376 agents over 5 days, with each scenario repeated 10 times and averaged.
  The crowd simulation records all agent–agent and agent–place interactions;
  the disease-spread stage runs as a separate library and is almost instantaneous for the studied cases,
  but it still depends on the number of recorded interactions, which grows with the number of agents.
  Unity is framerate-locked; for moderate agent counts the simulation can run faster than real time by advancing several simulation steps per rendered frame,
  but with many agents the crowd simulation can fall below real-time and produce visual lag.
  The paper does not report a formal scaling limit beyond the 5,376-agent city,
  and notes that the framework is intended for individual-level interaction tracing rather than whole-population statistical simulation.

## Strengths

Bridges city semantics and crowd behavior: 
The framework links semantically augmented places and smart objects with role-based daily/weekly agendas, 
so agents can move through a city and interact with apartments, offices, restaurants, and supermarkets in a consistent, traceable way.

Detailed agent–agent and agent–environment interaction recording: 
The simulation records close contacts, entries/exits from enclosed spaces, occupancy lists, and timestamps, 
enabling individual-level contact tracing rather than only aggregate population statistics.

Individual traceability: 
The framework can follow a single agent through a day or week, identify likely infection sites, 
and verify consistent behavior such as returning to the same home and meeting the same co-workers or household members.

Visual decision-support tool: 
Unity visualization shows agents, correct versus incorrect mask wearing, and infection status, 
which the authors argue can help policymakers and the public understand the impact of restrictions.

Models mask usage and varying protection levels: 
The model explicitly incorporates mask-wearing behavior and different protection factors, including well-fitted masks with 75–98% protection, 
no mask (10% protection factor), and incorrectly worn masks whose effectiveness is reduced by 50%. It evaluates all-masked, “real-world” mixed-compliance, 
and no-mask scenarios, and integrates mask protection into both close-contact and enclosed-space viral-load calculations.

## Limitations

Paper-acknowledged:

Virus modeling is out of scope: 
The paper uses a general parameterized virus model rather than modeling the virus itself, 
so biological details are simplified and adjustable rather than validated.

Performance can fall below real time: 
Unity is framerate-locked; with many agents the simulation can exceed real-time requirements and produce visual lag. 
The authors recommend recording simulations as video for outreach purposes.

Individual-level tracing, not whole-population statistics: 
The framework is intended for tracing interactions up to the individual level, not for whole-population statistical simulation.

Simplified mask protection assumption: 
The model assumes mask protection affects the wearer and nearby agents equally; 
the authors note it could be extended to separate self-protection and protection of others.

Own critical notes:

No empirical contact-data validation: 
The results are compared with a theoretical SIR model and literature, 
but not against real contact-tracing or mobility data. The SIR parameter fit is described as a rough parameter sweep.

Simplistic infection model: 
Enclosed-space viral load is a linear sum of infected occupants weighted 
by mask protection; ventilation, room size, airflow, dose accumulation, directional protection, and superspreading are not modeled.

Manual semantic authoring effort is not evaluated: 
Smart-object behaviors and place instructions must be authored; 
the paper does not report authoring time, error rates, or a user study with designers or policymakers.

## Relation to Our Review

<!-- Tick all that apply. -->

- [√] Background
- [√] Taxonomy
- [√] Method comparison
- [√] Future direction

**Informs (adds):** 
Q1 — How have traditional crowd simulations represented human behavior? 
This paper is a representative of semantic city + smart-object + agenda-driven rule-based simulation. 
Individual behavior is represented as role-based daily/weekly agendas tied to semantically tagged places 
(apartments, offices, restaurants, supermarkets), and place-internal behavior is stored in the objects themselves as retrievable instruction sequences. 

Q2 — What limitations exist in rule-based and data-driven approaches? 
As a rule-based method, its limitations directly support Q2: semantic information and place behaviors must be authored manually; 
agent–agent interactions are mainly collision-based close contacts and queues rather than rich social behaviors; 
behavioral variety is limited to role-based agendas; and the simulation can fall below real-time with many agents. 

Q5 — What challenges remain for realistic virtual world population? 
The paper's acknowledged and observable limitations map onto Q5: simplified virus model, framerate/performance limits with many agents, 
no whole-population statistical simulation, limited agenda variation, 
simplified mask-protection assumptions, no empirical contact-data validation, narrow scenario coverage, and manual semantic authoring effort.

## Personal Notes

<!-- Optional: open-ended reflections, things to bring to the next meeting. -->

- **Research questions inspired**:Crowd simulation can also be driven by social relevance—studying epidemic spread, policy effects,
  and urban planning—not only visual realism or generic behavior generation.
  High-level crowd modeling can thus contribute to real-world decision support.
- **Potential limitations**:
- **Possible connections**:
