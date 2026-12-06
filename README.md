# Infernal Machine Works

> **Building machines that build machines.**
> Open infrastructure for autonomous and AI-assisted engineering — from reasoning to reality.

![](https://raw.githubusercontent.com/Infernal-Machine-Works/.github/refs/heads/master/_images/profile002.png)

**Infernal Machine Works** is a collection of open-source tools for building systems that can design, simulate, validate, manufacture and operate things in the real world.

Modern language models are remarkably capable reasoning engines. They can write software, reason about mechanical designs, plan experiments, analyze data and operate tools. But reasoning alone does not make an autonomous engineer. It needs machinery around it.

It needs persistent projects and artifacts. It needs deterministic tools. It needs simulators that can tell it when an idea does not work. It needs CAD and CAM systems, software tests, hardware interfaces, machine controllers and ways to safely interact with physical equipment.

**Infernal Machine Works builds that machinery.**

## Tools on the Factory Floor

Some of the machinery is already available. These public projects can be used independently; follow their setup guides for the supported software versions and operating modes.

| Tool | What it does | Current scope and setup |
| --- | --- | --- |
| [mcpInkscape](https://github.com/tspspi/mcpinkscape) | Gives agents tools for editable vector graphics, illustrations, diagrams and documentation, including rendering and export. | RC1 / work in progress. Offline SVG and live Inkscape editing, with managed launch, bridge activation, recovery, save-on-shutdown and interactive handoff on Unix graphical sessions. [Setup and quick start](https://github.com/tspspi/mcpinkscape#installation). |
| [mcpBlender](https://github.com/Infernal-Machine-Works/mcpBlender) | Gives agents tools for 3D assets, materials, animation, rendered illustrations and video assembly in Blender. | Work in progress. GUI/headless workflows; live qualification currently covers FreeBSD with Blender 5.0.1. [Setup and quick start](https://github.com/Infernal-Machine-Works/mcpBlender#installation). |
| [mcpFreeCAD](https://github.com/Infernal-Machine-Works/mcpFreeCAD) | Gives agents tools for parametric CAD, assembly checks, dimensioned drawings and finite element studies, with optional optical ray tracing and material assignments. | Build meshes, run supported CalculiX or Elmer analyses, inspect result fields and compare design parameters. Solver execution requires the corresponding external solver; ray tracing requires OpticsWorkbench. [Setup](https://github.com/Infernal-Machine-Works/mcpFreeCAD#installation), [drawings](https://github.com/Infernal-Machine-Works/mcpFreeCAD/blob/master/docs/techdraw.md), [FEM](https://github.com/Infernal-Machine-Works/mcpFreeCAD/blob/master/docs/fem-solvers.md), [optics](https://github.com/Infernal-Machine-Works/mcpFreeCAD/blob/master/docs/optics.md). |
| [mini-apigw](https://github.com/Infernal-Machine-Works/mini-apigw) | Routes model and image-generation requests to multiple backends, with scheduling, shared-resource serialization and usage accounting. | Work in progress; supports a defined set of OpenAI-compatible endpoints. [Setup and configuration](https://github.com/Infernal-Machine-Works/mini-apigw#installation). |
| [v4lliveview](https://github.com/Infernal-Machine-Works/v4lliveview) | Provides a FreeBSD V4L2 camera tee so capture clients and live observers can share camera frames. | FreeBSD-specific, with foreground preview and headless variants. [Build and usage](https://github.com/Infernal-Machine-Works/v4lliveview#canonical-builds). |

Tools are published incrementally as the wider infrastructure develops. The descriptions above cover what is available in the linked public projects; the engineering loop below describes the larger direction.

### A Look at the Workbench

* **Editable graphics:** the [Inkscape walkthrough](https://www.tspi.at/2026/09/13/llminkscape.html) follows an agent creating A0 posters, with editable SVG results, rendered views and export review. The document remains something a person can open and change afterward.
* **Mechanical design:** the [FreeCAD walkthrough](https://www.tspi.at/2026/08/06/llmfreecad.html) shows agent-driven modeling and inspection, including a planetary gearbox that was subsequently printed. It illustrates a design-and-check workflow; the linked public repository defines the available tool surface.

* **Design studies:** the [FreeCAD parameter study](https://github.com/Infernal-Machine-Works/mcpFreeCAD#fem-parameter-study-demonstration) varies a part’s dimensions and compares volume and stress, then checks a promising candidate with a finer mesh. The [electrostatic example](https://github.com/Infernal-Machine-Works/mcpFreeCAD#fem-electrostatic-voltage-sweep) shows how changing an electrode voltage changes the modeled field. Both illustrate numerical workflows; physical performance needs its own evidence.

The useful pattern is the same: make something, inspect it, find what is wrong, and improve it. Occasionally the first version even fits.

## From Reasoning to Reality

The central idea behind Infernal Machine Works is simple:

> **Reasoning proposes. Deterministic systems verify.**

* A language model can propose a mechanical assembly, but geometry software can determine whether its parts actually collide.
* It can generate a machining strategy, but a CAM simulator can determine whether the tool crashes into the workpiece.
* It can write software, but compilers and test suites as well as proof assistants determine whether that software works.
* It can plan the movement of a robot, but kinematic and physical simulation can determine whether that movement is possible.
* And ultimately, sensors and measurements determine whether the physical result agrees with the model.

The goal is therefore not to replace conventional engineering software with language models. Instead, _Infernal Machine Works_ connects reasoning systems with the enormous ecosystem of deterministic engineering tools that already exists - and builds the missing infrastructure required to close the loop between them.

```
                       ┌───────────────┐
                       │    Intent     │
                       │ Human / Agent │
                       └───────┬───────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Reasoning & Planning│
                    │ LLM · Planner · HTN │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
              ┌────►│      Engineering    │────┐
              │     │ CAD · Code · Control│    │
              │     └──────────┬──────────┘    │
              │                │               │
              │                ▼               │
              │     ┌─────────────────────┐    │
              │     │ Simulation & Testing│    │
              │     │ Physics · Geometry  │    │
              │     │ Software · Machines │    │
              │     └──────────┬──────────┘    │
              │                │               │
              │          failure / feedback    │
              └────────────────┘               │
                                               │
                                      validated│
                                               ▼
                                    ┌─────────────────┐
                                    │   Real World    │
                                    │ CNC · Printers  │
                                    │ Robots · Labs   │
                                    └────────┬────────┘
                                             │
                                        measurement
                                             │
                                             └──────► feedback
```

The interesting part is not any individual box. It is the **closed engineering loop**.

## What We Build

Infernal Machine Works contains projects spanning the different layers required for autonomous engineering.

### Engineering Automation

Interfaces and tools that allow software agents to work with conventional engineering environments.

This includes areas such as:

* parametric CAD
* automated assembly design
* CAM and toolpath generation
* manufacturability analysis
* electronics and hardware design
* machine configuration
* engineering artifact management

mcpFreeCAD connects the model to the drawing sheet: create dimensioned views, inspect them and deliver the drawings as images, SVG or PDF. With OpticsWorkbench installed, agents can also build optical scenes and trace rays. Material assignments keep the intended physical properties attached to the parts they describe.

The objective is not merely to generate files, but to make engineering operations **inspectable, scriptable and verifiable**.

### Documentation & Visual Production

Engineering also produces drawings, explanations and instructions. Someone eventually has to understand what the machine is supposed to do, how its parts fit together and which way round the suspicious-looking bracket goes.

The Drawing Office covers:

* technical illustrations and editable vector graphics
* diagrams, schematics and annotated views
* documentation figures, posters and layout
* 3D illustrations, model visualization and rendered assets
* animation and video assembly
* rendered previews and review of exported documents

[mcpInkscape](https://github.com/tspspi/mcpinkscape) handles vector documents; [mcpBlender](https://github.com/Infernal-Machine-Works/mcpBlender) brings 3D scenes, animation and video work into the Drawing Office. Editable source documents and rendered feedback let both people and agents inspect and revise the result.

### Simulation & Validation

Simulation and validation provide feedback throughout the engineering loop. Depending on the problem, this may involve:

* geometric and collision analysis
* robot kinematics
* machine simulation
* CAM verification
* physics simulation
* numerical models
* software test suites
* hardware-in-the-loop testing
* measurement and inspection

With mcpFreeCAD, that feedback can stay close to the design: generate a volume mesh, set materials and boundary conditions, run a supported CalculiX or Elmer study, and inspect numerical fields and contour views. Parameter studies compare alternatives, while refinement checks show how the chosen result changes with the mesh. The supported models cover mechanics, heat, electrical and magnetic fields, and selected flow, transport and vibration problems. Each study still needs appropriate physical assumptions and boundary conditions.

These systems provide objective feedback that can be fed back into the reasoning process. An agent should not need to *believe* that its design works when it can simply test it.

### Agents & Orchestration

Engineering work involves decomposition, experimentation, testing, revision and integration. _Infernal Machine Works_ explores infrastructure for keeping that process running across tasks and sessions, including:

* task decomposition and planning
* tool orchestration
* hierarchical task networks
* coding and engineering agents
* multi-agent workflows
* persistent execution
* distributed workers
* automated test-and-repair loops

The aim is to move from isolated model invocations toward persistent engineering processes.

### Machines & Robotics

Eventually, engineering leaves the computer. Projects in this area provide interfaces between software agents and physical systems such as:

* robots
* CNC machines
* 3D printers
* laboratory equipment
* sensors
* actuators
* custom automation hardware

Physical execution is treated as another stage of the engineering pipeline rather than as a magical final `run()` call.

### Hardware Interfaces

Sometimes the missing abstraction lives much further down the stack.

Infernal Machine Works may therefore also contain operating-system and hardware infrastructure where existing interfaces make automation unnecessarily difficult.

Examples include:

* userspace hardware drivers
* generic PCIe interfaces
* machine communication protocols
* sensor and actuator interfaces
* embedded controllers
* hardware abstraction layers

The guiding principle is to expose useful hardware capabilities through small, understandable and composable interfaces.

### Infrastructure

Autonomous engineering also requires decidedly unglamorous infrastructure. Fortunately, we like that stuff too.

Projects may include:

* API gateways
* secure networking and VPN infrastructure
* distributed execution
* service discovery
* artifact storage
* versioning and provenance
* authentication and authorization
* monitoring and logging
* project and knowledge infrastructure

These components form the plumbing underneath the more visible engineering systems.

## Engineering Philosophy

Infernal Machine Works is built around a few principles.

### Reasoning proposes. Deterministic systems verify.

Language models are powerful reasoning tools, but plausibility is not verification.

Whenever possible, generated results should be checked by software whose behaviour is constrained by mathematics, physics, formal rules or direct measurement.

### Simulation before actuation.

Trying things is useful. Trying them in a simulator first is usually cheaper.

Any operation capable of damaging a machine, workpiece or environment should have opportunities for deterministic validation before physical execution.

### Validation before fabrication.

A CAD model being syntactically valid does not make it manufacturable. A toolpath existing does not make it safe. A robot trajectory reaching its destination does not make it collision-free.

Each stage should expose validators appropriate to its domain.

### Tests before trust.

Generated software is software. Compile it. Test it. Exercise it. Break it. The same philosophy applies beyond source code.

### Artifacts, not conversations.

Engineering produces persistent objects: source trees, CAD models, simulations, measurements, manufacturing plans, documentation and revisions. These should exist independently of whichever agent happened to create them. Artifacts should be versioned, discoverable and reproducible wherever practical.

### Open interfaces over monoliths.

* A simulator should not have to know which language model is using it.
* A machine interface should not care which planner generated its command.
* A CAD system should expose operations that can be used by humans, scripts or autonomous agents alike.

Small interfaces allow components to be replaced, combined and understood.

### Humans remain part of the system.

Autonomy is a spectrum, not a switch. The same infrastructure should support everything from a human asking an agent to perform one operation to long-running autonomous engineering loops.

Intermediate state should remain inspectable, and humans should be able to intervene where appropriate.

## The Autonomy Ladder

Infernal Machine Works does not assume that engineering suddenly jumps from manual work to complete autonomy.

Instead, increasingly capable systems can be constructed incrementally:

```
        Human engineering
               │
               ▼
      AI-assisted operations
               │
               ▼
       AI-generated designs
               │
               ▼
   Automated validation & repair
               │
               ▼
 Simulation-driven iteration
               │
               ▼
 Automated manufacturing planning
               │
               ▼
      Controlled execution
               │
               ▼
   Measurement and inspection
               │
               ▼
    ┌───────────────────────┐
    │ CLOSED ENGINEERING    │
    │         LOOP          │
    └───────────────────────┘
               │
               └──────────────► iterate
```

Projects operate at different points on this ladder. Each explicit, testable interface makes both human and machine-driven engineering easier, even when the next step still needs a person.

## The Factory Floor

The organization is intentionally broader than a single application or agent framework.

Repositories generally belong to one or more parts of the factory:

* **The Design Office**: CAD, CAM and engineering automation.
* **The Drawing Office**: Documentation, vector graphics, 3D illustrations, animation and video production.
* **The Simulation Department**: Physics, geometry, machine simulation and deterministic validators.
* **The Control Room**: Agents, planners, orchestration and execution infrastructure.
* **The Machine Shop**: Robotics, manufacturing and physical automation.
* **The Hardware Department**: Drivers, embedded systems and hardware interfaces.
* **The Infrastructure Basement**: Networking, APIs, distributed execution, storage and all the machinery everyone notices only when it stops working.

Individual projects are intended to remain useful independently wherever possible. One should not need to adopt an entire software stack merely because one particularly strange machine in the basement happens to solve your problem.

## Building Machines That Build Machines

The long-term experiment behind Infernal Machine Works is larger than automating individual engineering programs. We want to find out how far an engineering process can be closed.

* Can an agent turn an objective into a design?
* Can software independently determine whether that design is mechanically valid?
* Can simulation identify its weaknesses?
* Can the agent use those results to improve it?
* Can manufacturing constraints become part of that feedback?
* Can the resulting part be fabricated, measured and compared against its intended properties?
* Can what was learned become part of the next design?

None of these questions requires a magical artificial general engineer. They require reasoning systems surrounded by good tools. And those tools can be built one at a time.

## Status

Infernal Machine Works is an experimental engineering project.

The public tools above are at different stages of development; their repositories document the supported workflows and current limits. Other parts of the wider system remain prototypes or design work. Interfaces may change while we learn what autonomous engineering actually requires in practice.

Expect machinery. Expect experiments. Occasionally expect smoke.

<!--
## Contributing

Contributions, experiments and strange machinery are welcome.

Projects should generally favor:

* open and documented interfaces
* reproducible behavior
* deterministic validation where possible
* modular components
* inspectable intermediate state
* interoperability with existing engineering tools
* designs that remain useful without requiring a particular language model or AI provider

The objective is not to build one enormous autonomous-engineering application (yet).

It is to build the pieces from which many such systems can be assembled.
-->

---

<p align="center">
  <strong>INFERNAL MACHINE WORKS</strong><br>
  <em>Building machines that build machines.</em>
</p>

