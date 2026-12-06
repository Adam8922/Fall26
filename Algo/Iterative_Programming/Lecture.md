---
title: Iterative Improvement (LP, Maximum Flow, Simplex Method)
aliases:
  - Iterative Improvement
  - Linear Programming and Max Flow
  - Simplex Method
tags:
  - algorithms
  - optimization
  - iterative-improvement
  - linear-programming
  - maximum-flow
  - simplex-method
---

# Iterative Improvement

## Contents

- [[#1. Iterative Improvement Overview|1. Iterative Improvement Overview]]
- [[#2. Linear Programming (LP)|2. Linear Programming (LP)]]
- [[#3. Maximum Flow Problem|3. Maximum Flow Problem]]
- [[#4. Augmenting Path Method (Ford-Fulkerson)|4. Augmenting Path Method (Ford-Fulkerson)]]
- [[#5. The Simplex Method|5. The Simplex Method]]
- [[#6. Quick Reference and Pitfalls|6. Quick Reference and Pitfalls]]

> [!warning] Notation Clash
> In Maximum Flow, $u_{ij}$ denotes **edge capacity**. In the Simplex Method, $u$ and $v$ denote **slack variables**.

---

## 1. Iterative Improvement Overview

**Iterative improvement** is an algorithm design technique for solving optimization problems by refining a valid solution step by step.

> [!abstract] Core Mechanism
> 1. Start with a **feasible solution** (satisfies all constraints).
> 2. Repeat until no improvement can be found: move from the current feasible solution to another feasible solution with a **better objective function value**.
> 3. Return the last feasible solution as optimal.

```mermaid
flowchart LR
    A(["Start: any feasible solution x"]) --> B{"Nearby feasible x' with<br/>BETTER objective?"}
    B -- "Yes (local search)" --> C["x <- x'"]
    C --> B
    B -- "No" --> D(["Return x as optimal"])

    style A fill:transparent,stroke:#3498db,stroke-width:2px
    style B fill:transparent,stroke:#f39c12,stroke-width:2px
    style C fill:transparent,stroke:#2ecc71,stroke-width:2px
    style D fill:transparent,stroke:#9b59b6,stroke-width:2px
```

- **Local Search**: Typically, each transition makes a "small" change to the current solution.
- **Major Difficulty**: **Local optimum vs. global optimum**. In general, having no better neighbor does not guarantee a global optimum—though for both LP (Simplex) and Maximum Flow (Ford-Fulkerson), the stopping condition *does* guarantee global optimality.

For each of the two main examples:

- **Linear programming:** move to an adjacent extreme point with a better objective value.
- **Maximum flow:** augment the flow along a source-to-sink residual path.

In both cases, the stopping condition has been designed so that no improving move means that the current solution is globally optimal.

```dataviewjs
const p = "Assets/Simulators/SIM-01_local-vs-global.html";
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
f.style.cssText = "width:100%;background-color:transparent!important;overflow:hidden;box-sizing:border-box";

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

## 2. Linear Programming (LP)

A **Linear Programming (LP)** problem optimizes a linear function of several variables subject to linear constraints.

### 2.1 General Formulation

$$\text{maximize (or minimize)} \quad z = c_1 x_1 + c_2 x_2 + \dots + c_n x_n$$

$$\text{subject to} \quad a_{i1} x_1 + a_{i2} x_2 + \dots + a_{in} x_n \;\le\; (\text{or } \ge \text{ or } =)\; b_i \quad \text{for } i = 1, \dots, m$$

$$x_1 \ge 0, \dots, x_n \ge 0$$

- **Objective function**: $z = c_1 x_1 + \dots + c_n x_n$.
- **Non-negativity constraints**: $x_1 \ge 0, \dots, x_n \ge 0$.
- **Feasible region**: The set of all points satisfying every constraint simultaneously.

### 2.2 Geometric Solution Example

$$\text{maximize} \quad z = 3x + 5y \quad \text{subject to} \quad \begin{cases} x + y \le 4 \\ x + 3y \le 6 \\ x \ge 0, \; y \ge 0 \end{cases}$$

The boundary lines $x + y = 4$, $x + 3y = 6$, $x = 0$, and $y = 0$ enclose a convex polygon with four **extreme points** (corners):

| Extreme point | Intersection | $z = 3x + 5y$ |
| :--- | :--- | :---: |
| $(0, 0)$ | $x = 0 \cap y = 0$ | $0$ |
| $(0, 2)$ | $x = 0 \cap x + 3y = 6$ | $10$ |
| $(4, 0)$ | $y = 0 \cap x + y = 4$ | $12$ |
| **$(3, 1)$** | $x + y = 4 \cap x + 3y = 6$ | **$14$ (optimal)** |

```mermaid
flowchart LR
    O["(0,0)<br/>z = 0"] --- P["(0,2)<br/>z = 10"]
    O --- Q["(4,0)<br/>z = 12"]
    P --- R["(3,1)<br/>z = 14 (Optimal)"]
    Q --- R

    style O fill:transparent,stroke:#7f8c8d,stroke-width:2px
    style P fill:transparent,stroke:#3498db,stroke-width:2px
    style Q fill:transparent,stroke:#3498db,stroke-width:2px
    style R fill:transparent,stroke:#2ecc71,stroke-width:3px
```

Sweeping parallel objective lines $3x + 5y = z$ outward (e.g., $z = 10$, $z = 14$, $z = 20$) shows the last point touched inside the feasible region is **$(3, 1)$** with **$z = 14$**.

> [!important] Extreme Point Theorem
> Any LP problem with a **nonempty bounded** feasible region has an optimal solution; moreover, an optimal solution can **always be found at an extreme point** of the feasible region.

```dataviewjs
const p = "Assets/Simulators/SIM-02_lp-geometry.html";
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
f.style.cssText = "width:100%;background-color:transparent!important;overflow:hidden;box-sizing:border-box";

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

### 2.3 Three Possible Outcomes of an LP Problem

```mermaid
flowchart TD
    A{"Does any point satisfy<br/>ALL constraints?"} -- "No" --> I["INFEASIBLE<br/>Contradictory constraints;<br/>no feasible region"]
    A -- "Yes" --> B{"Can z improve forever<br/>inside the region?"}
    B -- "Yes" --> U["UNBOUNDED<br/>z -> +inf (max) or -inf (min)"]
    B -- "No" --> F["FINITE OPTIMUM<br/>Exists, though it may<br/>not be unique"]

    style A fill:transparent,stroke:#f39c12,stroke-width:2px
    style B fill:transparent,stroke:#f39c12,stroke-width:2px
    style I fill:transparent,stroke:#e74c3c,stroke-width:2px
    style U fill:transparent,stroke:#e67e22,stroke-width:2px
    style F fill:transparent,stroke:#2ecc71,stroke-width:2px
```

- **Feasible region is a polygon or polyhedron:** If it is nonempty and bounded, a finite optimum exists. The optimum may be unique at one extreme point, or may occur at every point along an entire edge or face if an objective line coincides with a boundary segment.
- **Infeasible:** The constraints are contradictory, so no point satisfies all of them.
- **Unbounded:** The feasible region is unbounded in an objective-improving direction. For a maximization problem, $z$ can increase without limit; for a minimization problem, $z$ can decrease without limit.

```dataviewjs
const p = "Assets/Simulators/SIM-03_lp-outcomes.html";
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
f.style.cssText = "width:100%;background-color:transparent!important;overflow:hidden;box-sizing:border-box";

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

## 3. Maximum Flow Problem

The **Maximum Flow Problem** asks how to maximize the flow of material through a transportation, pipeline, or communication network.

### 3.1 Flow Network Representation

A **flow network** is a connected, weighted directed graph (digraph) with $n$ vertices numbered $1$ to $n$:

- **Source** (vertex $1$): Exactly one vertex with **no entering edges**.
- **Sink** (vertex $n$): Exactly one vertex with **no leaving edges**.
- **Edge capacity** ($u_{ij}$): Positive integer weight on each directed edge $(i, j)$, giving the upper bound on material that can be sent from $i$ to $j$.

![[Assets/Diagrams/Lecture-flow-network.excalidraw|800]]

### 3.2 Definition of a Flow and LP Formulation

> [!important] Definition of a Flow
> A **flow** assigns real numbers $x_{ij}$ to edges $(i, j) \in E$ satisfying:
> 1. **Flow-conservation requirements**: For every intermediate vertex $i = 2, 3, \dots, n - 1$, total inflow equals total outflow:
>    $$\sum_{j: (j, i) \in E} x_{ji} = \sum_{j: (i, j) \in E} x_{ij}$$
> 2. **Capacity constraints**: For every edge $(i, j) \in E$:
>    $$0 \le x_{ij} \le u_{ij}$$

^flow-def

Because no material is lost or added at intermediate vertices, total outflow from the source equals total inflow into the sink. This common total is the **value of the flow** $v$:

$$v = \sum_{j: (1, j) \in E} x_{1j} = \sum_{j: (j, n) \in E} x_{jn}$$

> [!important] Maximum-Flow Problem as an LP
> $$\text{Maximize} \quad v = \sum_{j: (1, j) \in E} x_{1j}$$
> $$\text{subject to} \quad \sum_{j: (j, i) \in E} x_{ji} - \sum_{j: (i, j) \in E} x_{ij} = 0 \quad \text{for } i = 2, 3, \dots, n - 1$$
> $$0 \le x_{ij} \le u_{ij} \quad \text{for every edge } (i, j) \in E$$

^maxflow-lp

```dataviewjs
const p = "Assets/Simulators/SIM-04_flow-validator.html";
let html = await app.vault.adapter.read(p);
const simCss = await app.vault.adapter.read("Assets/Simulators/simulators.css");
html = html.replace("<link rel=\"stylesheet\" href=\"simulators.css\">", `<style>${simCss}</style>`);
const f = dv.container.createEl("iframe");
f.scrolling = "no";
f.setAttribute("allowtransparency", "true");
f.style.cssText = "width:100%;background-color:transparent!important;overflow:hidden;box-sizing:border-box";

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

## 4. Augmenting Path Method (Ford-Fulkerson)

### 4.1 Algorithm Overview

```mermaid
flowchart LR
    S(["Start: zero flow<br/>x_ij = 0 on all edges"]) --> F{"Find flow-augmenting<br/>path from 1 to n?"}
    F -- "Yes" --> U["Compute bottleneck r and<br/>adjust flow along path"]
    U --> F
    F -- "No" --> D(["Stop: current flow<br/>is MAXIMUM"])

    style S fill:transparent,stroke:#3498db,stroke-width:2px
    style F fill:transparent,stroke:#f39c12,stroke-width:2px
    style U fill:transparent,stroke:#2ecc71,stroke-width:2px
    style D fill:transparent,stroke:#9b59b6,stroke-width:2px
```

### 4.2 Finding and Augmenting Along a Path

To find a **flow-augmenting path** for a flow $x$, consider paths from source to sink in the underlying **undirected** graph where any two consecutive vertices $i, j$ are connected by either:

> [!important] Augmenting-Path Rule
> | Hop Type | Condition | Flow Update |
> | :--- | :--- | :--- |
> | **Forward edge ($\rightarrow$)** | Directed edge $(i \to j)$ with positive unused capacity $r_{ij} = u_{ij} - x_{ij} > 0$ | Increase $x_{ij}$ by $r$ |
> | **Backward edge ($\leftarrow$)** | Directed edge $(j \to i)$ with positive flow $x_{ji} > 0$ | Decrease $x_{ji}$ by $r$ |
>
> $$r = \min \{ r_{ij} \text{ on all forward edges}, \;\; x_{ji} \text{ on all backward edges} \}$$

^ff-rule

In residual terminology, each ordered pair $(i,j)$ has:

$$
r_{ij} =
\begin{cases}
u_{ij}-x_{ij}, & (i,j)\in E\\
x_{ji}, & (j,i)\in E
\end{cases}
$$

The residual value $r_{ij}$ is the amount by which the flow can be increased along $i\rightarrow j$. Searching from source to sink uses all positive residual values, regardless of whether the residual edge is forward or backward. The bottleneck is:

$$r=\min_{(i,j)\text{ on the chosen path}} r_{ij}$$

> [!tip] Why Backward Edges Exist
> Walking backward along $(j \to i)$ cancels $r$ units of previously sent flow on that edge, freeing capacity to reroute flow toward a better overall path.

### 4.3 Example 1 (Step by Step)

Edge labels show `flow / capacity` ($x_{ij} / u_{ij}$).

**Iteration 1**: Start with zero flow ($v = 0$). Augmenting path: **$1 \rightarrow 2 \rightarrow 3 \rightarrow 6$** (all forward).
$r = \min\{2 - 0,\; 5 - 0,\; 2 - 0\} = 2$. Flow value becomes **$2$**.

![[Assets/Diagrams/Lecture-ff-iteration-1.excalidraw|800]]
*Orange = chosen augmenting path ($r = 2$).*

**Iteration 2**: Current flow has $x_{12} = 2, x_{23} = 2, x_{36} = 2$. Augmenting path: **$1 \rightarrow 4 \rightarrow 3 \leftarrow 2 \rightarrow 5 \rightarrow 6$**.

| Hop | Type | Bottleneck Contribution |
| :--- | :--- | :--- |
| $1 \rightarrow 4$ | Forward | $r_{14} = 3 - 0 = 3$ |
| $4 \rightarrow 3$ | Forward | $r_{43} = 1 - 0 = 1$ |
| $3 \leftarrow 2$ | **Backward** (edge $2 \to 3$) | $x_{23} = 2$ |
| $2 \rightarrow 5$ | Forward | $r_{25} = 3 - 0 = 3$ |
| $5 \rightarrow 6$ | Forward | $r_{56} = 4 - 0 = 4$ |

$r = \min\{3, 1, 2, 3, 4\} = 1$. Forward edges gain $+1$; backward edge $(2 \to 3)$ drops by $-1$.

![[Assets/Diagrams/Lecture-ff-iteration-2.excalidraw|800]]
*Green = forward hops (+1); red dashed = backward hop (-1). Labels show flow before augmentation.*

**Final Maximum Flow ($v = 3$)**: No augmenting path from $1$ to $6$ remains.

![[Assets/Diagrams/Lecture-ff-final-flow.excalidraw|800]]
*Thick red = saturated edges ($x_{ij} = u_{ij}$).*

### 4.4 Correctness, Termination, and Performance Degeneration

- Assuming integer edge capacities, $r$ is a positive integer, so each iteration increases the flow value by **at least $1$**.
- The maximum flow value is bounded above by the sum of capacities of edges leaving the source, guaranteeing termination in a finite number of iterations.
- The final flow is always maximum, and **its value does not depend on the sequence of augmenting paths used**.

**Performance Degeneration (Example 2)**: Because the method does not prescribe *how* to pick augmenting paths, a bad sequence can severely impact efficiency. Consider a 4-vertex network where $U$ is a large positive integer and cross-edge $(2 \to 4)$ has capacity $1$:

![[Assets/Diagrams/Lecture-ff-performance-network.excalidraw|800]]

Alternating **$1 \rightarrow 2 \rightarrow 4 \rightarrow 3$** ($r = 1$, pushes $1$ along $(2,4)$) and **$1 \rightarrow 4 \leftarrow 2 \rightarrow 3$** ($r = 1$, cancels $(2,4)$) increases $v$ by only $1$ per iteration, requiring **$2U$ iterations** to reach the maximum flow of $2U$.

```mermaid
flowchart LR
    A["Odd Iteration<br/>1 -> 2 -> 4 -> 3<br/>Forward on (2,4), r = 1"] --> B["Even Iteration<br/>1 -> 4 <- 2 -> 3<br/>Backward on (2,4), r = 1"]
    B --> A

    style A fill:transparent,stroke:#27ae60,stroke-width:2px
    style B fill:transparent,stroke:#e74c3c,stroke-width:2px
```

```dataviewjs
const p = "Assets/Simulators/SIM-05_augmenting-path.html";
let html = await app.vault.adapter.read(p);
const simCss = await app.vault.adapter.read("Assets/Simulators/simulators.css");
html = html.replace("<link rel=\"stylesheet\" href=\"simulators.css\">", `<style>${simCss}</style>`);
const f = dv.container.createEl("iframe");
f.scrolling = "no";
f.setAttribute("allowtransparency", "true");
f.style.cssText = "width:100%;border:0;background-color:transparent!important;overflow:hidden;box-sizing:border-box";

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

## 5. The Simplex Method

The **Simplex Method** is the classic iterative improvement algorithm for solving LP problems. It generates a sequence of **adjacent extreme points** of the feasible region with improving objective values until no further improvement is possible.

### 5.1 Standard Form and Slack Variables

> [!important] Standard Form Requirements
> 1. Must be a **maximization** problem.
> 2. All constraints (except non-negativity) must be **linear equations** ($=$).
> 3. All variables must be **non-negative** ($\ge 0$).
>
> With $m$ constraints and $n$ unknowns ($n \ge m$):
> $$\text{maximize} \quad c_1 x_1 + \dots + c_n x_n \quad \text{subject to} \quad a_{i1} x_1 + \dots + a_{in} x_n = b_i \;\;(i=1..m), \;\; x_1, \dots, x_n \ge 0$$
> Every LP problem can be represented in standard form.

**Slack variables** ($u, v$) transform $\le$ inequalities into equalities and receive coefficient **$0$** in the objective function:

| Original LP | Standard Form |
| :--- | :--- |
| $\max \; 3x + 5y$ | $\max \; 3x + 5y + 0u + 0v$ |
| $x + y \le 4$ | $x + y + u = 4$ |
| $x + 3y \le 6$ | $x + 3y + v = 6$ |
| $x \ge 0, \; y \ge 0$ | $x \ge 0, \; y \ge 0, \; u \ge 0, \; v \ge 0$ |

At any point $(x,y)$:

- $u=4-x-y$ measures unused capacity of $x+y\le4$.
- $v=6-x-3y$ measures unused capacity of $x+3y\le6$.
- $u=0$ or $v=0$ means that the corresponding constraint is active (the point lies on its boundary).

Conversely, every feasible standard-form point $(x,y,u,v)$ corresponds to one feasible point $(x,y)$ in the original two-variable LP.

```dataviewjs
const p = "Assets/Simulators/SIM-06_standard-form-slack.html";
let html = await app.vault.adapter.read(p);
const simCss = await app.vault.adapter.read("Assets/Simulators/simulators.css");
html = html.replace("<link rel=\"stylesheet\" href=\"simulators.css\">", `<style>${simCss}</style>`);
const f = dv.container.createEl("iframe");
f.scrolling = "no";
f.setAttribute("allowtransparency", "true");
f.style.cssText = "width:100%;border:0;background-color:transparent!important;overflow:hidden;box-sizing:border-box";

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

### 5.2 Basic Feasible Solutions

For a system of $m$ linear equations in $n$ unknowns ($n \ge m$):
- **Basic solution**: Set $n - m$ variables to $0$ (**nonbasic variables**) and solve the resulting system for the remaining $m$ variables (**basic variables**).
- **Basic feasible solution (BFS)**: A basic solution where all basic variables are **non-negative**.
- **1-to-1 correspondence**: Every extreme point of the feasible region corresponds to a basic feasible solution.

In the example ($m = 2, n = 4$), setting $x = 0, y = 0$ yields the BFS $(0, 0, 4, 6)$, where $x, y$ are nonbasic and $u, v$ are basic.

The correspondence is geometric:

| Example BFS | Standard-form variables | Extreme point |
| :--- | :--- | :--- |
| $(0,0,4,6)$ | $x=y=0$; $u=v=4,6$ | $(0,0)$ |
| $(0,2,2,0)$ | $x=v=0$; $y=2,u=2$ | $(0,2)$ |
| $(3,1,0,0)$ | $u=v=0$; $x=3,y=1$ | $(3,1)$ |

Thus, a simplex pivot replaces one basic variable with one nonbasic variable and moves to an adjacent extreme point.

### 5.3 Outline of the Simplex Method

> [!important] Simplex Algorithm Steps
> - **Step 0 [Initialization]**: Present the LP in standard form and set up the initial **Simplex Tableau**.
> - **Step 1 [Optimality test]**: If all entries in the objective row are non-negative ($\ge 0$), **stop**: the tableau represents an optimal solution.
> - **Step 2 [Find entering variable]**: Select the **(most) negative** entry in the objective row. Mark its column to indicate the **entering variable** and **pivot column**.
> - **Step 3 [Find departing variable]**: For each **positive** entry in the pivot column, compute the **$\theta$-ratio** $= \frac{\text{rightmost column entry}}{\text{pivot column entry}}$. (If no positive entries exist in the pivot column, **stop: unbounded**.) Mark the row with the **smallest $\theta$-ratio** as the **pivot row** (**departing variable**).
> - **Step 4 [Form the next tableau]**: Divide all entries in the pivot row by the pivot element. Subtract from every other row (including the objective row) the new pivot row multiplied by that row's entry in the pivot column. Replace the pivot row's label with the entering variable's name and return to Step 1.

^simplex-steps

```mermaid
flowchart TD
    S0["Step 0: Standard form + initial tableau"] --> S1{"Step 1: All objective-row<br/>entries >= 0?"}
    S1 -- "Yes" --> OPT(["STOP: Optimal solution"])
    S1 -- "No" --> S2["Step 2: Most negative objective entry<br/>-> Entering variable (Pivot column)"]
    S2 --> S3{"Step 3: Any POSITIVE entry<br/>in pivot column?"}
    S3 -- "No" --> UNB(["STOP: Unbounded"])
    S3 -- "Yes" --> PR["Compute theta-ratios (RHS / pivot col)<br/>Smallest theta -> Departing variable (Pivot row)"]
    PR --> S4["Step 4: Divide pivot row by pivot element;<br/>eliminate pivot column in all other rows;<br/>relabel pivot row"]
    S4 --> S1

    style S0 fill:transparent,stroke:#3498db,stroke-width:2px
    style S1 fill:transparent,stroke:#f39c12,stroke-width:2px
    style S2 fill:transparent,stroke:#1abc9c,stroke-width:2px
    style S3 fill:transparent,stroke:#f39c12,stroke-width:2px
    style PR fill:transparent,stroke:#1abc9c,stroke-width:2px
    style S4 fill:transparent,stroke:#3498db,stroke-width:2px
    style OPT fill:transparent,stroke:#2ecc71,stroke-width:3px
    style UNB fill:transparent,stroke:#e74c3c,stroke-width:2px
```

### 5.4 Worked Simplex Example

Maximize $z = 3x + 5y + 0u + 0v$ subject to $x + y + u = 4$ and $x + 3y + v = 6$ ($x, y, u, v \ge 0$).

**Tableau 0 (Initial)**: BFS $(0, 0, 4, 6)$, $z = 0$. Most negative in objective row is $-5$ ($y$ enters). Smallest $\theta$-ratio is $2$ ($v$ departs). Pivot element $= 3$.

| Basic | $x$ | $y$ | $u$ | $v$ | RHS | $\theta$-ratio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| $u$ | $1$ | $1$ | $1$ | $0$ | $4$ | $4 / 1 = 4$ |
| **$v$** | $1$ | **$3$** | $0$ | $1$ | $6$ | $6 / 3 = 2$ (min) |
| **Obj** | $-3$ | **$-5$** | $0$ | $0$ | $0$ | |

**Tableau 1**: Divide row $v$ by $3$; subtract $1 \times (\text{new } y)$ from row $u$ and $(-5) \times (\text{new } y)$ from Obj. BFS $(0, 2, 2, 0)$, $z = 10$. Most negative is $-4/3$ ($x$ enters). Smallest $\theta$-ratio is $3$ ($u$ departs). Pivot element $= 2/3$.

| Basic | $x$ | $y$ | $u$ | $v$ | RHS | $\theta$-ratio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **$u$** | **$2/3$** | $0$ | $1$ | $-1/3$ | $2$ | $2 / (2/3) = 3$ (min) |
| $y$ | $1/3$ | $1$ | $0$ | $1/3$ | $2$ | $2 / (1/3) = 6$ |
| **Obj** | **$-4/3$** | $0$ | $0$ | $5/3$ | $10$ | |

**Tableau 2 (Optimal)**: Divide row $u$ by $2/3$; eliminate column $x$ from row $y$ and Obj. All objective entries $\ge 0$: **Optimal BFS $(3, 1, 0, 0)$**, **$x = 3, y = 1, z = 14$**.

| Basic | $x$ | $y$ | $u$ | $v$ | RHS |
| :--- | :---: | :---: | :---: | :---: | :---: |
| $x$ | $1$ | $0$ | $3/2$ | $-1/2$ | **$3$** |
| $y$ | $0$ | $1$ | $-1/2$ | $1/2$ | **$1$** |
| **Obj** | $0$ | $0$ | $2$ | $1$ | **$14$** |

```mermaid
flowchart LR
    O["(0,0)<br/>BFS (0,0,4,6)<br/>z = 0"] -- "1: y enters, v leaves" --> P["(0,2)<br/>BFS (0,2,2,0)<br/>z = 10"]
    P -- "2: x enters, u leaves" --> R["(3,1)<br/>BFS (3,1,0,0)<br/>z = 14 (Optimal)"]
    O -. "unused edge" .-> Q["(4,0)<br/>z = 12"]
    Q -.-> R

    style O fill:transparent,stroke:#7f8c8d,stroke-width:2px
    style P fill:transparent,stroke:#3498db,stroke-width:2px
    style Q fill:transparent,stroke:#7f8c8d,stroke-width:1px,stroke-dasharray:4
    style R fill:transparent,stroke:#2ecc71,stroke-width:3px
    linkStyle 0,1 stroke:#2ecc71,stroke-width:3px
```

```dataviewjs
const p = "Assets/Simulators/SIM-07_simplex-tableau.html";
let html = await app.vault.adapter.read(p);
const simCss = await app.vault.adapter.read("Assets/Simulators/simulators.css");
html = html.replace("<link rel=\"stylesheet\" href=\"simulators.css\">", `<style>${simCss}</style>`);
const f = dv.container.createEl("iframe");
f.scrolling = "no";
f.setAttribute("allowtransparency", "true");
f.style.cssText = "width:100%;border:0;background-color:transparent!important;overflow:hidden;box-sizing:border-box";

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

## 6. Quick Reference and Pitfalls

### 6.1 Side-by-Side Comparison

| Feature | Simplex Method | Augmenting Path (Ford-Fulkerson) |
| :--- | :--- | :--- |
| **Problem** | General Linear Programming | Maximum Flow |
| **Initial state** | Initial BFS (e.g., all-slack point) | Zero flow ($x_{ij} = 0$) |
| **Improvement step** | Pivot to adjacent extreme point | Push $r$ units along augmenting path |
| **Selection rule** | Most negative objective entry + min $\theta$-ratio | Any valid path (forward spare capacity / backward flow) |
| **Stopping rule** | All objective-row entries $\ge 0$ | No flow-augmenting path exists |
| **Degeneration / Failure** | No positive pivot-column entry $\implies$ unbounded | Bad path sequence can take $2U$ iterations |

### 6.2 Key Pitfalls

> [!warning] Watch Out For
> - **Simplex $\theta$-ratios**: Compute $\theta$ **only for positive entries** in the pivot column; ignore $0$ or negative entries.
> - **Simplex objective row**: Optimal means all entries $\ge 0$. Because objective entries start negative, subtracting `(negative entry) * (new pivot row)` in Step 4 adds to $z$.
> - **Flow conservation**: Applies **only to intermediate vertices** ($2, \dots, n - 1$), never to the source or sink.
> - **Backward edges**: Path *search* ignores edge directions, but path *augmentation* **decreases** flow on backward edges (bounded by current flow $x_{ji}$, not $u_{ji} - x_{ji}$).