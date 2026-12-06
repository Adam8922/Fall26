---
title: "Tutorial 6 - Sheet 6: Iterative Improvement Practice"
aliases:
  - Tutorial 6 Study Notes
  - Sheet 6 Solutions
tags:
  - algorithms
  - tutorial
  - linear-programming
  - simplex-method
  - maximum-flow
  - ford-fulkerson
---

# Tutorial 6 - Sheet 6

## Contents

Assumes you have completed [[Lecture|Iterative Improvement Lecture]].

* [[#Question 1 - Graphical LP Formulation & Solution|Question 1 - Graphical LP Formulation & Solution]]
* [[#Question 2 - LP Outcomes (Feasible, Infeasible, Unbounded)|Question 2 - LP Outcomes (Feasible, Infeasible, Unbounded)]]
* [[#Question 3 - Standard Form & Simplex Method|Question 3 - Standard Form & Simplex Method]]
* [[#Question 4 - Simplex with Surplus Variable & Unboundedness|Question 4 - Simplex with Surplus Variable & Unboundedness]]
* [[#Question 5 - Graphical Infeasibility|Question 5 - Graphical Infeasibility]]
* [[#Question 6 - Maximum Flow (Ford-Fulkerson & Min-Cut)|Question 6 - Maximum Flow (Ford-Fulkerson & Min-Cut)]]

## Question 1 - Graphical LP Formulation & Solution

> [!question] Question
> A factory produces two products $x$ and $y$.
>
> * **Profit:** $4$ per unit of $x$, $6$ per unit of $y$.
>
> * **Constraints:**
>
>   * $2x + y \le 8$
>
>   * $x + 2y \le 10$
>
>   * $x, y \ge 0$
>
> **i.** Formulate the LP model.
> **ii.** Identify:
> * Objective function
> * Constraints
>
> **iii.** Sketch the feasible region.
> **iv.** List all corner (extreme) points of the feasible region.
> **v.** Evaluate the objective function at each point.
> **vi.** Determine the optimal solution.

### Concept

To solve a two-variable LP graphically:

1. **Model**: Define decision variables and write the linear objective $z = c_1 x + c_2 y$ and all constraints.

2. **Draw boundaries**: Replace each inequality with $=$ and plot the line using two intercepts ($x = 0$ and $y = 0$).

3. **Select half-planes**: Test a point (typically $(0, 0)$) to determine which side satisfies each inequality; their intersection is the **feasible region**.

4. **Identify corners**: Solve pairs of intersecting boundary equations (including axes).

5. **Optimize**: By the **Extreme Point Theorem**, evaluate $z$ at every feasible corner and pick the largest (or smallest) value.

> [!success]- Solution (click to expand)
> **i–ii) LP Model**
>
> * **Objective function**: Maximize $z = 4x + 6y$
>
> * **Constraints**: $2x + y \le 8$, $x + 2y \le 10$, and $x, y \ge 0$.
>
> **iii–iv) Feasible Region and Corners**
>
> * Line $2x + y = 8$ has intercepts $(4, 0)$ and $(0, 8)$. Testing $(0, 0)$ gives $0 \le 8$ (shade toward origin).
>
> * Line $x + 2y = 10$ has intercepts $(10, 0)$ and $(0, 5)$. Testing $(0, 0)$ gives $0 \le 10$ (shade toward origin).
>
> * **Crossing point**: Solve $2x + y = 8$ and $x + 2y = 10$. From the first, $y = 8 - 2x$; substituting into the second gives $x + 2(8 - 2x) = 10 \implies -3x = -6 \implies x = 2$, so $y = 4$.
>
> * **Feasible corners**: $(0, 0)$, $(4, 0)$, $(0, 5)$, $(2, 4)$.
>
> ```mermaid
> flowchart LR
>     O["(0, 0)<br/>z = 0"] --- A["(4, 0)<br/>z = 16"]
>     O --- B["(0, 5)<br/>z = 30"]
>     A --- C["(2, 4)<br/>z = 32 (Optimal)"]
>     B --- C
> 
>     style O fill:transparent,stroke:#7f8c8d,stroke-width:2px
>     style A fill:transparent,stroke:#3498db,stroke-width:2px
>     style B fill:transparent,stroke:#3498db,stroke-width:2px
>     style C fill:transparent,stroke:#2ecc71,stroke-width:3px
> 
> ```
>
> **v) Evaluate Objective at All Feasible Corners**
>
> | Corner $(x, y)$ | $z = 4x + 6y$ | Profit | 
> | ----- | ----- | ----- | 
> | $(0, 0)$ | $4(0) + 6(0)$ | $0$ | 
> | $(4, 0)$ | $4(4) + 6(0)$ | $16$ | 
> | $(0, 5)$ | $4(0) + 6(5)$ | $30$ | 
> | $(2, 4)$ | $4(2) + 6(4)$ | $32$ | 
>
> **vi) Optimal Solution**
> 
>
> $$
> x = 2, \quad y = 4, \quad z_{\max} = 32
> $$
>
> 
> Produce $2$ units of $x$ and $4$ units of $y$.

> [!note]- Notes
>
> * At the optimal point $(2, 4)$, both resource constraints are **tight** ($2(2) + 4 = 8$ and $2 + 2(4) = 10$).
>
> * Intercepts $(0, 8)$ and $(10, 0)$ are *not* feasible corners because $(0, 8)$ violates $x + 2y \le 10$ and $(10, 0)$ violates $2x + y \le 8$.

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
  if (doc?.body) f.style.height = (Math.ceil(doc.body.getBoundingClientRect().height) + 2) + "px";
};
f.addEventListener("load", () => {
  resize();
  const doc = f.contentDocument;
  if (doc?.body) new ResizeObserver(resize).observe(doc.body);
});
f.srcdoc = html.replace("</body>", `<script>requestAnimationFrame(()=>{const s=document.getElementById('pre');s.value='Sheet Q1: max 4x+6y';s.dispatchEvent(new Event('change'));});</script></body>`);
```

## Question 2 - LP Outcomes (Feasible, Infeasible, Unbounded)

> [!question] Question
> For each case, determine whether the linear programming problem is **feasible**, **infeasible**, or **unbounded**.
> **(a)** $x + y \le 5, \quad x + y \ge 10$.
> **(b)** Maximize $z = x + y$ subject to $x - y \ge 0, \quad x, y \ge 0$.
> **(c)** $x + y \le 4, \quad x \ge 0, \quad y \ge 0$.

### Concept

An LP has three possible outcomes:

* **Feasible**: At least one point satisfies all constraints (a bounded nonempty region always has a finite optimum).

* **Infeasible**: Constraints contradict each other; no admissible point exists.

* **Unbounded**: Feasible points can improve the objective indefinitely ($z \to +\infty$ for maximization, or $z \to -\infty$ for minimization).

**Important distinction**: An **unbounded feasible region** can still have a **finite optimal solution** (e.g., minimizing $x + y$ on $x, y \ge 0$). The *problem* is unbounded only when the objective itself can improve without bound.

> [!success]- Solution (click to expand)
> **(a) Infeasible**
>
> * Testing $(0, 0)$: $0 \le 5$ holds, but $0 \ge 10$ fails.
>
> * Testing $(10, 0)$: $10 \ge 10$ holds, but $10 \le 5$ fails.
>
> * A point would need $10 \le x + y \le 5$, which is impossible. No feasible region exists.
>
> **(b) Unbounded**
>
> * Boundary $x - y = 0$ ($y = x$) with $x - y \ge 0$ and $x, y \ge 0$ forms an open wedge below $y = x$ in the first quadrant.
>
> * Test $(2, 1)$: $2 - 1 \ge 0$, $z = 3$ (feasible).
>
> * Along the ray $(x, y) = (t, 0)$ for $t \ge 0$, every point is feasible and $z = t \to \infty$. No finite maximum exists.
>
> **(c) Feasible**
>
> * Testing $(0, 0)$, $(4, 0)$, and $(0, 4)$ all satisfy $x + y \le 4$ and $x, y \ge 0$.
>
> * The constraints enclose a bounded triangle with corners $(0, 0)$, $(4, 0)$, and $(0, 4)$.
>
> ```mermaid
> flowchart LR
>     Q2A["(a) 10 <= x+y <= 5<br/>Infeasible"] ~~~ Q2B["(b) x-y >= 0, (t,0) -> inf<br/>Unbounded"] ~~~ Q2C["(c) Triangle (0,0),(4,0),(0,4)<br/>Feasible"]
> 
>     style Q2A fill:transparent,stroke:#e74c3c,stroke-width:2px
>     style Q2B fill:transparent,stroke:#e67e22,stroke-width:2px
>     style Q2C fill:transparent,stroke:#2ecc71,stroke-width:2px
> 
> ```

> [!note]- Notes
> Case (c) gives no objective function, so you only check whether the constraint set is nonempty; because it is also bounded, any linear objective over it would have a finite optimum.

```dataviewjs
const p = "Assets/Simulators/SIM-03_lp-outcomes.html";
let html = await app.vault.adapter.read(p);
const simCss = await app.vault.adapter.read("Assets/Simulators/simulators.css");
html = html.replace("<link rel=\"stylesheet\" href=\"simulators.css\">", `<style>${simCss}</style>`);
const f = dv.container.createEl("iframe");
f.scrolling = "no";
f.setAttribute("allowtransparency", "true");
f.style.cssText = "width:100%;border:0;background-color:transparent!important;overflow:hidden;box-sizing:border-box";
const resize = () => {
  const doc = f.contentDocument;
  if (doc?.body) f.style.height = (Math.ceil(doc.body.getBoundingClientRect().height) + 2) + "px";
};
f.addEventListener("load", () => {
  resize();
  const doc = f.contentDocument;
  if (doc?.body) new ResizeObserver(resize).observe(doc.body);
});
f.srcdoc = html.replace("</body>", `<script>requestAnimationFrame(()=>selectCase(4));</script></body>`);
```

## Question 3 - Standard Form & Simplex Method

> [!question] Question
> Consider the linear programming problem:
> 
>
> $$
> \text{Maximize } z = 2x + 3y
> $$
>
> $$
> \text{subject to } x + y \le 4, \quad 2x + y \le 5, \quad x, y \ge 0.
> $$
>
> 
> **i.** Introduce slack variables.
> **ii.** Write the system as equations.
> **iii.** Identify basic and non-basic variables.
> **iv.** Use the simplex method to find the optimal solution.

### Concept

* **Standard form & slack variables**: Convert $\le$ constraints to equalities using non-negative slack variables $s_1, s_2 \ge 0$ (measuring unused capacity) and write the objective row as $z - 2x - 3y = 0$. All RHS values must be non-negative.

* **Basic vs. non-basic**: Set $n - m$ non-basic variables to $0$ ($x = y = 0$) and read the $m$ basic variables ($s_1, s_2$) whose columns are identity columns.

* **Pivot rules**:

  1. **Column first**: Pick the most negative entry in the $z$-row (entering variable).

  2. **Row next**: Compute $\theta = \text{RHS} / \text{pivot-col entry}$ for **positive** entries only; pick the smallest non-negative ratio (departing variable). If tied at $0$, choose the higher denominator.

  3. **Pivot**: Normalize the pivot row to $1$, eliminate all other entries in the pivot column (including the $z$-row), and relabel the basis. Stop when all $z$-row entries are $\ge 0$.

> [!success]- Solution (click to expand)
> **i–iii) Standard Form, Equations, and Initial Basis**
> Add non-negative slack variables $s_1, s_2 \ge 0$:
> 
>
> $$
> \begin{aligned} > z - 2x - 3y &= 0 \\ > x + y + s_1 &= 4 \\ > 2x + y + s_2 &= 5 > \end{aligned}
> $$
>
> * **Non-basic variables**: $x = 0, \; y = 0$.
>
> * **Basic variables**: $s_1 = 4, \; s_2 = 5$, with $z = 0$.
>
> **iv) Simplex Tableau Iterations**
>
> **Initial Tableau**: Most negative $z$-row entry is $-3$ under $y$ ($y$ enters). Ratios: $\theta_{s_1} = 4/1 = 4$, $\theta_{s_2} = 5/1 = 5$. Minimum ratio is $4$, so $s_1$ leaves. Pivot element $= 1$.
>
> | Basic | $x$ | $y$ | $s_1$ | $s_2$ | RHS | $\theta$-ratio | 
> | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
> | $s_1$ | $1$ | $1$ | $1$ | $0$ | $4$ | $4/1 = 4$ (min) | 
> | $s_2$ | $2$ | $1$ | $0$ | $1$ | $5$ | $5/1 = 5$ | 
> | $z$ | $-2$ | $-3$ | $0$ | $0$ | $0$ |  | 
>
> **Pivot Operations**: Since the pivot is already $1$, $R_1$ is unchanged. Eliminate column $y$ from $R_2$ and $R_z$:
>
> * $R_1 \leftarrow R_1$
>
> * $R_2 \leftarrow R_2 - R_1$
>
> * $R_z \leftarrow R_z + 3R_1$
>
> **Updated Tableau**: Replace $s_1$ with $y$ in Basic.
>
> | Basic | $x$ | $y$ | $s_1$ | $s_2$ | RHS | 
> | ----- | ----- | ----- | ----- | ----- | ----- | 
> | $y$ | $1$ | $1$ | $1$ | $0$ | $4$ | 
> | $s_2$ | $1$ | $0$ | $-1$ | $1$ | $1$ | 
> | $z$ | $1$ | $0$ | $3$ | $0$ | $12$ | 
>
> **Optimality Check**: All $z$-row coefficients ($1, 0, 3, 0$) are non-negative $\implies$ **Stop (optimal)**.
> Reading the RHS with non-basic $x = s_1 = 0$:
> 
>
> $$
> x = 0, \quad y = 4, \quad z_{\max} = 2(0) + 3(4) = 12
> $$
>
> ```mermaid
> flowchart LR
>     P0["(0, 0)<br/>Basic: s1=4, s2=5<br/>z = 0"] -- "y enters, s1 leaves" --> P1["(0, 4)<br/>Basic: y=4, s2=1<br/>z = 12 (Optimal)"]
> 
>     style P0 fill:transparent,stroke:#7f8c8d,stroke-width:2px
>     style P1 fill:transparent,stroke:#2ecc71,stroke-width:3px
>     linkStyle 0 stroke:#2ecc71,stroke-width:3px
> 
> ```

> [!note]- Notes
> Simplex finishes in a single pivot here because $y$ has the steeper profit ($3 > 2$) and hits the tightest bound $x + y = 4$ directly at $(0, 4)$, leaving $s_2 = 1$ unit of slack in the second constraint.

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
  if (doc?.body) f.style.height = (Math.ceil(doc.body.getBoundingClientRect().height) + 2) + "px";
};
f.addEventListener("load", () => {
  resize();
  const doc = f.contentDocument;
  if (doc?.body) new ResizeObserver(resize).observe(doc.body);
});
f.srcdoc = html.replace("</body>", `<script>requestAnimationFrame(()=>{const s=document.getElementById('preset');s.value='s3';s.dispatchEvent(new Event('change'));});</script></body>`);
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
  if (doc?.body) f.style.height = (Math.ceil(doc.body.getBoundingClientRect().height) + 2) + "px";
};
f.addEventListener("load", () => {
  resize();
  const doc = f.contentDocument;
  if (doc?.body) new ResizeObserver(resize).observe(doc.body);
});
f.srcdoc = html.replace("</body>", `<script>requestAnimationFrame(()=>{const s=document.getElementById('pre');s.value='s3';s.dispatchEvent(new Event('change'));});</script></body>`);
```

## Question 4 - Simplex with Surplus Variable & Unboundedness

> [!question] Question
> Consider the following linear programming problem:
> 
>
> $$
> \text{Maximize } z = x + y
> $$
>
> $$
> \text{subject to } x - y \ge 2, \quad x \ge 0, \quad y \ge 0.
> $$
>
> 
> **i.** Use the simplex method to solve this problem.
> **ii.** Verify your solution using the graphical method.

### Concept

* **Surplus variable**: For a $\ge$ constraint, **subtract** a non-negative surplus variable $s \ge 0$ to form an equality ($x - y - s = 2$).

* **Initial basis selection & clearing**: Because setting $x = y = 0$ would give $s = -2 < 0$ (infeasible), choose $x$ as the initial basic variable ($x = 2 \ge 0$) and **clear its** $z$**-row entry** ($-1 \to 0$) so its column becomes an identity column $(1, 0)^T$ before any pivot selection.

* **Unboundedness test**: If an entering variable's column has **no positive entries** in the constraint rows, no valid $\theta$-ratio exists and the LP is **unbounded**.

> [!success]- Solution (click to expand)
> **i) Simplex Method**
>
> 1. **Standard form**: Subtract surplus $s \ge 0$:
>    
>
>    $$
>    z - x - y = 0, \qquad x - y - s = 2
>    $$
>
>    
>    Choose $x$ as basic ($x = 2 \ge 0$, $y = s = 0$).
>
> 2. **Prepare initial tableau (clear basic column** $x$**)**:
>    Currently $x$'s column is $(1, -1)^T$. Apply $R_z \leftarrow R_z + R_1$ to make $x$'s column $(1, 0)^T$:
>
>    | Before | $x$ | $y$ | $s$ | RHS |  | After | $x$ | $y$ | $s$ | RHS | 
>    | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
>    | $x$ | $1$ | $-1$ | $-1$ | $2$ | $\longrightarrow$ | $x$ | $1$ | $-1$ | $-1$ | $2$ | 
>    | $z$ | $-1$ | $-1$ | $0$ | $0$ |  | $z$ | $0$ | $-2$ | $-1$ | $2$ | 
>
> 3. **Pivot selection & stopping test**:
>
>    * **Choose column**: Most negative $z$-row entry is $-2$ under $y \implies y$ enters.
>
>    * **Choose row**: The only constraint-row entry in column $y$ is $-1 \le 0$. Because there is **no positive entry**, no valid $\theta$-ratio or leaving row exists.
>
>    * **Stop**: No pivot can be performed; the objective is **unbounded above**.
>
> **ii) Graphical Verification**
>
> 1. Draw boundary $x - y = 2$ ($x = y + 2$), passing through $(2, 0)$.
>
> 2. Test $(3, 0): 3 \ge 2$ (valid); test $(1, 0): 1 \not\ge 2$ (invalid). The feasible region lies to the right of $x - y = 2$ in the first quadrant.
>
> 3. Along the ray $(x, y) = (2 + t, t)$ for $t \ge 0$, every point is feasible and:
>    
>
>    $$
>    z = (2 + t) + t = 2 + 2t \to \infty
>    $$
>
>    
>    Hence there is **no finite maximum**.

> [!note]- Notes
> Always clear the $z$-row coefficient of any non-slack initial basic variable before checking optimality or picking a pivot column. Without $R_z \leftarrow R_z + R_1$, the $z$-row would falsely report $z = 0$ instead of $z = 2$ at $(2, 0)$.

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
  if (doc?.body) f.style.height = (Math.ceil(doc.body.getBoundingClientRect().height) + 2) + "px";
};
f.addEventListener("load", () => {
  resize();
  const doc = f.contentDocument;
  if (doc?.body) new ResizeObserver(resize).observe(doc.body);
});
f.srcdoc = html.replace("</body>", `<script>requestAnimationFrame(()=>{const s=document.getElementById('pre');s.value='s4';s.dispatchEvent(new Event('change'));});</script></body>`);
```

## Question 5 - Graphical Infeasibility

> [!question] Question
> Consider the following linear programming problem:
> 
>
> $$
> \text{Maximize } z = 2x + y
> $$
>
> $$
> \text{subject to } x + y \le 3, \quad x + y \ge 7, \quad \text{and } x, y \ge 0.
> $$
>
> 
> **i.** Sketch (or describe) the constraints $x + y \le 3$ and $x + y \ge 7$.
> **ii.** Determine whether any point $(x, y)$ satisfies all constraints simultaneously.

### Concept

When two linear constraints define parallel boundary lines whose valid half-planes face away from each other, their intersection is empty and the LP is **infeasible**.

> [!success]- Solution (click to expand)
> **i) Plot / Describe the Constraints**
>
> * **Constraint 1 (**$x + y \le 3$**)**: Boundary passes through $(3, 0)$ and $(0, 3)$. Testing $(0, 0)$ gives $0 \le 3$ (true), so shade **toward the origin**.
>
> * **Constraint 2 (**$x + y \ge 7$**)**: Boundary passes through $(7, 0)$ and $(0, 7)$. Testing $(0, 0)$ gives $0 \ge 7$ (false), so shade **away from the origin**.
>
> **ii) Determine Feasibility**
> A feasible point would require $x + y \le 3$ and $x + y \ge 7$ simultaneously:
> 
>
> $$
> 7 \le x + y \le 3
> $$
>
> 
> This is impossible, so **no point** $(x, y)$ **satisfies all constraints**. The LP is **Infeasible**.

> [!note]- Notes
> Because there is no feasible region, the objective function $z = 2x + y$ plays no role—an infeasible LP has no solution regardless of whether you maximize or minimize.

```dataviewjs
const p = "Assets/Simulators/SIM-03_lp-outcomes.html";
let html = await app.vault.adapter.read(p);
const simCss = await app.vault.adapter.read("Assets/Simulators/simulators.css");
html = html.replace("<link rel=\"stylesheet\" href=\"simulators.css\">", `<style>${simCss}</style>`);
const f = dv.container.createEl("iframe");
f.scrolling = "no";
f.setAttribute("allowtransparency", "true");
f.style.cssText = "width:100%;border:0;background-color:transparent!important;overflow:hidden;box-sizing:border-box";
const resize = () => {
  const doc = f.contentDocument;
  if (doc?.body) f.style.height = (Math.ceil(doc.body.getBoundingClientRect().height) + 2) + "px";
};
f.addEventListener("load", () => {
  resize();
  const doc = f.contentDocument;
  if (doc?.body) new ResizeObserver(resize).observe(doc.body);
});
f.srcdoc = html.replace("</body>", `<script>requestAnimationFrame(()=>selectCase(3));</script></body>`);
```

## Question 6 - Maximum Flow (Ford-Fulkerson & Min-Cut)

> [!question] Question
> Find the **maximum flow** in the directed network below. Node $1$ is the source and node $6$ is the sink. Each edge label represents its capacity.
>
> ![[Assets/Diagrams/Q6-original-network.excalidraw|800]]
>
> Show the augmenting paths, bottleneck of each path, the final maximum flow, and a reason why the result is maximal.

### Concept

* **Ford-Fulkerson**: Start with zero flow. Repeatedly find an $s$-to-$t$ path in the residual network (forward edges with $u_{ij} - x_{ij} > 0$, backward edges with $x_{ji} > 0$), push the bottleneck $\delta$ (or $r$), and update forward/backward flows until no residual path remains.

* **Proof of maximality (Min-Cut)**: When no $1 \to 6$ residual path exists, let $S$ be the set of nodes still reachable from source $1$ in the residual network and $T$ be the remaining nodes. Every forward edge from $S$ to $T$ is **saturated**, and the capacity of cut $(S, T)$ equals the total flow—proving no larger flow is possible.

> [!success]- Solution (click to expand)
>
> #### Trace A: DFS Order (neighbors visited in ascending order)
>
> | Step | Augmenting Path | Bottleneck $\delta$ | Total Flow $F$ | 
> | ----- | ----- | ----- | ----- | 
> | $1$ | $1 \to 2 \to 4 \to 6$ | $2$ | $2$ | 
> | $2$ | $1 \to 2 \to 5 \to 4 \to 6$ | $4$ | $6$ | 
> | $3$ | $1 \to 2 \to 5 \to 6$ | $2$ | $8$ | 
> | $4$ | $1 \to 3 \to 2 \to 5 \to 6$ | $1$ | $9$ | 
> | $5$ | $1 \to 3 \to 5 \to 6$ | $5$ | $14$ | 
>
> **Final edge flows (**$x_{ij}/u_{ij}$**) for Trace A**:
> $(1,2)=8/8$, $(1,3)=6/10$, $(3,2)=1/3$, $(2,4)=2/2$, $(2,5)=7/7$, $(3,5)=5/12$, $(5,4)=4/4$, $(4,6)=6/10$, $(5,6)=8/8$.
>
> #### Trace B: Alternative Sequence (demonstrating a backward residual edge)
>
> | Step | Augmenting Path | Bottleneck $\delta$ | Total Flow $F$ | 
> | ----- | ----- | ----- | ----- | 
> | $1$ | $1 \to 2 \to 5 \to 6$ | $7$ | $7$ | 
> | $2$ | $1 \to 3 \to 5 \to 2 \to 4 \to 6$ | $2$ | $9$ | 
> | $3$ | $1 \to 3 \to 5 \to 4 \to 6$ | $4$ | $13$ | 
> | $4$ | $1 \to 3 \to 5 \to 6$ | $1$ | $14$ | 
>
> In **Step 2**, $5 \to 2$ is a **backward edge** that cancels $2$ units of the earlier $2 \to 5$ flow (reducing $x_{25}$ from $7$ to $5$) and reroutes them through $2 \to 4 \to 6$.
>
> ![[Assets/Diagrams/Q6-trace-b-step-2.excalidraw|800]]
>
> *Trace B, Step 2 (labels before augmentation): green = forward hops (+2), red dashed = backward hop (-2 along 2->5).*
>
> **Final edge flows (**$x_{ij}/u_{ij}$**) for Trace B**:
> $(1,2)=7/8$, $(1,3)=7/10$, $(3,2)=0/3$, $(2,4)=2/2$, $(2,5)=5/7$, $(3,5)=7/12$, $(5,4)=4/4$, $(4,6)=6/10$, $(5,6)=8/8$.
>
> #### Why the Result is Maximal ($F_{\max} = 14$)
>
> * No residual path from $1$ to $6$ remains.
>
> * Nodes reachable from $1$ in the final residual network form $S = \{1, 2, 3, 5\}$, leaving $T = \{4, 6\}$.
>
> * Every edge from $S$ to $T$ is saturated: $(2, 4) = 2/2$, $(5, 4) = 4/4$, and $(5, 6) = 8/8$.
>
> * Cut capacity $= 2 + 4 + 8 = 14 = F_{\max}$, proving optimality.
>
> ![[Assets/Diagrams/Q6-final-min-cut.excalidraw|800]]
>
> *Blue nodes = reachable set* $S = \{1,2,3,5\}$*; red nodes =* $T = \{4,6\}$*; thick red edges = saturated min-cut (*$2 + 4 + 8 = 14$*).*

> [!note]- Notes
>
> * Both Trace A and Trace B reach the exact same maximum flow $14$, even though individual edge flows differ (e.g., $(1,2)$ carries $8$ in Trace A vs. $7$ in Trace B).
>
> * In an exam, always state the reachable set $S$ and sum the capacities of the saturated edges crossing from $S$ to $T$ to prove maximality.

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
  if (doc?.body) f.style.height = (Math.ceil(doc.body.getBoundingClientRect().height) + 2) + "px";
};
f.addEventListener("load", () => {
  resize();
  const doc = f.contentDocument;
  if (doc?.body) new ResizeObserver(resize).observe(doc.body);
});
f.srcdoc = html.replace("</body>", `<script>requestAnimationFrame(()=>{const s=document.getElementById('pre');s.value='sheet';s.dispatchEvent(new Event('change'));});</script></body>`);
```