---
title: Project Scheduling Techniques - Network Diagrams, CPM, and Gantt Charts (Software Project Management, Lecture 7)
aliases:
  - Network Diagrams and CPM
  - Critical Path Method
  - Gantt Charts and Project Baseline
  - Software Project Management Lecture 7
tags:
  - software-project-management
  - project-scheduling
  - network-diagram
  - critical-path-method
  - cpm
  - float-slack
  - gantt-chart
  - project-baseline
---

# Project Scheduling Techniques

## Contents

- [[#1. Prerequisites and Terminology|1. Prerequisites and Terminology]]
- [[#2. Network Diagrams|2. Network Diagrams]]
- [[#3. The Critical Path Method (CPM)|3. The Critical Path Method (CPM)]]
- [[#4. Gantt Charts|4. Gantt Charts]]
- [[#5. Project Baseline|5. Project Baseline]]
- [[#6. Quick Reference and Pitfalls|6. Quick Reference and Pitfalls]]

> [!warning] Notation Clash
> Several symbols in this lecture are used twice.
> - $F$ is the **project finish time** found by the forward pass, and **F** is also the name of a task (Polish Y) in the CPM example. This note writes "task F" for the task and $F$ for the finish time.
> - $T$ is the **target finish time**, while T1 to T12 are **task names** in the network diagram example.
> - $t$ is a task's duration and $S$ is the project start time.
> - In the CPM example, "Start" and "Finish" are diagram nodes, while task A (named "Start") and task H (named "Finish") are separate zero-duration tasks.

---

## 1. Prerequisites and Terminology

### 1.1 Scheduling Recap

**Project scheduling** is planning, organizing, and sequencing project tasks so the project finishes on time. It gives a roadmap of **what** must be done, **when**, and **who** is responsible, and it helps managers allocate resources, minimize risks, and track progress against deadlines. This is the same definition as in Lecture 6.

Lecture 7 moves from the definition to the working tools:

| Tool | Role |
| :--- | :--- |
| **Network diagram** | Shows tasks and their dependencies |
| **Critical Path Method (CPM)** | Finds the longest dependent path and the slack of every task |
| **Gantt chart** | Puts tasks on a calendar |
| **Project baseline** | Records the plan so drift can be measured |

### 1.2 Scheduling Prerequisites

A schedule is only meaningful if the following are in place.

| Prerequisite | What must be true |
| :--- | :--- |
| **Tasks identification** | All tasks are identified, and the interdependencies between them are indicated. |
| **Resources validation** | Resources and timing estimates are allocated to tasks. |
| **Defined responsibilities** | Every scheduled task is assigned to a specific team member. |
| **Defined outcomes** | Work products are defined for every scheduled task. |
| **Defined milestones** | Every task or group of tasks is associated with a project milestone to track progress. |

> [!important] When Is a Milestone Reached?
> A milestone is accomplished after one or more related work products have been **reviewed for quality and approved**. Finishing the work is not enough; the output has to pass review.

### 1.3 Important Terms

| Term | Meaning |
| :--- | :--- |
| **Activity / node / task / job** | An individual task that makes up the project; work that must be completed. |
| **Dependencies** | Logical relationships between activities, showing which tasks must start or finish before others can move forward. |
| **Precedence** | A task that must occur before another has precedence over that other task. |
| **Concurrence** | Concurrent tasks can occur at the same time (in parallel). |
| **Float or slack** | The amount of time an activity can be delayed without affecting the overall project deadline. |
| **Milestone** | A task with a **duration of zero**; a checkpoint marking major progress, such as phase completion or a key deliverable. |

> [!note] Float and Slack
> "Float" and "slack" name the same quantity. The CPM slides later use the term **slack** and the symbol $TS$.

---

## 2. Network Diagrams

### 2.1 Purpose

A **network diagram** is a visual representation of project tasks and their dependencies. It shows the flow of work, the sequence of tasks, and the relationships between them. This helps project managers understand project complexity, communicate, make decisions, and optimize resource allocation.

### 2.2 Two Formats: AOA and AON

| Format | Full name | How a task is drawn |
| :--- | :--- | :--- |
| **AOA** | Activity on Arrow | The task is the **arrow**; circles (numbered 1, 2, 3 in the slide) sit between tasks. |
| **AON** | Activity on Node | The task is the **box (node)**; arrows show the order between tasks. |

In both formats each task is labelled with an **identifier** (usually a letter or code) and a **duration** (in a time unit such as days).

> [!todo] Asset Placeholder - Image
> **AOA and AON comparison figure.** Top: two AOA drawings, each a chain of three circles joined by two arrows. The first labels the arrows "Design UI" and "Build UI" with durations 16 and 12 and circles numbered 1, 2, 3. The second labels the arrows "A,15" and "B,12" with empty circles. Bottom: an AON drawing with two boxes, "Design UI" (15) pointing to "Build UI" (12), and a small node-template box beneath it.

> [!warning] Inconsistencies in the Slide Figure
> - Design UI is shown with duration **16** in the first AOA drawing, **15** in the AON drawing, and the matching task is "A,15" in the second AOA drawing. Build UI is 12 in all of them. The slide does not explain the difference.
> - The small node-template image under the AON diagram is blurry. Only "Early Start", "Early Finish", and "Late Start" are legible, so its other fields are not reconstructed here. The later CPM slides use the fields ES, EF, LS, and LF.

### 2.3 Task Dependency Relationships

Dependencies describe how task B (the later task) is tied to task A (the earlier task). Lecture 6 listed these four types by name; Lecture 7 gives the rules.

| Type | Rule | Link in the diagram |
| :--- | :--- | :--- |
| **Finish-to-Start (FS)** | B cannot **start** till A **finishes** | Finish of A to start of B |
| **Start-to-Start (SS)** | B cannot **start** till A **starts** | Start of A to start of B |
| **Finish-to-Finish (FF)** | B cannot **finish** till A **finishes** | Finish of A to finish of B |
| **Start-to-Finish (SF)** | B cannot **finish** till A **starts** | Start of A to finish of B |

> [!todo] Asset Placeholder - Image
> **Four dependency diagrams.** Four small boxed drawings, each with two bars A and B joined by an arrow. FS: B sits below and to the right of A, arrow from the end of A to the start of B. SS: B is below A and starts at the same left edge, arrow from the start of A to the start of B. FF: B ends under the end of A, arrow from the end of A to the end of B. SF: A sits upper right and B lower left, arrow from the start of A to B.

### 2.4 Example Network Diagram

The slide gives a table of twelve activities. The entry in parentheses next to a dependency (for example "T1 (M1)") is not explained on the slide. In the diagram, each milestone oval sits between the finished predecessor tasks and the task that depends on them. This note therefore reads M1 to M8 as the **milestones that gate** the dependent tasks.

| Activity | Duration (days) | Dependencies |
| :---: | :---: | :--- |
| T1 | 8 | None |
| T2 | 15 | None |
| T3 | 15 | T1 (M1) |
| T4 | 10 | None |
| T5 | 10 | T2, T4 (M2) |
| T6 | 5 | T1, T2 (M3) |
| T7 | 20 | T1 (M1) |
| T8 | 25 | T4 (M5) |
| T9 | 15 | T3, T6 (M4) |
| T10 | 15 | T5, T7 (M7) |
| T11 | 7 | T9 (M6) |
| T12 | 10 | T11 (M8) |

The slide's drawing, redrawn from the table and figure (rectangles are tasks, ovals are milestones, direction follows the dependency table):

```mermaid
flowchart LR
    ST(["start"]) --> T1["T1<br/>8 days"]
    ST --> T2["T2<br/>15 days"]
    ST --> T4["T4<br/>10 days"]
    T1 --> M1(["M1"])
    T1 --> M3(["M3"])
    T2 --> M3
    T2 --> M2(["M2"])
    T4 --> M2
    T4 --> M5(["M5"])
    M1 --> T3["T3<br/>15 days"]
    M1 --> T7["T7<br/>20 days"]
    M3 --> T6["T6<br/>5 days"]
    M2 --> T5["T5<br/>10 days"]
    M5 --> T8["T8<br/>25 days"]
    T3 --> M4(["M4"])
    T6 --> M4
    M4 --> T9["T9<br/>15 days"]
    T9 --> M6(["M6"])
    M6 --> T11["T11<br/>7 days"]
    T11 --> M8(["M8"])
    M8 --> T12["T12<br/>10 days"]
    T5 --> M7(["M7"])
    T7 --> M7
    M7 --> T10["T10<br/>15 days"]
    T8 --> FIN(["Finish"])
    T10 --> FIN
    T12 --> FIN

    classDef task fill:transparent,stroke:#3498db,stroke-width:2px
    classDef ms fill:transparent,stroke:#f39c12,stroke-width:2px
    classDef ends fill:transparent,stroke:#9b59b6,stroke-width:2px
    class T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12 task
    class M1,M2,M3,M4,M5,M6,M7,M8 ms
    class ST,FIN ends
```

Observations from the table and diagram:

- **T1, T2, and T4** have no dependencies, so they hang directly from the start and can run concurrently.
- **T8, T10, and T12** have nothing depending on them, so they connect to the finish.
- **T3 and T7** both wait only for T1 (milestone M1), so they can also run in parallel with each other.
- The slide's lines have no arrowheads, so the direction of flow comes from the dependency table.
- The slides do not compute the critical path for this network. An optional exercise is in [[#3.6 Extra Practice|3.6]].

### 2.5 Uses of Network Diagrams

| Use | What it gives the manager |
| :--- | :--- |
| Visualize the flow of work | How tasks connect and how the project progresses from start to finish |
| Identify dependencies and constraints | Early view of bottlenecks and potential issues to plan around |
| Calculate float (slack) | Which tasks have scheduling flexibility and which have none |
| Determine the critical path | Which tasks directly affect the project finish date (the tasks with no slack) |

---

## 3. The Critical Path Method (CPM)

### 3.1 Idea and Definition

**CPM** is a network diagramming technique, built on network diagrams, that identifies the **longest sequence of dependent tasks**. That sequence is the **Critical Path (CP)**.

The project cannot finish until every path from start to finish is complete, so the longest path decides the earliest possible finish.

| Task group | Scheduling consequence |
| :--- | :--- |
| **Critical path tasks** | Must start and finish on time, because they affect the completion date. |
| **Non-critical tasks** | Can be delayed within their slack without affecting the completion date. |

```mermaid
flowchart LR
    P1["1. Draw network<br/>Start, tasks, Finish"] --> P2["2. Forward pass<br/>ES and EF, project finish F"]
    P2 --> P3["3. Set target T >= F"]
    P3 --> P4["4. Backward pass<br/>LF and LS"]
    P4 --> P5["5. Slack<br/>TS = LS - ES"]
    P5 --> P6(["Zero-slack tasks form the critical path"])

    style P1 fill:transparent,stroke:#3498db,stroke-width:2px
    style P2 fill:transparent,stroke:#f39c12,stroke-width:2px
    style P3 fill:transparent,stroke:#7f8c8d,stroke-width:2px
    style P4 fill:transparent,stroke:#f39c12,stroke-width:2px
    style P5 fill:transparent,stroke:#2ecc71,stroke-width:2px
    style P6 fill:transparent,stroke:#9b59b6,stroke-width:2px
```

### 3.2 Example Problem and Drawing the Network

The running example uses these tasks. Times are in **minutes**.

| Task | Description | Immediate predecessors | Time (min) |
| :---: | :--- | :--- | :---: |
| A | Start | None | 0 |
| B | Get materials for X | A | 10 |
| C | Get materials for Y | A | 20 |
| D | Turn X on lathe | B, C | 30 |
| E | Turn Y on lathe | B, C | 20 |
| F | Polish Y | E | 40 |
| G | Assemble X and Y | D, F | 20 |
| H | Finish | G | 0 |

**Rules for drawing the network:**

1. Tasks with no predecessor connect to **Start**.
2. Tasks with no successors connect to **Finish**.
3. Start and Finish have a duration of $0$.
4. The result is a finite number of arrow paths from Start to Finish.
5. The total time of a path is the **sum of its task times**.
6. The path with the **longest total time** is the critical path.

```mermaid
flowchart LR
    ST(["Start"]) --> A["A, 0"]
    A --> B["B, 10"]
    A --> C["C, 20"]
    B --> D["D, 30"]
    B --> E["E, 20"]
    C --> D
    C --> E
    E --> F["F, 40"]
    D --> G["G, 20"]
    F --> G
    G --> H["H, 0"]
    H --> FIN(["Finish"])

    classDef node fill:transparent,stroke:#3498db,stroke-width:2px
    classDef crit fill:transparent,stroke:#2ecc71,stroke-width:3px
    classDef ends fill:transparent,stroke:#9b59b6,stroke-width:2px
    class B,D node
    class A,C,E,F,G,H crit
    class ST,FIN ends
    linkStyle 0,2,6,7,9,10,11 stroke:#2ecc71,stroke-width:3px
```

The network has four distinct paths. The slide lists the totals in one unlabelled row (100, 70, 60, 90); recomputing each path confirms they match the listed paths in order.

| Path | Sum of task times | Total |
| :--- | :--- | :---: |
| A, C, E, F, G, H | $0 + 20 + 20 + 40 + 20 + 0$ | **$100$ (critical path)** |
| A, C, D, G, H | $0 + 20 + 30 + 20 + 0$ | $70$ |
| A, B, D, G, H | $0 + 10 + 30 + 20 + 0$ | $60$ |
| A, B, E, F, G, H | $0 + 10 + 20 + 40 + 20 + 0$ | $90$ |

Listing every path works here, but large projects have many paths. An algorithm is needed to find the critical path efficiently, and it also produces slack for every task.

### 3.3 Forward Pass

The forward pass works from the start to the end and finds the **earliest** times.

| Symbol | Meaning |
| :---: | :--- |
| $S$ | Project start time, marked to the left and right of Start |
| $ES$ | Earliest Start of a task |
| $t$ | Task duration |
| $EF$ | Earliest Finish of a task, $EF = ES + t$ |
| $F$ | Project finish time, the value reached at Finish |

> [!important] Forward Pass Procedure
> 1. Mark the value of $S$ to the left and right of Start.
> 2. Pick any unmarked task **all of whose predecessors are marked**.
> 3. Mark to the **left** of the task the **largest** number to the right of its immediate predecessors. This is $ES$:
>    $$ES = \max\{EF \text{ of immediate predecessors}\}$$
> 4. Add the task time and mark the result to the **right**:
>    $$EF = ES + t$$
> 5. Stop when Finish is reached.

^forward-pass

A task with several predecessors has to wait for the **slowest** one, which is why the maximum is used. As presented, the algorithm treats every dependency as finish-to-start. The slides do not show how SS, FF, or SF links would be handled.

Applying it to the example with $S = 0$:

| Task | $t$ | Immediate predecessors | $ES$ | $EF = ES + t$ |
| :---: | :---: | :--- | :--- | :---: |
| A | 0 | Start | $0$ | $0$ |
| B | 10 | A | $0$ | $10$ |
| C | 20 | A | $0$ | $20$ |
| D | 30 | B, C | $\max(10, 20) = 20$ | $50$ |
| E | 20 | B, C | $\max(10, 20) = 20$ | $40$ |
| F | 40 | E | $40$ | $80$ |
| G | 20 | D, F | $\max(50, 80) = 80$ | $100$ |
| H | 0 | G | $100$ | $100$ |

Finish receives $100$ from H, so the project finish time is $F = 100$. This equals the length of the critical path found in 3.2.

### 3.4 Backward Pass

The forward pass gives the earliest possible finish $F$. Now a **target finish time** $T$ is chosen, with $T \ge F$. The target is usually a specific calendar date, such as October 1, 2026 in the slide's example. The backward pass answers: *what is the latest date the project can be started, and how late can each task be?*

| Symbol | Meaning |
| :---: | :--- |
| $T$ | Target finish time of the project, $T \ge F$ |
| $LF$ | Late Finish: the latest time a task can finish without delaying the project beyond $T$ |
| $LS$ | Late Start, $LS = LF - t$ |

> [!important] Backward Pass Procedure
> 1. Mark the value of $T$ to the left and right of Finish.
> 2. Pick any unmarked task **all of whose successors are marked**.
> 3. Mark to the **right** of the task the **smallest** $LS$ marked to the left of any of its immediate successors. This is $LF$:
>    $$LF = \min\{LS \text{ of immediate successors}\}$$
> 4. Subtract the task time and mark the result to the **left**:
>    $$LS = LF - t$$
> 5. Continue upstream until Start is reached, then stop.

^backward-pass

The minimum is used because a task must finish early enough that its **tightest** successor can still start on time.

Applying it to the example with $T = F = 100$:

| Task | $t$ | Immediate successors | $LF$ | $LS = LF - t$ |
| :---: | :---: | :--- | :--- | :---: |
| H | 0 | Finish | $T = 100$ | $100$ |
| G | 20 | H | $100$ | $80$ |
| F | 40 | G | $80$ | $40$ |
| E | 20 | F | $40$ | $20$ |
| D | 30 | G | $80$ | $50$ |
| C | 20 | D, E | $\min(50, 20) = 20$ | $0$ |
| B | 10 | D, E | $\min(50, 20) = 20$ | $10$ |
| A | 0 | B, C | $\min(10, 0) = 0$ | $0$ |

Reaching Start gives $LS = 0$. With $T = F$, the latest start equals the actual start $S = 0$, so there is no room to begin later.

> [!note] Reading the Slide Figure
> The annotated diagram on the slides has its numbers scattered in the text extraction. The values above were recomputed from the procedure, and they agree with the numbers visible in the figure.

### 3.5 Slack and the Critical Path

**Total slack** is the maximum amount a task can be delayed beyond its early start without delaying project completion:

$$TS = LS - ES$$

A task with $ES = LS$ has no slack. The relationship between slack and the target depends on $T$:

| Situation | Slack of critical tasks |
| :--- | :--- |
| $T = F$ | $TS = 0$, and at least one path from Start to Finish consists of critical tasks only |
| $T > F$ | $TS = T - F$ |

Slack for every task in the example (with $T = F = 100$):

| Task | $ES$ | $EF$ | $LS$ | $LF$ | $TS = LS - ES$ | Critical |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A | 0 | 0 | 0 | 0 | $0$ | Yes |
| B | 0 | 10 | 10 | 20 | $10$ | No |
| C | 0 | 20 | 0 | 20 | $0$ | Yes |
| D | 20 | 50 | 50 | 80 | $30$ | No |
| E | 20 | 40 | 20 | 40 | $0$ | Yes |
| F | 40 | 80 | 40 | 80 | $0$ | Yes |
| G | 80 | 100 | 80 | 100 | $0$ | Yes |
| H | 100 | 100 | 100 | 100 | $0$ | Yes |

The zero-slack tasks A, C, E, F, G, H form the critical path found earlier. Only B ($TS = 10$) and D ($TS = 30$) can slip without affecting the finish.

> [!tip] Cross-Check With the Path Totals
> This check is not on the slides. A task's slack equals $F$ minus the length of the longest path through it. Task B lies on A, B, E, F, G, H (total $90$), so its slack is $100 - 90 = 10$. Task D's longest path is A, C, D, G, H (total $70$), so its slack is $100 - 70 = 30$. Both match the table.

> [!todo] Asset Placeholder - Image
> **Annotated CPM network for the lathe example.** The network from 3.2 with every task box labelled: ES (left) and EF (right) from the forward pass, LS and LF from the backward pass, and TS beside each task. Start shows $S = 0$ and Finish shows $F = 100$. Tasks A, C, E, F, G, H show $TS = 0$ and are highlighted as the critical path. B shows $TS = 10$ and D shows $TS = 30$.

> [!todo] Asset Placeholder - Simulator
> **CPM calculator.** An editable task table (task ID, duration, immediate predecessors) plus a target time $T$. Outputs ES, EF, LS, LF, and TS for each task, highlights zero-slack tasks and the critical path, and can step through the forward pass and then the backward pass one task at a time.

### 3.6 Extra Practice

> [!example]- Extra Practice - CPM on the T1 to T12 Network (derived from the slide data, not on the slides)
> The network in 2.4 can be analysed with the same procedure. Durations are in days. Milestones have zero duration, so they are left out of the calculation. Tasks with no dependencies start at $S = 0$, and the finish is fed by T8, T10, and T12.
>
> **Forward pass** gives $F = 55$ days.
>
> **Backward pass** uses $T = F = 55$.
>
> | Task | $t$ | $ES$ | $EF$ | $LS$ | $LF$ | $TS$ |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | T1 | 8 | 0 | 8 | 0 | 8 | **0** |
> | T2 | 15 | 0 | 15 | 3 | 18 | 3 |
> | T3 | 15 | 8 | 23 | 8 | 23 | **0** |
> | T4 | 10 | 0 | 10 | 20 | 30 | 20 |
> | T5 | 10 | 15 | 25 | 30 | 40 | 15 |
> | T6 | 5 | 15 | 20 | 18 | 23 | 3 |
> | T7 | 20 | 8 | 28 | 20 | 40 | 12 |
> | T8 | 25 | 10 | 35 | 30 | 55 | 20 |
> | T9 | 15 | 23 | 38 | 23 | 38 | **0** |
> | T10 | 15 | 28 | 43 | 40 | 55 | 12 |
> | T11 | 7 | 38 | 45 | 38 | 45 | **0** |
> | T12 | 10 | 45 | 55 | 45 | 55 | **0** |
>
> Two joins decide most of the forward pass. T6 waits for the slower of T1 ($EF = 8$) and T2 ($EF = 15$), so $ES = 15$. T9 waits for the slower of T3 ($EF = 23$) and T6 ($EF = 20$), so $ES = 23$.
>
> The critical path is **T1, T3, T9, T11, T12**, with $8 + 15 + 15 + 7 + 10 = 55$ days.

---

## 4. Gantt Charts

### 4.1 What a Gantt Chart Shows

A **Gantt chart** displays activities as **horizontal bars across a calendar timeline**. It is useful for assigning dates, monitoring progress, tracking milestones, and showing deadlines.

| Element | Where it appears |
| :--- | :--- |
| Task list | Left side |
| Timeline | Across the top |
| Bars | Length shows task duration |
| Dependencies | For example, Task B starts after Task A |
| Milestones | For example, key deadlines |

### 4.2 Example from a Task Table

| Task | Duration | Start | End | Dependencies |
| :--- | :---: | :---: | :---: | :--- |
| Project Initiation | 3 days | Jan 1 | Jan 3 | None |
| Planning | 5 days | Jan 4 | Jan 8 | Initiation |
| Design | 7 days | Jan 11 | Jan 19 | Planning |
| Development | 10 days | Jan 20 | Feb 2 | Design |
| Testing | 5 days | Feb 3 | Feb 9 | Development |
| Launch | 1 day | Feb 10 | Feb 10 | Testing |

Reading the table:

- The six tasks form a **single chain**. Each task starts at the first date after its predecessor ends, which is the finish-to-start pattern from 2.3.
- **Duration and start-to-end dates are different measures.** Design is 7 days but spans Jan 11 to Jan 19, which is 9 calendar dates. Development is 10 days across 14 dates, and Testing is 5 days across 7 dates.
- The durations add up to $3 + 5 + 7 + 10 + 5 + 1 = 31$ days, while the schedule runs from Jan 1 to Feb 10, which is 41 dates.
- This is consistent with a calendar that skips some dates, such as non-working days. The slide does not state a working calendar or a year.

> [!todo] Asset Placeholder - Image
> **Gantt chart for the six-task example.** Date axis with ticks at Jan 1, Jan 8, Jan 15, Jan 22, Jan 29, Feb 5, and Feb 10, with month labels "January" and "February" underneath. Rows: Initiation (3 days, blue), Planning (5 days, blue), Design (7 days, green), Development (10 days, green), Testing (5 days, orange), Launch (1 day, purple). Bars step down from left to right with no overlap. The slide's image is cropped at the right edge, so the Launch bar label and the last axis label are cut off.

The bars in this chart appear to be drawn across the start-to-end dates while each label shows the duration, which is why Design and Development look slightly longer than their labels suggest.

### 4.3 Strengths and Limits

- Gantt charts **clearly show overlapping tasks**, meaning tasks that can be performed at the same time.
- Dependencies are **usually less explicit** than in a network diagram.
- Bars can be **shaded to show percentage completion** and overall project progress.

> [!todo] Asset Placeholder - Image
> **Gantt chart with progress shading.** A 2001 calendar with months May to Dec across the top and seven numbered rows: Problem Analysis, Requirements Analysis, Logical Design, Decision Analysis, Physical Design, Construction and Testing, Implementation and Delivery. Bars overlap in time and move to the right going down the list. A vertical magenta line marks "Today" around September. A legend shows a dark bar for complete tasks and a lighter bar for incomplete tasks. Construction and Testing is part dark and part light, and Implementation and Delivery is light.

---

## 5. Project Baseline

Once all projected **tasks, start dates, finish dates, resources, and costs** have been entered, take a snapshot of the plan for future comparison. This snapshot is the **baseline**. Its purpose is to let you see **how far off track the project has wandered** from the original plan.

The baseline saves these fields:

- Task
- Resource
- Assignment
- Time fields

> [!tip] Link to the Schedule Baseline in Lecture 6
> In the Lecture 6 time management process, the schedule baseline is the approved timeline used to monitor progress, and Step 7 compares progress against it. The baseline here is that same idea, kept as a stored snapshot to compare against.

> [!note] What the Slide Does Not Explain
> Costs are among the data entered, but the list of saved fields does not mention cost. The slide also does not say what "Assignment" and "Time fields" contain.

---

## 6. Quick Reference and Pitfalls

### 6.1 CPM Formulas

| Quantity | Rule |
| :--- | :--- |
| Start | $ES = EF = S$ at Start |
| Earliest Start | $ES = \max\{EF \text{ of immediate predecessors}\}$ |
| Earliest Finish | $EF = ES + t$ |
| Project finish | $F$ = value reached at Finish in the forward pass |
| Target | $T \ge F$ |
| Late Finish | $LF = \min\{LS \text{ of immediate successors}\}$, with $LF = T$ at Finish |
| Late Start | $LS = LF - t$ |
| Total slack | $TS = LS - ES$ |
| Critical tasks | $TS = 0$ if $T = F$; $TS = T - F$ if $T > F$ |

### 6.2 Scheduling Tools at a Glance

| Tool | Used for | Notable point from the slides |
| :--- | :--- | :--- |
| **Network diagram** | Visualizing work flow, dependencies, and bottlenecks; calculating slack; finding the critical path | Dependencies are explicit |
| **CPM** | Finding the longest dependent path and the ES, EF, LS, LF, and slack of each task | Critical tasks have zero slack when $T = F$ |
| **Gantt chart** | Assigning dates, monitoring progress, milestones, deadlines | Shows overlap well; dependencies are less explicit; bars can show percent complete |
| **Project baseline** | A snapshot of the plan for later comparison | Shows how far the project has drifted |

### 6.3 Key Pitfalls

> [!warning] Watch Out For
> - **Forward uses max, backward uses min.** $ES$ takes the largest predecessor $EF$. $LF$ takes the smallest successor $LS$.
> - **Add forward, subtract backward.** $EF = ES + t$ but $LS = LF - t$.
> - **Critical means longest, and zero slack when $T = F$.** If $T > F$, critical tasks have slack $T - F$ instead of zero.
> - **Symbol clashes.** $F$ is both the project finish time and the name of a task in the CPM example. T1 to T12 are task names, while $T$ is the target.
> - **Units differ between examples.** The network diagram example uses days and the CPM example uses minutes.
> - **Duration is not the same as start-to-end dates.** The Gantt example shows 7-day Design spanning 9 dates.
> - **Milestones and Start or Finish have duration zero.** They still matter as structure: milestones tie dependencies together, and Start and Finish anchor the passes.
> - **Pass rules assume finish-to-start links.** The slides do not show SS, FF, or SF in the calculations.

### 6.4 Items Flagged in These Slides

| Item | Where |
| :--- | :--- |
| Design UI duration shown as 16 in one drawing and 15 in others | [[#2.2 Two Formats AOA and AON\|2.2]] |
| AON node-template image is illegible | [[#2.2 Two Formats AOA and AON\|2.2]] |
| Meaning of "(M1)" and similar tags is not explained, so it is read from the diagram | [[#2.4 Example Network Diagram\|2.4]] |
| Network diagram lines have no arrowheads | [[#2.4 Example Network Diagram\|2.4]] |
| Forward pass shown only with finish-to-start logic | [[#3.3 Forward Pass\|3.3]] |
| Annotated CPM figure has jumbled number order | [[#3.4 Backward Pass\|3.4]] |
| Working calendar behind the Gantt dates is not stated; chart image is cropped | [[#4.2 Example from a Task Table\|4.2]] |
| Baseline fields: cost not listed; "Assignment" and "Time fields" not explained | [[#5. Project Baseline\|5]] |