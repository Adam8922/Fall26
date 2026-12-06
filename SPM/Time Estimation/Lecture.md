---
title: Project Estimation and Scheduling (Software Project Management, Lecture 6)
aliases:
  - Project Estimation and Scheduling
  - Software Project Management Lecture 6
  - Putnam Software Equation and PERT
  - Time Estimation and Scheduling
tags:
  - software-project-management
  - project-planning
  - project-estimation
  - project-scheduling
  - time-estimation
  - putnam-equation
  - pert
  - gantt-chart
---

# Project Estimation and Scheduling

## Contents

- [[#1. Project Planning and Estimation Overview|1. Project Planning and Estimation Overview]]
- [[#2. Time Estimation and Scheduling|2. Time Estimation and Scheduling]]
- [[#3. The Software Equation by Putnam and Myers|3. The Software Equation by Putnam and Myers]]
- [[#4. PERT Three-Point Estimation|4. PERT Three-Point Estimation]]
- [[#5. Project Scheduling Steps|5. Project Scheduling Steps]]
- [[#6. Scheduling Challenges and Tools|6. Scheduling Challenges and Tools]]
- [[#7. Quick Reference and Pitfalls|7. Quick Reference and Pitfalls]]

> [!warning] Notation Clash
> The same letters mean different things in different parts of this lecture.
> - In the **software equation**, $E$ is **effort** and $P$ is the **productivity factor**.
> - On the **PERT** slide, the formula is written with $E$ for the **expected duration** and $P$ for the **pessimistic time**.
>
> This note writes the PERT result as $t_e$ and the three estimates as $a$, $m$, $b$ so the symbols never collide.

---

## 1. Project Planning and Estimation Overview

This lecture places **estimation** and **scheduling** inside the wider set of planning activities, then concentrates on time: how to predict how long work will take, and how to turn those predictions into a timetable.

### 1.1 The Five Planning Activities

Software project planning has five major activities.

| Planning activity | Coverage in this lecture |
| :--- | :--- |
| **Estimation** (of cost, time, and so on) | Developed, mainly **time** estimation |
| **Scheduling** | Developed |
| **Risk analysis** | Named only |
| **Quality management** | Named only |
| **Change management** | Named only |

> [!note] Scope
> The slides give risk analysis, quality management, and change management only as items in the list. They are not explained here, so this note does not explain them either.

### 1.2 What Project Estimation Is

**Project estimation** means predicting the **time, cost, and resources** needed to complete a project successfully. Accurate estimates let a manager make realistic plans, negotiate deadlines, and allocate budgets effectively.

| Kind of estimate | Question it answers |
| :--- | :--- |
| **Time estimation** | How long will the tasks take? |
| **Cost estimation** | What will the total project expenses be? |
| **Resource estimation** | What human, equipment, and material needs does the project have? |

The rest of the lecture focuses on time estimation.

### 1.3 Benefits of Accurate Estimation

| Benefit | Why it follows from good estimates |
| :--- | :--- |
| Reduces the risk of project overruns | The plan rests on realistic numbers, so it is less likely to be exceeded. |
| Sets achievable deadlines | Deadlines are derived from estimated durations rather than from hopes. |
| Improves client satisfaction | Commitments made to the client are ones the team can actually keep. |
| Enhances team productivity | The team works against realistic targets. |
| Provides a basis for performance evaluation | Actual progress can be compared with what was estimated. |

---

## 2. Time Estimation and Scheduling

Effective time estimation and scheduling help managers deliver on time and use resources well. The two are closely related but answer different questions, so keep them separate.

### 2.1 What Time Estimation Is

**Software development time estimation** forecasts how long it will take to **design, build, test, and deliver** a software product.

The slides name four things the estimate depends on:

| Factor | What the slides point to | Effect on the estimate |
| :--- | :--- | :--- |
| **Project complexity** | Architecture, integrations, security | A more complex system generally means more work to deliver. |
| **Requirements clarity** | Vague or changing requirements | They cause major delays. |
| **Team experience and size** | Senior engineers | They reduce risk and rework. |
| **Technical unknowns** | Unfamiliar technology | They require training, which takes time. |

Techniques mentioned for time estimation:

| Technique | Type | Where it is covered |
| :--- | :--- | :--- |
| **Software equation** (Putnam and Myers) | Parametric | [[#3. The Software Equation by Putnam and Myers\|Section 3]] |
| **PERT** | Three-point | [[#4. PERT Three-Point Estimation\|Section 4]] |
| Expert judgment | Named only | Not developed in the slides |
| Analogy | Named only | Not developed in the slides |

### 2.2 What Project Scheduling Is

**Project scheduling** is planning, organizing, and sequencing project tasks so that the project finishes on time. It produces a roadmap that says:

- **what** must be done,
- **when** it should be done,
- **who** is responsible.

Scheduling is a core management function because it:

- ensures projects finish on time,
- helps prioritize critical tasks,
- improves resource allocation and workload balancing,
- makes potential bottlenecks visible.

Without proper scheduling, projects are exposed to delays, cost overruns, and missed objectives.

### 2.3 Time Estimation versus Scheduling

| Aspect | Time Estimation | Scheduling |
| :--- | :--- | :--- |
| **Main question** | How long will it take? | When will it be done? |
| **Focus** | Duration and effort | Timeline and dependencies |
| **Input** | Task complexity, resources, historical data | Estimated durations and dependencies |
| **Techniques** | Expert judgment, PERT, analogy | Gantt charts, CPM, PERT networks |
| **Output** | Estimated effort and duration | Project timetable |
| **Example** | Coding requires 10 working days | Coding starts November 1 and finishes November 14 |

> [!important] How the Two Connect
> Estimation comes first and **feeds** scheduling: the scheduling input is the estimated durations (plus dependencies). Estimation gives a length of time; scheduling places that length on a calendar.

> [!note] Reading the Example
> The coding example shows 10 **working days** on the estimation side and a **calendar span** from November 1 to November 14 on the scheduling side. The two are different kinds of numbers. The slide does not say which days are treated as non-working.

### 2.4 Worked Example: Time Estimation

| Activity | Estimated duration |
| :--- | :---: |
| Requirements Analysis | 5 days |
| System Design | 4 days |
| Coding | 10 days |
| Testing | 5 days |
| Deployment | 2 days |
| **Total** | **26 working days** |

Check: $5 + 4 + 10 + 5 + 2 = 26$.

The total is a plain sum, which is appropriate when the activities run one after another. The Gantt chart in the next example is drawn that way.

### 2.5 Worked Example: Project Scheduling

The same five activities are placed on a weekly timeline (W1 to W6) as a **Gantt chart**.

![[Assets/Figures/gantt-time-estimation.svg]]

Approximate reading of the chart (positions are estimated by eye, not given as numbers on the slide):

| Activity | Duration from 2.4 | Approximate position on the chart |
| :--- | :---: | :--- |
| Requirements | 5 days | W1 |
| Design | 4 days | W2 |
| Coding | 10 days | Late W2 to late W4 |
| Testing | 5 days | Late W4 into W5 |
| Deployment | 2 days | End of W5, just into W6 |

Bar lengths are proportional to the durations: Coding is about twice as long as Requirements, and Deployment is the shortest. The estimate of 26 working days is a little over five weeks if a week has five working days, which matches the chart ending just after the start of W6. The five-day week is this note's assumption; the slide only labels weeks.

> [!tip] Estimation Output Becomes Scheduling Input
> The duration column in 2.4 is what the Gantt chart draws. Changing an estimated duration changes the length of a bar and shifts everything after it.

### 2.6 Project Time Management Processes

Time management runs as a short pipeline, where each stage uses the output of the one before it.

```mermaid
flowchart LR
    W["Work Breakdown Structure<br/>Identify project activities"] --> T["Time Estimation<br/>Estimate effort and duration"]
    T --> S["Project Scheduling<br/>Define sequence, dependencies, and dates"]
    S --> B(["Schedule Baseline<br/>Approved timeline used to monitor progress"])

    style W fill:transparent,stroke:#3498db,stroke-width:2px
    style T fill:transparent,stroke:#f39c12,stroke-width:2px
    style S fill:transparent,stroke:#2ecc71,stroke-width:2px
    style B fill:transparent,stroke:#9b59b6,stroke-width:2px
```

- The **Work Breakdown Structure (WBS)** lists the activities, so there is something to estimate.
- **Time estimation** gives each activity an effort and duration.
- **Scheduling** orders the activities, applies dependencies, and assigns dates.
- The **schedule baseline** is the approved timeline. Progress is later tracked against it (see Step 7 in [[#5. Project Scheduling Steps|Section 5]]).

---

## 3. The Software Equation by Putnam and Myers

### 3.1 The Equation

The **software equation**, suggested by **Putnam and Myers**, is a **parametric** estimation technique: it uses a formula with parameters instead of expert opinion. It **assumes a specific distribution of effort over the life of the software project**. The slides do not say which distribution.

> [!important] Software Equation
> $$E = \left[\frac{LOC \times B^{0.333}}{P}\right]^3 \times \frac{1}{t^4}$$

^putnam-equation

| Symbol | Meaning | Note |
| :---: | :--- | :--- |
| $E$ | Effort | In person-months or person-years |
| $LOC$ | Software size in lines of code | Not in the slide's symbol list, but the example slide labels it "Software size (LOC)" |
| $B$ | Special skills factor | Read from the table in 3.2 |
| $P$ | Productivity factor | The example uses $10{,}000$; units are not stated |
| $t$ | Project duration | Unit not stated; in the example it comes out in years |

How to read it: the bracket scales the software size by the skills factor and divides by productivity. That whole quantity is cubed, and the result is divided by $t^4$.

### 3.2 Values of B

$B$ depends on the size of the software, measured here in **KLOC** (thousands of lines of code).

| Software size (KLOC) | $B$ |
| :---: | :---: |
| 5 to 15 | $0.16$ |
| 20 | $0.18$ |
| 30 | $0.28$ |
| 40 | $0.34$ |
| 50 | $0.37$ |
| More than 70 | $0.39$ |

> [!warning] Gaps in the Table
> The table has **no row** for sizes such as 16 to 19, 21 to 29, 31 to 39, 41 to 49, or 51 to 70 KLOC (60 KLOC, for example). The slides do not say how to pick $B$ there, so this note does not guess. Check with the course which value to use in those cases.

> [!warning] KLOC versus LOC
> The $B$ table uses **KLOC**, while the formula uses **LOC**. Convert before substituting: $50 \text{ KLOC} = 50{,}000 \text{ LOC}$.

### 3.3 Solving for the Duration

The slides rearrange the equation to find $t$. The key step is that cubing $B^{0.333}$ gives back $B$, since $0.333$ is an approximation of $\tfrac{1}{3}$ and $(B^{1/3})^3 = B$.

$$
\begin{aligned}
E &= \left[\frac{LOC \times B^{0.333}}{P}\right]^3 \times \frac{1}{t^4} \\
  &= \frac{LOC^3 \times (B^{0.333})^3}{P^3} \times \frac{1}{t^4} \\
  &\approx \frac{LOC^3 \times B}{P^3 \times t^4}
\end{aligned}
$$

Multiply both sides by $t^4$, divide both sides by $E$, then take the fourth root:

$$t^4 = \frac{LOC^3 \times B}{P^3 \times E} \quad\Longrightarrow\quad t = \sqrt[4]{\frac{LOC^3 \times B}{P^3 \times E}}$$

> [!important] Duration Formula
> $$t = \sqrt[4]{\frac{LOC^3 \times B}{P^3 \times E}}$$

### 3.4 Worked Example

**Problem.** Estimate the project duration in months.

| Parameter | Value |
| :--- | :---: |
| Software size ($LOC$) | $50{,}000$ |
| Special skills factor ($B$) | $0.37$ |
| Productivity parameter ($P$) | $10{,}000$ |
| Effort ($E$) | $8$ person-years |
| Duration ($t$) | Unknown |

**Step 1: Check the inputs.** $50{,}000 \text{ LOC} = 50 \text{ KLOC}$, and the table in 3.2 gives $B = 0.37$ for 50 KLOC. The given $B$ is consistent.

**Step 2: Substitute.**

$$t = \sqrt[4]{\frac{50{,}000^3 \times 0.37}{10{,}000^3 \times 8}}$$

**Step 3: Simplify the size-to-productivity ratio.**

$$\frac{50{,}000^3}{10{,}000^3} = \left(\frac{50{,}000}{10{,}000}\right)^3 = 5^3 = 125$$

**Step 4: Finish the fraction under the root.**

$$\frac{125 \times 0.37}{8} = \frac{46.25}{8} = 5.78125$$

**Step 5: Take the fourth root** (the square root, twice).

$$t = \sqrt[4]{5.78125}, \qquad \sqrt{5.78125} \approx 2.4044, \qquad \sqrt{2.4044} \approx 1.5506$$

So $t \approx 1.55$ years. Since $E$ was given in person-years, $t$ is read in years.

**Step 6: Convert to months.**

$$t = 1.55 \times 12 = 18.6 \text{ months}$$

**Check.** Put $t = 1.55$ back into the original equation: $t^4 \approx 5.772$, so $E \approx \dfrac{46.25}{5.772} \approx 8.01$, which matches the given $8$ person-years.

> [!important] Answer
> The estimated duration is about **1.55 years, or 18.6 months**.

```dataviewjs
const p = "Assets/Simulators/software-equation-calculator.html";
let html = await app.vault.adapter.read(p);
const simCss = await app.vault.adapter.read("Assets/Simulators/simulators.css");
html = html.replace("<link rel=\"stylesheet\" href=\"simulators.css\">", `<style>${simCss}</style>`);
const adapter = app.vault.adapter;
const katexJs = await adapter.read("Assets/katex/katex.min.js");
let katexCss = await adapter.read("Assets/katex/katex.min.css");

const fonts = [...new Set([...katexCss.matchAll(/url\((fonts\/[^)]+\.woff2)\)/g)].map(([, path]) => path))];
for (const path of fonts) {
  const bytes = new Uint8Array(await adapter.readBinary(`Assets/katex/${path}`));
  let binary = "";
  for (let i = 0; i < bytes.length; i += 0x8000) {
    binary += String.fromCharCode(...bytes.subarray(i, i + 0x8000));
  }
  const dataUrl = `data:font/woff2;base64,${btoa(binary)}`;
  katexCss = katexCss.replaceAll(`url(${path})`, `url("${dataUrl}")`);
}

const safeKatexJs = katexJs.replace(/<\/script/gi, "<\\/script");
html = html.replace("<head>", `<head><style>${katexCss}</style><script>${safeKatexJs}\n</script>`);

const f = dv.container.createEl("iframe");
f.scrolling = "no";
f.setAttribute("allowtransparency", "true");
f.style.cssText = "width:100%;border:none;background-color:transparent!important;overflow:hidden;box-sizing:border-box";

const resize = () => {
  const doc = f.contentDocument;
  if (doc?.body) {
    f.style.height = (Math.ceil(doc.body.getBoundingClientRect().height) + 2) + "px";
  }
};

f.addEventListener("load", () => {
  resize();
  const doc = f.contentDocument;
  if (doc?.body) {
    new ResizeObserver(resize).observe(doc.body);
  }
});

f.srcdoc = html;
```

### 3.5 What the Equation Implies

> [!tip] Consequences of the Algebra
> The following points come directly from the formula. The slides do not state them.
> - Duration enters as $t^{-4}$. Shortening the schedule raises the required effort sharply: **cutting $t$ by 10% multiplies $E$ by about $1/0.9^4 \approx 1.52$**, and **halving $t$ multiplies $E$ by $2^4 = 16$**.
> - Size enters as $LOC^3$. Holding $B$, $P$, and $t$ fixed, **doubling the size multiplies the effort by $2^3 = 8$**. In practice $B$ also changes with size (see 3.2).

---

## 4. PERT Three-Point Estimation

**PERT** (Program Evaluation and Review Technique) is a **three-point** estimation technique. Instead of committing to one number per task, it considers three scenarios.

| Symbol | Name | Meaning |
| :---: | :--- | :--- |
| $a$ | Optimistic time | Best-case duration |
| $m$ | Most likely time | Normal expected duration |
| $b$ | Pessimistic time | Worst-case duration |

### 4.1 The Expected Duration

> [!important] PERT Expected Time
> $$t_e = \frac{a + 4m + b}{6}$$
> The slide writes this as $E = (O + 4M + P)/6$, with $O = a$, $M = m$, and $P = b$. See the notation warning at the top of this note.

^pert-formula

It is a **weighted average**: the most likely value counts four times, and each extreme counts once. The denominator $6$ is the sum of the weights, $1 + 4 + 1$.

### 4.2 Worked Example

Input estimates for four activities:

| Activity | Optimistic ($a$) | Most likely ($m$) | Pessimistic ($b$) |
| :---: | :---: | :---: | :---: |
| A | 2 | 4 | 6 |
| B | 3 | 5 | 7 |
| C | 2 | 3 | 4 |
| D | 4 | 6 | 8 |

Expected times:

| Activity | Calculation | $t_e$ |
| :---: | :--- | :---: |
| A | $(2 + 4 \times 4 + 6)/6 = 24/6$ | $4.00$ |
| B | $(3 + 4 \times 5 + 7)/6 = 30/6$ | $5.00$ |
| C | $(2 + 4 \times 3 + 4)/6 = 18/6$ | $3.00$ |
| D | $(4 + 4 \times 6 + 8)/6 = 36/6$ | $6.00$ |

> [!tip] Why Every Result Equals $m$
> In all four rows, $m$ is exactly halfway between $a$ and $b$ (for example, $4$ is the midpoint of $2$ and $6$). When the estimates are symmetric like this, the weighted average lands on $m$. More generally, the formula can be written as
> $$t_e = m + \frac{(b - m) - (m - a)}{6}$$
> so if the pessimistic case is **farther** from $m$ than the optimistic case, $t_e$ is pulled **above** $m$, and the reverse if the optimistic case is farther. This rewriting follows from the formula and is not on the slides.

> [!note] What the Slides Leave Out
> The slides do not give the unit of $a$, $m$, and $b$, and do not give dependencies between activities A to D. Because of that, no total project duration is derived from them.

```dataviewjs
const p = "Assets/Simulators/pert-calculator.html";
let html = await app.vault.adapter.read(p);
const simCss = await app.vault.adapter.read("Assets/Simulators/simulators.css");
html = html.replace("<link rel=\"stylesheet\" href=\"simulators.css\">", `<style>${simCss}</style>`);
const adapter = app.vault.adapter;
const katexJs = await adapter.read("Assets/katex/katex.min.js");
let katexCss = await adapter.read("Assets/katex/katex.min.css");

const fonts = [...new Set([...katexCss.matchAll(/url\((fonts\/[^)]+\.woff2)\)/g)].map(([, path]) => path))];
for (const path of fonts) {
  const bytes = new Uint8Array(await adapter.readBinary(`Assets/katex/${path}`));
  let binary = "";
  for (let i = 0; i < bytes.length; i += 0x8000) {
    binary += String.fromCharCode(...bytes.subarray(i, i + 0x8000));
  }
  const dataUrl = `data:font/woff2;base64,${btoa(binary)}`;
  katexCss = katexCss.replaceAll(`url(${path})`, `url("${dataUrl}")`);
}

const safeKatexJs = katexJs.replace(/<\/script/gi, "<\\/script");
html = html.replace("<head>", `<head><style>${katexCss}</style><script>${safeKatexJs}\n</script>`);

const f = dv.container.createEl("iframe");
f.scrolling = "no";
f.setAttribute("allowtransparency", "true");
f.style.cssText = "width:100%;border:none;background-color:transparent!important;overflow:hidden;box-sizing:border-box";

const resize = () => {
  const doc = f.contentDocument;
  if (doc?.body) {
    f.style.height = (Math.ceil(doc.body.getBoundingClientRect().height) + 2) + "px";
  }
};

f.addEventListener("load", () => {
  resize();
  const doc = f.contentDocument;
  if (doc?.body) {
    new ResizeObserver(resize).observe(doc.body);
  }
});

f.srcdoc = html;
```

---

## 5. Project Scheduling Steps

Scheduling follows seven steps.

```mermaid
flowchart TD
    S1["1. Define project scope"] --> S2["2. Identify tasks"]
    S2 --> S3["3. Determine task dependencies"]
    S3 --> S4["4. Estimate task durations"]
    S4 --> S5["5. Allocate resources"]
    S5 --> S6["6. Develop the schedule"]
    S6 --> S7["7. Monitor and control"]
    S7 -. "adjust for delays, shortages, scope changes" .-> S6

    style S1 fill:transparent,stroke:#3498db,stroke-width:2px
    style S2 fill:transparent,stroke:#3498db,stroke-width:2px
    style S3 fill:transparent,stroke:#f39c12,stroke-width:2px
    style S4 fill:transparent,stroke:#f39c12,stroke-width:2px
    style S5 fill:transparent,stroke:#f39c12,stroke-width:2px
    style S6 fill:transparent,stroke:#2ecc71,stroke-width:2px
    style S7 fill:transparent,stroke:#9b59b6,stroke-width:2px
```

^scheduling-steps

The dashed arrow is this note's reading of Step 7: tracking against the baseline leads to adjusting the schedule when something slips.

### 5.1 Steps 1 and 2: Scope and Tasks

1. **Define project scope.** State the objectives, deliverables, and constraints clearly. A well-defined scope helps prevent **scope creep**, which can damage the schedule.
2. **Identify tasks.** Break the project into smaller, manageable tasks. Each task should be **specific, measurable, and achievable**.

### 5.2 Step 3: Task Dependencies

Identify which tasks must be completed before others can start. The slides list four dependency types by name:

| Type | Abbreviation | Meaning (standard usage) |
| :--- | :---: | :--- |
| Finish-to-Start | FS | The successor task cannot **start** until the predecessor **finishes**. |
| Start-to-Start | SS | The successor task cannot **start** until the predecessor **starts**. |
| Finish-to-Finish | FF | The successor task cannot **finish** until the predecessor **finishes**. |
| Start-to-Finish | SF | The successor task cannot **finish** until the predecessor **starts**. |

> [!note]
> The slides give only the four names. The meanings in the table are the standard project-management definitions, added here for clarity. The Gantt chart in 2.5 looks like the finish-to-start pattern, with each activity beginning as the previous one ends, but the slides do not label it.

### 5.3 Steps 4 and 5: Durations and Resources

4. **Estimate task durations.** Apply an appropriate estimation technique, such as the methods in [[#3. The Software Equation by Putnam and Myers|Section 3]] and [[#4. PERT Three-Point Estimation|Section 4]].
5. **Allocate resources.** Assign team members, equipment, and software materials to tasks. Consider **availability and skill levels** to avoid resource conflicts.

### 5.4 Steps 6 and 7: Schedule and Control

6. **Develop the schedule.** Build a timeline with a Gantt chart or project management software. Include **milestones** to track key achievements.
7. **Monitor and control.** Regularly compare progress with the **baseline schedule** and adjust for delays, resource shortages, or changes in project scope.

---

## 6. Scheduling Challenges and Tools

### 6.1 Challenges

| Challenge | Related earlier point |
| :--- | :--- |
| Inaccurate data | Estimates depend on inputs such as task complexity, resources, and historical data (2.3). |
| Changing project requirements | Vague or changing requirements cause major delays (2.1); scope is fixed in Step 1. |
| Resource availability issues | Resources are assigned in Step 5. |
| Dependencies and delays | Dependencies are set in Step 3; delays are caught in Step 7. |

The related-point column is this note's cross-reference. The slides' own recommendation is that managers address these challenges **proactively** through **regular reviews and risk assessments**.

### 6.2 Scheduling Tools

The slides list these as references, with no comparison of features:

- Microsoft Project
- Primavera
- Asana
- Trello
- Jira
- Smartsheet

---

## 7. Quick Reference and Pitfalls

### 7.1 Techniques at a Glance

| Item | Category | Inputs | Result | Formula |
| :--- | :--- | :--- | :--- | :--- |
| Software equation | Parametric time estimation | $LOC$, $B$, $P$, $E$ | Duration $t$ | $t = \sqrt[4]{\dfrac{LOC^3 \times B}{P^3 \times E}}$ |
| PERT | Three-point time estimation | $a$, $m$, $b$ | Expected time $t_e$ | $t_e = \dfrac{a + 4m + b}{6}$ |
| Gantt chart | Scheduling visual | Durations and order of activities | Timeline of bars | Not applicable |

### 7.2 Key Pitfalls

> [!warning] Watch Out For
> - **Estimation is not scheduling.** Estimation gives a duration (10 working days); scheduling gives dates (start and finish on the calendar).
> - **Fourth root, not square root.** The duration formula has $t^4$, so $t$ needs a fourth root.
> - **Cube before dividing.** Compute $(LOC/P)^3$, which is $5^3 = 125$ in the example, not $5$.
> - **$B$ appears once in the rearranged formula.** The original has $B^{0.333}$ inside a cube; the rearranged version uses $B$.
> - **Units.** The $B$ table is in KLOC but the formula needs LOC. Keep $E$ and $t$ in the same time unit (years in the example) and convert to months at the end.
> - **Notation.** $E$ and $P$ mean different things in the software equation and on the PERT slide.
> - **Missing $B$ values.** Sizes not listed in the $B$ table have no value on the slides.

### 7.3 Topics Named but Not Developed

| Topic | Where it appears in the slides |
| :--- | :--- |
| Cost estimation and resource estimation | Listed as kinds of estimation |
| Risk analysis, quality management, change management | Listed as planning activities |
| Expert judgment and analogy | Listed as estimation techniques |
| CPM and PERT networks | Listed as scheduling techniques |
| Dependency types (FS, SS, FF, SF) | Names only |
| Milestones | Mentioned in Step 6 only |