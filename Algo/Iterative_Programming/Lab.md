---
title: "Lab 5 - Iterative Improvement"
aliases:
  - Lab 5 Study Notes
  - Iterative Improvement Lab
tags:
  - algorithms
  - iterative-improvement
  - lab
  - maximum-flow
  - coins
  - graph-problem
---

# Lab 5 - Iterative Improvement

## Prerequisites & Navigation

Start with a feasible or valid solution, make a local improvement, and stop when no improving change remains.

* [[#Question 1 - Coin Flip Intervals|Question 1 - Coin Flip Intervals]]
* [[#Question 2 - Maximum Flow|Question 2 - Maximum Flow]]
* [[#Question 3 - Parliament Pacification|Question 3 - Parliament Pacification]]

## Iterative Improvement Overview

The general pattern is:

1. Construct a feasible solution.
2. Find an improving change.
3. Apply the change and repeat.
4. Stop when no improvement exists.

| Problem | What is improved? |
|---|---|
| Coins | Reduce the number of planned flip intervals |
| Maximum flow | Increase the amount sent from source to sink |
| Parliament | Reduce enemy pairs within the same chamber |

> [!warning] Local Optimum
> Stopping at a local optimum does not always imply a global optimum. For all three lab problems, the stated stopping condition is sufficient.

## Question 1 - Coin Flip Intervals

> [!question] Question
> There are $n$ coins in a line, initially heads ($H$) or tails ($T$).
>
> In one move, turn over any number of consecutive coins.
>
> **a.** Write pseudocode that turns all coins heads-up using the minimum moves.
>
> **b.** Trace the algorithm for $A=[H,T,T,H,T,T,H,T]$.
>
> **c.** Find the worst-case minimum number of moves.
>
> **d.** Determine time and auxiliary-space complexity.

### Concept

An initial plan flips every tail separately. Adjacent tail positions merge into one interval because one contiguous flip replaces two separate flips.

$$
f(S)=\text{number of planned flip intervals}
$$

Each merge reduces the objective by $1$.

> [!success]- Solution (click to expand)
> ### a) Pseudocode
>
> ```text
> ALGORITHM ImproveCoinFlips(A[0..n-1])
> // Input: Array of coins
> // Output: Minimum list of consecutive flip intervals
>
> flips <- []
>
> // Initial solution: flip every tail separately
> for i <- 0 to n-1 do
>     if A[i] = T then
>         flips.append([i, i])
>
> improved <- [flips[0]]
> last <- 0
>
> for i <- 1 to length(flips)-1 do
>     if improved[last][1] + 1 = flips[i][0] then
>         improved[last][1] <- flips[i][1]
>     else
>         improved.append(flips[i])
>         last <- last + 1
>
> return improved
> ```
>
> ### b) Trace
>
> | Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
> |---|---|---|---|---|---|---|---|---|
> | $A$ | $H$ | $T$ | $T$ | $H$ | $T$ | $T$ | $H$ | $T$ |
>
> ```mermaid
> flowchart LR
>     I["Initial<br/>[1,1], [2,2], [4,4], [5,5], [7,7]<br/>5 moves"]
>     M1["Merge 1<br/>[1,2], [4,4], [5,5], [7,7]<br/>4 moves"]
>     M2["Merge 2<br/>[1,2], [4,5], [7,7]<br/>3 moves"]
>     I --> M1 --> M2
>     style I fill:transparent,stroke:#3498db,stroke-width:2px
>     style M1 fill:transparent,stroke:#3498db,stroke-width:2px
>     style M2 fill:transparent,stroke:#2ecc71,stroke-width:3px
> ```
>
> Final plan:
>
> $$[1,2], \quad [4,5], \quad [7,7]$$
>
> ### c) Worst Case
>
> Alternating coins maximize the number of separate tail groups:
>
> $$T,H,T,H,T,H,\ldots$$
>
> Therefore,
>
> $$r_{\max}=\left\lceil\frac{n}{2}\right\rceil$$
>
> ### d) Complexity
>
> * Build at most $n$ intervals.
> * Scan them once.
> * No shifting is required.
>
> **Time:** $\Theta(n)$
>
> **Auxiliary space:** $\Theta(n)$

> [!note]- Notes
> The optimum is one interval for each consecutive group of tails.

```dataviewjs
const p = "Assets/Simulators/SIM-LAB1_coin-flips.html";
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
f.srcdoc = html;
```

## Question 2 - Maximum Flow

> [!question] Question
> Given the capacity matrix below, start with zero flow and increase it along residual paths.
>
> $$
> C=
> \begin{bmatrix}
> 0&3&2&0\\
> 0&0&2&2\\
> 0&0&0&3\\
> 0&0&0&0
> \end{bmatrix}
> $$
>
> The vertex order is $[s,A,B,t]$. DFS uses neighbors in that order and allows backward residual edges.
>
> **a.** Write pseudocode using DFS.
>
> **b.** Trace every augmentation and determine the maximum flow.
>
> **c.** Determine time and auxiliary-space complexity.

### Concept

* **Forward residual:** $R[u][v]-\Delta$
* **Backward residual:** $R[v][u]+\Delta$

The backward residual edge is not a new physical edge. It lets the algorithm cancel or redirect earlier flow.

![[Assets/Diagrams/Lab-Q2-network.excalidraw|700]]

> [!success]- Solution (click to expand)
> ### a) Pseudocode
>
> ```text
> ALGORITHM MaxFlow(C[0..V-1][0..V-1], s, t)
> // Input: Capacity matrix, source, sink
> // Output: Maximum flow value
>
> R <- Copy(C)
> maxFlow <- 0
> path <- DFS(R, s, t)
>
> while path != null do
>     delta <- infinity
>     for i <- 0 to length(path)-2 do
>         u <- path[i]
>         v <- path[i+1]
>         delta <- min(delta, R[u][v])
>
>     for i <- 0 to length(path)-2 do
>         u <- path[i]
>         v <- path[i+1]
>         R[u][v] <- R[u][v] - delta
>         R[v][u] <- R[v][u] + delta
>
>     maxFlow <- maxFlow + delta
>     path <- DFS(R, s, t)
>
> return maxFlow
> ```
>
> ### b) Augmenting-Path Trace
>
> | Step | DFS path | Bottleneck $\Delta$ | Flow |
> |---|---|---:|---:|
> | 1 | $s\to A\to B\to t$ | $\min(3,2,3)=2$ | $2$ |
> | 2 | $s\to A\to t$ | $\min(1,2)=1$ | $3$ |
> | 3 | $s\to B\to A\to t$ | $\min(2,2,1)=1$ | $4$ |
> | 4 | $s\to B\to t$ | $\min(1,3)=1$ | $5$ |
> | 5 | `null` | – | $5$ |
>
> In Step 3, $B\to A$ cancels part of the earlier $A\to B$ flow and reroutes it through $A\to t$.
>
> ```mermaid
> flowchart LR
>     S0["Start<br/>F = 0"] --> S1["Step 1<br/>s-A-B-t, Δ = 2<br/>F = 2"]
>     S1 --> S2["Step 2<br/>s-A-t, Δ = 1<br/>F = 3"]
>     S2 --> S3["Step 3<br/>s-B-A-t, Δ = 1<br/>F = 4"]
>     S3 --> S4["Step 4<br/>s-B-t, Δ = 1<br/>F = 5"]
>     S4 --> Stop["Residual path: null"]
>     style Stop fill:transparent,stroke:#2ecc71,stroke-width:3px
> ```
>
> Therefore, $F_{\max}=5$. No residual $s$-to-$t$ path remains after Step 4, so the flow is maximal.
>
> ### c) Complexity
>
> Let $V$ be the number of vertices and $F$ the maximum integer flow.
>
> * DFS: $O(V^2)$ time, $O(V)$ space.
> * Bottleneck and update loops: $O(V)$ time.
> * At most $F+1$ DFS calls.
>
> $$O((F+1)V^2+(F+1)V)=O((F+1)V^2)$$
>
> **Auxiliary space:** $O(V^2)$ for the residual matrix and DFS stack.

> [!note]- Notes
> Residual capacities are recalculated after every augmentation. A backward residual edge permits cancellation or rerouting of existing flow.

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
f.srcdoc = html.replace("</body>", `<script>requestAnimationFrame(()=>{const s=document.getElementById('pre');s.value='lab';s.dispatchEvent(new Event('change'));});</script></body>`);
```

## Question 3 - Parliament Pacification

> [!question] Question
> Every parliamentarian has at most three enemies, and enmity is mutual.
>
> Is it always possible to divide the parliament into two chambers so nobody has more than one enemy in their own chamber?
>
> $$
> G[0]=[1,2,3],\quad G[1]=[0,2],\quad G[2]=[0,1,3]
> $$
>
> $$
> G[3]=[0,2,4],\quad G[4]=[3,5],\quad G[5]=[4]
> $$
>
> Initial assignment:
>
> $$\text{chamber}=[0,0,0,1,1,1]$$
>
> **a.** Write iterative-improvement pseudocode.
>
> **b.** Apply it to the example and show each improvement.
>
> **c.** Determine time and auxiliary-space complexity.

### Concept

A member with at least two enemies in the same chamber has at most one enemy outside because degree is at most $3$. Switching chambers reduces the number of enemy pairs within the chambers.

> [!success]- Solution (click to expand)
> ### a) Pseudocode
>
> ```text
> ALGORITHM Pacify(G[0..n-1], chamber[0..n-1])
> // Input: Enemy adjacency lists and initial assignments
> // Output: Valid two-chamber assignment
>
> while true do
>     toMove <- -1
>
>     for member <- 0 to n-1 do
>         enemyCount <- 0
>         for each enemy in G[member] do
>             if chamber[enemy] = chamber[member] then
>                 enemyCount <- enemyCount + 1
>
>         if enemyCount >= 2 then
>             toMove <- member
>             break
>
>     if toMove = -1 then
>         break
>
>     chamber[toMove] <- 1 - chamber[toMove]
>
> return chamber
> ```
>
> ### b) Improvement Trace
>
> | Stage | Chamber 0 | Chamber 1 | Move |
> |---|---|---|---|
> | Initial | $\{0,1,2\}$ | $\{3,4,5\}$ | Move $0$ |
> | Move $0$ | $\{1,2\}$ | $\{0,3,4,5\}$ | Move $3$ |
> | Move $3$ | $\{1,2,3\}$ | $\{0,4,5\}$ | Move $2$ |
> | Move $2$ | $\{1,3\}$ | $\{0,2,4,5\}$ | Stop |
>
> ```mermaid
> flowchart LR
>     I["Initial<br/>C0={0,1,2}<br/>C1={3,4,5}"] --> M0["Move 0<br/>C0={1,2}<br/>C1={0,3,4,5}"]
>     M0 --> M3["Move 3<br/>C0={1,2,3}<br/>C1={0,4,5}"]
>     M3 --> M2["Move 2<br/>C0={1,3}<br/>C1={0,2,4,5}"]
>     M2 --> V["Valid division<br/>No member has 2 enemies in-chamber"]
>     style M0 fill:transparent,stroke:#3498db,stroke-width:2px
>     style M3 fill:transparent,stroke:#3498db,stroke-width:2px
>     style M2 fill:transparent,stroke:#3498db,stroke-width:2px
>     style V fill:transparent,stroke:#2ecc71,stroke-width:3px
> ```
>
> **Why a valid division always exists:**
>
> Switching a member with at least two enemies inside moves that member next to at most one enemy from its former side. The nonnegative count of enemy pairs within the chambers decreases by at least $1$, so the process terminates.
>
> ### c) Complexity
>
> Let $n$ be the number of parliamentarians.
>
> * Each member has at most $3$ neighbors.
> * One scan checks $O(n)$ members in $O(n)$ time.
> * $F=P_0+P_1$ decreases by at least $1$ per move.
> * Initially $F\le 3n/2$, so there are $O(n)$ moves.
>
> $$\text{Time}=O(n)\cdot O(n)=O(n^2)$$
>
> **Auxiliary space:** $O(1)$ for extra variables because the chamber array is updated in place.

> [!note]- Notes
> The stopping condition is exactly the required answer: every member has at most one enemy in its own chamber.

```dataviewjs
const p = "Assets/Simulators/SIM-LAB3_parliament.html";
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
f.srcdoc = html;
```
