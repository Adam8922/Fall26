---
title: Dynamic Programming (Shortest Paths, Knapsack, Matrix-Chain Multiplication)
aliases:
  - Dynamic Programming
  - DP
  - Matrix-Chain Multiplication
tags:
  - algorithms
  - optimization
  - dynamic-programming
  - shortest-path
  - knapsack
  - matrix-chain-multiplication
---

# Dynamic Programming

## Contents

- [[#1. Dynamic Programming Overview|1. Dynamic Programming Overview]]
- [[#2. Multistage Shortest-Path Problem|2. Multistage Shortest-Path Problem]]
- [[#3. Principle of Optimality and DP Workflow|3. Principle of Optimality and DP Workflow]]
- [[#4. Dynamic Programming, Recursion, and Divide & Conquer|4. Dynamic Programming, Recursion, and Divide & Conquer]]
- [[#5. 0/1 Knapsack|5. 0/1 Knapsack]]
- [[#6. Matrix-Chain Multiplication|6. Matrix-Chain Multiplication]]
- [[#7. Quick Reference and Pitfalls|7. Quick Reference and Pitfalls]]

> [!abstract] The DP Pattern
> Define a subproblem state, express its optimal value using smaller states, compute each needed state once, and retain enough choices to reconstruct an optimal solution.

---

## 1. Dynamic Programming Overview

**Dynamic programming (DP)** is an algorithm-design method for problems whose solution can be viewed as the result of a sequence of decisions. It is especially effective when:

1. The problem has **optimal substructure**: an optimal solution contains optimal solutions to relevant subproblems.
2. The subproblems **overlap**: the same smaller problems recur in multiple parts of a recursive formulation.

DP avoids recomputing those overlapping subproblems by storing their answers in a table (or memoization cache).

> [!tip] Decisions, states, and values
> A **state** describes the remaining or accumulated information relevant to future decisions. A **value function** gives the best objective attainable from that state. A recurrence enumerates the possible next decisions and chooses the best.

### Interactive DP Explorer

Use the step controls to follow the lecture's shortest-path recurrence, a complete 0/1 knapsack table, or the matrix-chain interval table.

```dataviewjs
const p = "Assets/Simulators/SIM-08_dynamic-programming.html";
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

---

## 2. Multistage Shortest-Path Problem

A multistage graph partitions vertices into ordered stages. Every path moves from an earlier stage to a later stage; the task is to select one outgoing option at each stage to minimize total path cost.

### 2.1 Greedy Choice Can Fail

Consider the lecture graph below. Choosing the cheapest edge leaving $S$ gives $S\to A$, but the resulting path costs $1+4+18=23$. The true shortest path is $S\to C\to F\to T$, with cost $5+2+2=9$.

```mermaid
flowchart LR
    S((S)) -->|1| A((A))
    S -->|2| B((B))
    S -->|5| C((C))
    A -->|4| D((D))
    A -->|11| E((E))
    B -->|9| D
    B -->|5| E
    B -->|16| F((F))
    C -->|2| F
    D -->|18| T((T))
    E -->|13| T
    F -->|2| T
    linkStyle 2,8,11 stroke:#2ecc71,stroke-width:4px
```

The highlighted path has cost $9$. The locally cheapest first edge does not lead to a globally cheapest path: the remaining cost after each decision matters.

### 2.2 Backward Recurrence (Cost-to-Go)

Let $d(v,T)$ be the minimum cost of any path from vertex $v$ to the destination $T$. Set the terminal state to $d(T,T)=0$. For any other vertex,

$$d(v,T)=\min_{(v,u)\in E}\bigl(w(v,u)+d(u,T)\bigr).$$

Compute from the destination backwards:

| Vertex | Recurrence | Minimum remaining cost |
| :--- | :--- | :---: |
| $T$ | $d(T,T)=0$ | $0$ |
| $D$ | $18+d(T,T)$ | $18$ |
| $E$ | $13+d(T,T)$ | $13$ |
| $F$ | $2+d(T,T)$ | $2$ |
| $A$ | $\min\{4+d(D,T),\;11+d(E,T)\}=\min\{22,24\}$ | $22$ |
| $B$ | $\min\{9+d(D,T),\;5+d(E,T),\;16+d(F,T)\}=\min\{27,18,18\}$ | $18$ |
| $C$ | $2+d(F,T)$ | $4$ |
| $S$ | $\min\{1+d(A,T),\;2+d(B,T),\;5+d(C,T)\}=\min\{23,20,9\}$ | **$9$** |

At $B$, both routes through $E$ and $F$ tie at cost $18$; either yields an optimal continuation from $B$. From $S$, the unique best first step is $C$, giving the path $S\to C\to F\to T$.

### 2.3 Forward Recurrence (Cost-to-Arrive)

Alternatively, let $g(S,v)$ be the minimum cost from source $S$ to vertex $v$. Set $g(S,S)=0$ and process vertices from the source forward:

$$g(S,v)=\min_{(u,v)\in E}\bigl(g(S,u)+w(u,v)\bigr).$$

| Vertex | Recurrence | Minimum cost from $S$ |
| :--- | :--- | :---: |
| $S$ | $0$ | $0$ |
| $A$ | $0+1$ | $1$ |
| $B$ | $0+2$ | $2$ |
| $C$ | $0+5$ | $5$ |
| $D$ | $\min\{1+4,2+9\}$ | $5$ |
| $E$ | $\min\{1+11,2+5\}$ | $7$ |
| $F$ | $\min\{2+16,5+2\}$ | $7$ |
| $T$ | $\min\{5+18,7+13,7+2\}$ | **$9$** |

> [!important] Terminology in the lecture
> The slides call the cost-to-go recurrence the **forward approach** and the cost-to-arrive recurrence the **backward approach**. The names can feel reversed: identify the actual recurrence and evaluation direction rather than relying on the label. A recurrence looking toward later states is evaluated backward from its terminal values; one looking toward earlier states is evaluated forward from its initial values.

---

## 3. Principle of Optimality and DP Workflow

> [!important] Principle of Optimality
> If a sequence of decisions is optimal, then the decisions remaining after any intermediate state must also be optimal for the subproblem starting at that state.

For shortest paths: if $i,i_1,i_2,\ldots,j$ is a shortest path from $i$ to $j$, then $i_1,i_2,\ldots,j$ must be a shortest path from $i_1$ to $j$. Otherwise, replacing that suffix with a cheaper path would make the original path cheaper, contradicting its optimality.

### 3.1 Four Steps for Solving a DP Problem

1. **Characterize the structure** of an optimal solution: identify the decisions and how subsolutions fit together.
2. **Define the value of an optimal solution recursively**: specify state variables, base cases, recurrence, and objective.
3. **Compute optimal values** using a top-down memoized or bottom-up tabulated approach.
4. **Construct an optimal solution** from the computed values, typically by storing the best choice for each state or recomputing the minimizing/maximizing choice.

A multistage graph is one way to visualize the states and transitions. DP applies more broadly than graph problems.

---

## 4. Dynamic Programming, Recursion, and Divide & Conquer

| Method | Typical decomposition | What happens to repeated subproblems? |
| :--- | :--- | :--- |
| **Plain recursion** | Solve a smaller instance (often size $n-1$) recursively | May solve the same instance repeatedly |
| **Divide & conquer** | Split into smaller parts (e.g. sizes $k$ and $n-k$) | Subproblems are typically distinct or mostly disjoint |
| **Dynamic programming** | Solve the set of smaller states needed by the recurrence | Store and reuse answers to overlapping subproblems |

These are useful patterns, not rigid definitions. DP can be implemented top-down with memoization or bottom-up with tabulation; a recursive-looking recurrence is compatible with either.

---

## 5. 0/1 Knapsack

There are $n$ items. Item $i$ has weight $W_i$ and profit (value) $P_i$. The knapsack has capacity $M$. Choose a subset with maximum total profit without exceeding capacity:

$$\text{maximize }\sum_{i=1}^{n}P_i x_i$$

$$\text{subject to }\sum_{i=1}^{n}W_i x_i\le M,\qquad x_i\in\{0,1\}\quad (1\le i\le n).$$

Here $x_i=1$ means item $i$ is included; $x_i=0$ means it is excluded. Each item may be selected at most once.

### 5.1 State and Recurrence

Let $f_i(Q)$ be the maximum profit using only items $1,2,\ldots,i$ with capacity $Q$. For $i\ge1$:

$$f_i(Q)=\begin{cases}
f_{i-1}(Q), & W_i>Q,\\
\max\bigl(f_{i-1}(Q),\;f_{i-1}(Q-W_i)+P_i\bigr), & W_i\le Q.
\end{cases}$$

The two alternatives are **exclude** item $i$ or **include** item $i$. The base cases are

$$f_0(Q)=0\quad\text{for all }Q\ge0,\qquad f_i(0)=0\quad\text{for all }i.$$

The optimal value is $f_n(M)$. Store which alternative wins to reconstruct the selected items. The lecture's graph formulation represents choices as paths; its example's best path selects $x_1=0,x_2=1,x_3=1$, for a total profit of $20+30=50$.

> [!warning] 0/1 vs. unbounded knapsack
> The recurrence uses $f_{i-1}$ in both alternatives. This ensures item $i$ cannot be reused. Using the current item row for the include term describes a different, unbounded variant.

---

## 6. Matrix-Chain Multiplication

Given matrices $A_1,A_2,\ldots,A_n$, where $A_i$ has dimensions $p_{i-1}\times p_i$, choose a fully parenthesized multiplication order minimizing the number of scalar multiplications. Matrix multiplication is associative, so every valid parenthesization produces the same result—but the costs may differ substantially.

Multiplying a $p_{i-1}\times p_i$ matrix by a $p_i\times p_{i+1}$ matrix costs

$$p_{i-1}p_i p_{i+1}$$

scalar multiplications and produces a $p_{i-1}\times p_{i+1}$ matrix.

### 6.1 Why Order Matters

For $A_1:3\times5$, $A_2:5\times4$, $A_3:4\times2$, and $A_4:2\times5$:

| Parenthesization | Cost calculation | Scalar multiplications |
| :--- | :--- | ---: |
| $((A_1A_2)A_3)A_4$ | $3\cdot5\cdot4+3\cdot4\cdot2+3\cdot2\cdot5$ | $114$ |
| $(A_1(A_2A_3))A_4$ | $5\cdot4\cdot2+3\cdot5\cdot2+3\cdot2\cdot5$ | **$100$** |
| $(A_1A_2)(A_3A_4)$ | $3\cdot5\cdot4+4\cdot2\cdot5+3\cdot4\cdot5$ | $160$ |

With four matrices there are five distinct full parenthesizations (the fourth Catalan number). Trying all parenthesizations grows rapidly, whereas DP reuses interval subproblems.

### 6.2 Optimal-Substructure Recurrence

Let $A_{i..j}=A_iA_{i+1}\cdots A_j$, and let $m(i,j)$ be the minimum scalar-multiplication cost for computing that product. A solution for $A_{i..j}$ must split at some $k$, where $i\le k<j$:

$$A_{i..j}=(A_{i..k})(A_{k+1..j}).$$

If either side were not optimally parenthesized, replacing it by a cheaper parenthesization would reduce the total cost. Thus:

$$m(i,j)=\begin{cases}
0, & i=j,\\
\displaystyle\min_{i\le k<j}\left[m(i,k)+m(k+1,j)+p_{i-1}p_kp_j\right], & i<j.
\end{cases}$$

The final term is the cost to multiply the two resulting matrices: $A_{i..k}$ has dimensions $p_{i-1}\times p_k$, and $A_{k+1..j}$ has dimensions $p_k\times p_j$.

### 6.3 Bottom-Up Table-Filling

1. Create a cost table $M$ (entries $m(i,j)$) and a split table $S$ (the best split index $k$).
2. Set every diagonal entry $m(i,i)=0$ (chains of length one need no multiplication).
3. Compute entries for chain lengths $2,3,\ldots,n$ in increasing order. For each interval $[i,j]$, try every split $k$ and record the minimum and its split.
4. The minimum cost is $m(1,n)$. Follow the stored splits in $S$ recursively to print an optimal parenthesization.

For the lecture example $A:30\times35$, $B:35\times15$, $C:15\times5$:

$$A(BC):\;35\cdot15\cdot5+30\cdot35\cdot5=2{,}625+5{,}250=7{,}875$$

$$ (AB)C:\;30\cdot35\cdot15+30\cdot15\cdot5=15{,}750+2{,}250=18{,}000$$

> [!note] Arithmetic correction to the slide
> The slide prints $A(BC)=7{,}585$. Applying its own dimensions and multiplication-cost rule gives **$7{,}875$**: $m(2,3)=35\cdot15\cdot5=2{,}625$, then $m(1,3)=2{,}625+30\cdot35\cdot5=7{,}875$. The optimal order is still $A(BC)$.

---

## 7. Quick Reference and Pitfalls

### 7.1 DP Checklist

| Design question | What to specify |
| :--- | :--- |
| What is a state? | The minimal information needed to describe a subproblem |
| What are the decisions? | All valid next choices from a state |
| What is the recurrence? | The best value over those choices and their successor states |
| What are the base cases? | Smallest/terminal states whose answers are immediate |
| In what order are states computed? | An order where every dependency is already available |
| How is a solution recovered? | Stored decisions/split indices, or choices recomputed from values |

### 7.2 Common Pitfalls

> [!warning] Check Before You Finish
> - **Greedy is not DP:** taking the locally best-looking edge or item need not minimize or maximize the complete solution.
> - **Make subproblems precise:** include every quantity that affects future choices (e.g. item index and remaining capacity in knapsack).
> - **Set base cases explicitly:** recurrence boundaries are a frequent source of off-by-one errors.
> - **Use the correct evaluation order:** dependencies must be computed before the state that uses them.
> - **Reconstruct choices:** optimal values alone do not always reveal the selected path, items, or parenthesization.
> - **Verify arithmetic and dimensions:** matrix products must have compatible inner dimensions, and scalar-cost terms must use the dimensions of the two resulting matrices.
> - **Distinguish value from witness:** a table of best costs/profits may need a companion choice table to recover an actual optimal solution.

### 7.3 Recurrences at a Glance

| Problem | State | Recurrence idea |
| :--- | :--- | :--- |
| Shortest path to destination | $d(v,T)$ | $\min_{(v,u)}\{w(v,u)+d(u,T)\}$ |
| 0/1 knapsack | $f_i(Q)$ | $\max\{\text{exclude }i,\text{ include }i\}$ |
| Matrix chain | $m(i,j)$ | $\min_k\{m(i,k)+m(k+1,j)+p_{i-1}p_kp_j\}$ |
