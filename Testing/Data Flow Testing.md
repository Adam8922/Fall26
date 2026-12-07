---
title: Data Flow Testing - Definitions, Uses, DU Pairs, and Coverage Criteria (Software Testing CSE337, White-Box Test Design Techniques)
aliases:
  - Data Flow Testing
  - DU Pairs and Def-Clear Paths
  - All-Defs, All-Uses, and All-DU-Paths
  - Data Flow Anomalies
  - White-Box Data Flow Coverage
tags:
  - software-testing
  - white-box-testing
  - data-flow-testing
  - def-use
  - du-pairs
  - data-flow-anomalies
  - all-defs
  - all-uses
  - all-du-paths
  - coverage-criteria
---

# Data Flow Testing

## Contents

- [[#1. Why Data Flow Testing|1. Why Data Flow Testing]]
- [[#2. Definitions and Uses of Variables|2. Definitions and Uses of Variables]]
- [[#3. Data-Flow Anomalies|3. Data-Flow Anomalies]]
- [[#4. Data Flow Graphs|4. Data Flow Graphs]]
- [[#5. DU Pairs and Def-Clear Paths|5. DU Pairs and Def-Clear Paths]]
- [[#6. The Data Flow Testing Process|6. The Data Flow Testing Process]]
- [[#7. Data Flow Coverage Criteria|7. Data Flow Coverage Criteria]]
- [[#8. Full Worked Example Across the Criteria|8. Full Worked Example Across the Criteria]]
- [[#9. Advantages and Limitations|9. Advantages and Limitations]]
- [[#10. AI in White-Box Testing|10. AI in White-Box Testing]]
- [[#11. Quick Reference and Pitfalls|11. Quick Reference and Pitfalls]]

> [!note] Notation and Conventions Used Throughout
> - Each numbered node in a control flow graph is treated as **one statement**. Branch edges are labelled $T$ (true) or $F$ (false).
> - $\langle 1,2,3 \rangle$ is a **path**, a sequence of nodes. $(d,u)$ is a **DU pair** for a named variable: defined at node $d$, used at node $u$.
> - $d_i(v)$ and $u_j(v)$ label the $i$-th definition and $j$-th use of variable $v$.
> - Inside one statement, the right-hand side is read **before** the left-hand side is written. In `A = A + 7` the use of `A` comes first and the redefinition of `A` second.
> - All examples are **loop-free**, so every DU pair has a finite number of paths.
> - Test cases are written $t_1, t_2, \dots$ in the first running example and $T_1, T_2, \dots$ in the second. They are unrelated.
> - "c-use" means computational use and "p-use" means predicate use (see [[#2.3 Uses and the Two Kinds of Use|2.3]]).

---

## 1. Why Data Flow Testing

### 1.1 The Gap Left by Control Flow Testing

Control flow testing asks which parts of a program run. Its criteria are **statement coverage**, **branch coverage**, and **path coverage**. None of them asks whether the data used along those paths was ever properly created.

Consider this fragment:

```c
int x;
if (x > 5)
    printf("Greater");
```

The variable `x` is declared but never given a value, so the condition reads something that was never assigned.

| Question | Answer | Reasoning |
| :--- | :--- | :--- |
| Does the program crash? | Not necessarily | It runs; the comparison simply reads whatever value `x` happens to hold. |
| Is it correct? | Maybe not | The outcome depends on an unassigned value, not on any meaningful input. |
| Can statement and branch coverage be satisfied? | Yes | Both statements are executable, and both outcomes of the condition can occur depending on what the memory holds. |
| Does path coverage reveal the fault? | No | Coverage records which routes executed, not whether each variable was defined before it was read. |

The fault is real, yet every control flow measure can look satisfactory. This is the gap that data flow testing closes.

> [!important] The Core Contrast
> **Control flow testing** tells us *which paths execute*.
> **Data flow testing** tells us *whether data is used correctly* along those paths.

### 1.2 What Data Flow Testing Is

**Data flow testing** is a white-box technique that follows how data objects are **defined**, **initialized**, and **used** throughout the execution of a program. It tracks:

- variable creation,
- variable usage,
- variable propagation (how a value travels from where it is set to where it is read),
- data dependencies between statements.

It is aimed at three kinds of problem: **uninitialized variables**, **unused variables**, and **incorrect data dependencies**.

| Aspect | Control flow testing | Data flow testing |
| :--- | :--- | :--- |
| Question | Which statements, branches, and paths run? | Is each variable defined before use, and does each value reach the places that need it? |
| Built on | Control flow graph (CFG) | CFG annotated with definition and use information (data flow graph, DFG) |
| Typical criteria | Statement, branch, path coverage | All-Defs, All-Uses, All-DU-Paths |
| Typical faults found | Missing or wrong logic along a route | Uninitialized, unused, or wrongly dependent data |

---

## 2. Definitions and Uses of Variables

### 2.1 The Variable Life Cycle

Data flow testing studies the events in a variable's life. A variable typically goes through the stages below, and may repeat the use and redefinition stages several times before its scope ends.

```mermaid
flowchart LR
    D1["Declaration"] --> D2["Definition"]
    D2 --> D3["Use"]
    D3 --> D4["Redefinition<br/>(optional)"]
    D4 --> D3
    D3 --> D5["End of scope"]
    D4 --> D5

    classDef a fill:transparent,stroke:#3498db,stroke-width:2px
    classDef b fill:transparent,stroke:#f39c12,stroke-width:2px
    classDef c fill:transparent,stroke:#2ecc71,stroke-width:2px
    classDef d fill:transparent,stroke:#9b59b6,stroke-width:2px
    class D1 a
    class D2,D4 b
    class D3 c
    class D5 d
```

| Stage | Meaning |
| :--- | :--- |
| **Declaration** | The name (and type) of the variable is introduced. No value is stored yet. |
| **Definition** | The variable receives a value. |
| **Use** | The stored value is read or referenced. |
| **Redefinition** (optional) | A new value replaces the old one. |
| **End of scope** | The variable stops existing. |

> [!warning] Declaration Is Not Definition
> `int x;` declares `x`, but `x` has no value until it is defined. Reading `x` after only a declaration is exactly the situation in [[#1.1 The Gap Left by Control Flow Testing|1.1]].

### 2.2 Definitions

A **definition** (DEF) occurs whenever a variable **gets a value**. There are three forms.

| Form | Example | Why it counts as a definition |
| :--- | :--- | :--- |
| Left side of an assignment | `x = 10` | The assignment stores a value in `x`. |
| Call-by-reference parameter | `scanf("%d", &x)` | Passing `&x` lets the routine store a value into `x`. |
| Input statement | `read(x)` | The input operation stores a value in `x`. |

```c
int x;              // declaration: no value yet
x = 10;             // definition
scanf("%d", &x);    // definition: x is passed by reference
x = x + 1;          // use of x on the right, then a new definition of x
```

Two points deserve emphasis:

- **Every assignment creates a new definition**, even if the variable already held a value. Each definition is a separate object for testing purposes.
- `x = x + 1` is **both a use and a definition**. The old value is read, then the new value is written.

### 2.3 Uses and the Two Kinds of Use

A **use** occurs when a variable's value is **read or referenced**. It can happen in three places:

- on the right-hand side of an assignment, such as `y = x + 17`,
- as a call-by-value parameter of a subroutine or function, such as `y = sqrt(x)`,
- in the predicate of a branch statement, such as `if (x > 0) { ... }`.

These split into two kinds according to what the value is used for.

| Kind | Name | The value is used in | Examples |
| :---: | :--- | :--- | :--- |
| **c-use** | Computational use | Calculations and expressions | `z = a * b;` `y = sqrt(x);` |
| **p-use** | Predicate use | Conditions and decisions | `if (x > 0)` `while (count < 10)` |

The first two syntactic places (assignment right side, call-by-value parameter) produce c-uses. The third (branch predicate) produces p-uses. Data flow testing revolves around definitions and uses, and the distinction between c-use and p-use matters later because some criteria treat them separately ([[#7.3 All-Uses|7.3]]).

### 2.4 Worked Exercise: Finding Definitions and Uses

Identify the definitions, c-uses, and p-uses in this program.

```text
1  read(x, y);
2  z = x + 2;
3  if (z < y)
4      w = x + 1;
5  else   y = y + 1;
6  print(x, y, w, z);
```

Work statement by statement. Ask: *which variables get a value here, and which are read here for a calculation or a decision?*

| Node | Statement | Definitions | c-uses | p-uses |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `read(x, y)` | $x, y$ | none | none |
| 2 | `z = x + 2` | $z$ | $x$ | none |
| 3 | `if (z < y)` | none | none | $z, y$ |
| 4 | `w = x + 1` | $w$ | $x$ | none |
| 5 | `y = y + 1` | $y$ | $y$ | none |
| 6 | `print(x, y, w, z)` | none | $x, y, w, z$ | none |

Notes on the table:

- Node 1 is an input statement, so both variables are defined there.
- Node 3 only tests values, so its uses are p-uses and it defines nothing.
- Node 5 both uses and redefines $y$, like `x = x + 1` earlier.
- Node 6 passes all four variables by value to `print`, so each is a c-use.

> [!tip] An Observation Beyond the Table
> Look at $w$. It is defined only at node 4, on the true branch of node 3. On the route $1 \to 2 \to 3 \to 5 \to 6$, node 6 reads $w$ although no definition of $w$ has occurred. That is a "use without definition" anomaly, introduced in the next section. Reading definitions and uses carefully is what exposes it.

---

## 3. Data-Flow Anomalies

A **data-flow anomaly** is a suspicious sequence of actions on a variable, such as using it before it has a value, or giving it a value that nothing ever reads. Anomalies indicate bugs and should be avoided in programs. Many serious software defects are, in fact, data-flow anomalies.

Some actions are described with the verb **kill**. To kill a variable is to destroy it so that its value can no longer be used, for example by releasing it or by leaving its scope.

| Code | Name | What goes wrong | Illustration (pseudo-code) |
| :---: | :--- | :--- | :--- |
| **UR** | First use (use without definition) | A value is read before any value was assigned. | `y = x + 1` when `x` was never assigned |
| **K** | First kill | A variable is destroyed without ever having been defined. | `kill(x)` as the first action on `x` |
| **DD** | Def-def | A variable is defined again before the earlier value was used. | `x = 1; x = 2;` |
| **DK** | Def-kill | A value is defined, then destroyed without being used. | `x = 1; kill(x);` |
| **KK** | Kill-kill | A variable that is already destroyed is destroyed again. | `kill(x); kill(x);` |
| **KU** | Kill-use | A variable is used after it was destroyed. | `kill(x); y = x;` |
| **D** | Def-last | A value is defined and never used before the end. | the last action on `x` is `x = 5` |

The illustrations are generic and only show the shape of each sequence.

> [!note] What Tools Can Already Catch
> Compilers detect several of these. Optimizing compilers can find some dead variables, and a compiler that forces a variable to be declared before it is used can detect anomalies such as UR and KU. The remaining anomalies, especially those that depend on which path is taken at run time, are the reason data flow testing exists.

> [!important] Why the Opening Example Is Not Caught by Coverage Criteria
> In `int x; if (x > 5) ...` there is **no definition of $x$ at all**, so no DU pair for $x$ exists, and the criteria in [[#7. Data Flow Coverage Criteria|section 7]] have nothing to require. The fault is a UR anomaly. It is found by examining the sequence of definitions and uses, which is the data-oriented view this whole technique rests on.

---

## 4. Data Flow Graphs

A **control flow graph (CFG)** has nodes for statements or blocks and edges for the flow of control. It is the basis of structural testing.

A **data flow graph (DFG)** tracks how data values flow during execution. It is the same CFG **annotated with DEF and USE information** at each node:

$$\text{DFG} = \text{CFG} + \text{data information}$$

A DFG enriches control flow with data behaviour: it keeps the routes of the CFG and adds who writes and reads each variable at each node.

Example program:

```text
1  read(x);
2  if (x > 0)
3      y = x + 1;
4  print(y);
```

```mermaid
flowchart TD
    N1["1: read(x)<br/>DEF(x)"] --> N2["2: if (x > 0)<br/>p-use(x)"]
    N2 -->|"T"| N3["3: y = x + 1<br/>c-use(x), DEF(y)"]
    N2 -->|"F"| N4["4: print(y)<br/>c-use(y)"]
    N3 --> N4

    classDef n fill:transparent,stroke:#3498db,stroke-width:2px
    class N1,N2,N3,N4 n
```

Each node carries its annotation: node 1 defines $x$; node 2 reads $x$ in a decision; node 3 reads $x$ for a calculation and defines $y$; node 4 reads $y$.

> [!warning] What the DFG Exposes at a Glance
> $\text{DEF}(y)$ sits only at node 3, on the true branch. The false branch goes $2 \to 4$ and reaches $\text{c-use}(y)$ with no definition of $y$ on the way (assuming $y$ has no earlier definition, as the listing shows). On that route, $y$ is read without having been defined. A purely control-flow view of the same graph shows nothing wrong.

---

## 5. DU Pairs and Def-Clear Paths

### 5.1 Def-Clear and Complete Paths

Two path properties are needed first.

| Property | Definition |
| :--- | :--- |
| **Definition-clear (def-clear) with respect to $v$** | The path contains **no redefinition of $v$**. |
| **Complete path** | The path starts at an **entry node** and ends at an **exit node**. |

When a def-clear path is used to connect a definition at node $d$ to a use at node $u$, the convention in every example here is:

- the start node $d$ is where $v$ is defined,
- none of the **intermediate** nodes redefines $v$,
- the end node $u$ **may** itself redefine $v$, because it reads the old value before storing the new one (as in `A = A + 7`).

The figure below shows a decision whose two branches differ in whether they touch $v$.

```mermaid
flowchart TD
    E["read(x, v);<br/>if (x > 0)"] --> L["x = v + 1;"]
    E --> R["v = v + 1;"]
    L --> M["..."]
    R --> M
    M --> X["return x + v"]

    classDef n fill:transparent,stroke:#3498db,stroke-width:2px
    class E,L,R,M,X n
```

| Path | Route | Def-clear for $v$? | Complete? |
| :---: | :--- | :---: | :---: |
| $p_1$ | From the entry node through `x = v + 1` (left branch), stopping before the exit | Yes, nothing on it redefines $v$ | No |
| $p_2$ | From the entry node through `v = v + 1` (right branch), stopping before the exit | No, `v = v + 1` redefines $v$ | No |
| $p_3$ | From the entry node all the way to `return x + v` | Depends on the branch taken | Yes |

$p_1$ and $p_2$ stop partway, so neither is complete; $p_3$ runs from entry to exit, so it is. Whether $p_3$ is also def-clear depends on which branch it passes through.

### 5.2 DU Pairs

A **definition-use (DU) pair** for a variable $v$ exists when:

- $v$ is **defined** at point $d$,
- $v$ is **used** at point $u$,
- there is a path from $d$ to $u$ with **no redefinition** of $v$ in between (a def-clear path).

> [!important] The Fundamental Unit
> DU pairs are the fundamental unit of data flow testing, and **redefinition breaks a DU relationship**.

Worked example:

```text
1  x = 5;
2  y = x + 1;
3  x = 10;
4  print(x);
```

The definitions of $x$ are at nodes 1 and 3. The uses of $x$ are at nodes 2 and 4. Check each combination of a definition with a later use:

| Candidate | Valid DU pair? | Reason |
| :---: | :---: | :--- |
| $(1,2)$ | Yes | $x$ is defined at 1 and read at 2 with nothing in between. |
| $(1,4)$ | **No** | Node 3 redefines $x$ between them, so the value from node 1 never reaches node 4. |
| $(3,4)$ | Yes | $x$ is defined at 3 and read at 4 with nothing in between. |

DU pairs matter because they:

- represent the **correct data flow paths** of a program,
- help design **effective test cases**, since each pair is a concrete target,
- reveal **hidden data dependencies**.

### 5.3 DU Pairs Versus DU Paths

A DU pair names a relationship. A **DU path** (du-path) is a specific def-clear path that realises that relationship. For variable $v$, definition at $d$, and use at $u$:

$$\text{du-paths}(v,d,u) = \{\, \langle d, n_1, \dots, n_k, u \rangle \;:\; \text{no } n_i \text{ defines } v \,\}$$

So $(d,u)$ is a DU pair exactly when this set is non-empty.

> [!tip] Pair Versus Path
> A DU pair identifies the relationship. A DU path identifies **how that relationship is exercised**. One pair can have several du-paths when branches lie between $d$ and $u$, and this difference separates All-Uses from All-DU-Paths in [[#7. Data Flow Coverage Criteria|section 7]].

> [!example]- Extra Practice - DU Pairs of the Section 2.4 Exercise (derived here)
> Using the definitions and uses from [[#2.4 Worked Exercise Finding Definitions and Uses|2.4]]. A path is def-clear for a variable only if no intermediate node redefines it. Node 5 redefines $y$.
>
> | Variable | DU pair | Def-clear paths |
> | :---: | :---: | :--- |
> | $x$ | $(1,2)$ | $\langle 1,2 \rangle$ |
> | $x$ | $(1,4)$ | $\langle 1,2,3,4 \rangle$ |
> | $x$ | $(1,6)$ | $\langle 1,2,3,4,6 \rangle$, $\langle 1,2,3,5,6 \rangle$ |
> | $y$ | $(1,3)$ | $\langle 1,2,3 \rangle$ |
> | $y$ | $(1,5)$ | $\langle 1,2,3,5 \rangle$ |
> | $y$ | $(1,6)$ | $\langle 1,2,3,4,6 \rangle$ only |
> | $y$ | $(5,6)$ | $\langle 5,6 \rangle$ |
> | $z$ | $(2,3)$ | $\langle 2,3 \rangle$ |
> | $z$ | $(2,6)$ | $\langle 2,3,4,6 \rangle$, $\langle 2,3,5,6 \rangle$ |
> | $w$ | $(4,6)$ | $\langle 4,6 \rangle$ |
>
> For $y$ and $(1,6)$, the route through node 5 is **not** def-clear, because node 5 redefines $y$. Only the route through node 4 connects the first definition to the use at node 6. Also note that $w$ has only one DU pair, and it is reachable only through node 4.

---

## 6. The Data Flow Testing Process

Data flow testing follows a structured five-step process.

```mermaid
flowchart LR
    S1["1. Identify DEF and USE<br/>for each variable"] --> S2["2. Build the<br/>data flow graph"]
    S2 --> S3["3. Identify DU pairs<br/>for each variable"]
    S3 --> S4["4. Apply a<br/>coverage criterion"]
    S4 --> S5["5. Create<br/>test cases"]

    style S1 fill:transparent,stroke:#3498db,stroke-width:2px
    style S2 fill:transparent,stroke:#f39c12,stroke-width:2px
    style S3 fill:transparent,stroke:#7f8c8d,stroke-width:2px
    style S4 fill:transparent,stroke:#2ecc71,stroke-width:2px
    style S5 fill:transparent,stroke:#9b59b6,stroke-width:2px
```

| Step | Activity | What you produce |
| :---: | :--- | :--- |
| 1 | For every variable, list each definition and each use, marking each use as c-use or p-use | Definition and use tables |
| 2 | Annotate the CFG with that information | The DFG |
| 3 | For every variable, find the def-clear paths from each definition to each later use | A DU pair table, with du-paths |
| 4 | Choose a criterion (All-Defs, All-Uses, All-DU-Paths) to decide which pairs or paths must be covered | The list of required targets |
| 5 | Pick input values so that execution follows the required paths, and check coverage | Test cases and a coverage matrix |

Step 5 needs concrete inputs. To drive execution along a chosen path, choose values that make each decision on that path take the right outcome, as the worked examples in [[#7. Data Flow Coverage Criteria|section 7]] and [[#8. Full Worked Example Across the Criteria|section 8]] show.

---

## 7. Data Flow Coverage Criteria

### 7.1 Overview and Strength

There are three principal criteria. They are ordered by strength, and a stronger criterion demands more testing effort.

| Criterion | Requirement | Strength |
| :--- | :--- | :---: |
| **All-Defs** | Every definition reaches **at least one** use | Weakest |
| **All-Uses** | Every definition reaches **every** use it can reach | Middle |
| **All-DU-Paths** | Every definition reaches every use through **every** possible du-path | Strongest |

In formal terms, let $\text{DU}(v)$ be the set of DU pairs of variable $v$. A test set satisfies, for every variable $v$:

| Criterion | Condition |
| :--- | :--- |
| All-Defs | For every definition node $d$ of $v$, some pair $(d,u) \in \text{DU}(v)$ has at least one of its du-paths executed. |
| All-Uses | For every pair $(d,u) \in \text{DU}(v)$, at least one du-path of that pair is executed. |
| All-DU-Paths | For every pair $(d,u) \in \text{DU}(v)$, **every** du-path of that pair is executed. |

A du-path counts as *executed* when it appears as a consecutive stretch inside the path of some test case.

### 7.2 All-Defs

**All-Defs**: for every variable $v$, at least one def-clear path from **every** definition of $v$ to **at least one** use of $v$ must be covered. The idea is simple: *every assigned value should eventually be used.*

The running program for this and the next two subsections:

```text
1  input(A, B)
2  if (B > 1) {
3      A = A + 7 }
4  if (A > 10) {
5      B = A + B }
6  output(A, B)
```

```mermaid
flowchart TD
    N1["1: input(A, B)"] --> N2["2: if (B > 1)"]
    N2 -->|"T"| N3["3: A = A + 7"]
    N2 -->|"F"| N4["4: if (A > 10)"]
    N3 --> N4
    N4 -->|"T"| N5["5: B = A + B"]
    N4 -->|"F"| N6["6: output(A, B)"]
    N5 --> N6

    classDef n fill:transparent,stroke:#3498db,stroke-width:2px
    class N1,N2,N3,N4,N5,N6 n
```

Definitions and uses (step 1 of the process):

| Variable | Definitions | c-uses | p-uses |
| :---: | :--- | :--- | :--- |
| $A$ | $d_1(A)$ at node 1 (input), $d_2(A)$ at node 3 (redefinition) | $u_1(A)$ at 3 (right side of `A + 7`), $u_3(A)$ at 5, $u_4(A)$ at 6 | $u_2(A)$ at 4 |
| $B$ | $d_1(B)$ at node 1 (input), $d_2(B)$ at node 5 (redefinition) | $u_2(B)$ at 5, $u_3(B)$ at 6 | $u_1(B)$ at 2 |

**Test path $t_1 = \langle 1,2,3,4,5,6 \rangle$.** This path takes both true branches. For All-Defs, check that each of the four definitions reaches some use along a def-clear stretch of $t_1$:

| Definition | Node | A use it reaches on $t_1$ | Def-clear stretch |
| :---: | :---: | :--- | :---: |
| $d_1(A)$ | 1 | c-use at 3 | $\langle 1,2,3 \rangle$ |
| $d_2(A)$ | 3 | p-use at 4 (and c-uses at 5, 6) | $\langle 3,4 \rangle$ |
| $d_1(B)$ | 1 | p-use at 2 (and c-use at 5) | $\langle 1,2 \rangle$ |
| $d_2(B)$ | 5 | c-use at 6 | $\langle 5,6 \rangle$ |

The stretch for $d_1(A)$ ends at node 3, where `A` is read and then redefined; the read happens first, so the stretch is still def-clear. Every definition reaches at least one use, so **$t_1$ alone achieves All-Defs**.

> [!note] Naming Pairs and Paths
> A pair such as $(1,3)$ is named by its endpoints, while the path includes every node passed through, here $\langle 1,2,3 \rangle$. Node 2 lies between them even though the pair mentions only 1 and 3.

All-Defs is the weakest of the three. A definition counts as exercised after reaching just *one* use, so other uses of the same definition, and other routes to it, can stay completely untested.

### 7.3 All-Uses

**All-Uses**: for every variable $v$, at least one def-clear path from **every** definition of $v$ to **every** use of $v$ must be covered. Every meaningful use of a variable should be exercised.

All-Uses is split by the *kind* of use into four variants:

| Variant | Requirement |
| :--- | :--- |
| **All-C-Uses** | At least one def-clear path from every definition of $v$ to every **c-use** of $v$. |
| **All-P-Uses** | At least one def-clear path from every definition of $v$ to every **p-use** of $v$. |
| **All-C-Uses / Some-P-Uses** | Every c-use as above. If $v$ has **no c-use**, at least one def-clear path to a p-use of $v$. |
| **All-P-Uses / Some-C-Uses** | Every p-use as above. If $v$ has **no p-use**, at least one def-clear path to a c-use of $v$. |

For the running program, the DU pairs split by use type as follows. (The pairs themselves are derived in the next step.)

| Variable | Pairs ending at a c-use | Pairs ending at a p-use |
| :---: | :--- | :--- |
| $A$ | $(1,3), (1,5), (1,6), (3,5), (3,6)$ | $(1,4), (3,4)$ |
| $B$ | $(1,5), (1,6), (5,6)$ | $(1,2)$ |

#### Worked example

**Question.** Do the three test cases below, which execute the paths shown, provide All-Uses coverage?

- $t_1 = \langle 1,2,3,4,5,6 \rangle$
- $t_2 = \langle 1,2,4,5,6 \rangle$
- $t_3 = \langle 1,2,3,4,6 \rangle$

**Step 1 - DU pairs and their def-clear paths.** For each definition, find every later use that can be reached without a redefinition in between.

| Variable | DU pair | Def-clear paths |
| :---: | :---: | :--- |
| $A$ | $(1,3)$ | $\langle 1,2,3 \rangle$ |
| $A$ | $(1,4)$ | $\langle 1,2,4 \rangle$ |
| $A$ | $(1,5)$ | $\langle 1,2,4,5 \rangle$ |
| $A$ | $(1,6)$ | $\langle 1,2,4,6 \rangle$, $\langle 1,2,4,5,6 \rangle$ |
| $A$ | $(3,4)$ | $\langle 3,4 \rangle$ |
| $A$ | $(3,5)$ | $\langle 3,4,5 \rangle$ |
| $A$ | $(3,6)$ | $\langle 3,4,6 \rangle$, $\langle 3,4,5,6 \rangle$ |
| $B$ | $(1,2)$ | $\langle 1,2 \rangle$ |
| $B$ | $(1,5)$ | $\langle 1,2,3,4,5 \rangle$, $\langle 1,2,4,5 \rangle$ |
| $B$ | $(1,6)$ | $\langle 1,2,4,6 \rangle$, $\langle 1,2,3,4,6 \rangle$ |
| $B$ | $(5,6)$ | $\langle 5,6 \rangle$ |

Why some routes are absent: for $A$ and $(1,4)$, the route $\langle 1,2,3,4 \rangle$ passes through node 3, which redefines $A$, so it is **not** def-clear. Likewise for $B$ and $(1,6)$, the route through node 5 redefines $B$, so $\langle 1,2,4,5,6 \rangle$ is not def-clear for $B$ (it **is** def-clear for $A$, because node 5 does not touch $A$).

**Step 2 - What each test covers.** Look for each def-clear path as a consecutive stretch of a test path.

| Test | Covers for $A$ | Covers for $B$ |
| :---: | :--- | :--- |
| $t_1$ | $(1,3)$, $(3,4)$, $(3,5)$, $(3,6)$ via $\langle 3,4,5,6 \rangle$ | $(1,2)$, $(1,5)$ via $\langle 1,2,3,4,5 \rangle$, $(5,6)$ |
| $t_2$ | $(1,4)$, $(1,5)$, $(1,6)$ via $\langle 1,2,4,5,6 \rangle$ | $(1,2)$, $(1,5)$ via $\langle 1,2,4,5 \rangle$, $(5,6)$ |
| $t_3$ | $(1,3)$, $(3,4)$, $(3,6)$ via $\langle 3,4,6 \rangle$ | $(1,2)$, $(1,6)$ via $\langle 1,2,3,4,6 \rangle$ |

**Step 3 - Coverage matrix.** Each cell shows which tests execute each path. A pair is satisfied when at least one of its paths is executed.

| Variable | Pair | Path (executed by) | Pair covered? |
| :---: | :---: | :--- | :---: |
| $A$ | $(1,3)$ | $\langle 1,2,3 \rangle$ ($t_1, t_3$) | Yes |
| $A$ | $(1,4)$ | $\langle 1,2,4 \rangle$ ($t_2$) | Yes |
| $A$ | $(1,5)$ | $\langle 1,2,4,5 \rangle$ ($t_2$) | Yes |
| $A$ | $(1,6)$ | $\langle 1,2,4,5,6 \rangle$ ($t_2$)<br>$\langle 1,2,4,6 \rangle$ (none) | **Yes**, through $t_2$ |
| $A$ | $(3,4)$ | $\langle 3,4 \rangle$ ($t_1, t_3$) | Yes |
| $A$ | $(3,5)$ | $\langle 3,4,5 \rangle$ ($t_1$) | Yes |
| $A$ | $(3,6)$ | $\langle 3,4,5,6 \rangle$ ($t_1$)<br>$\langle 3,4,6 \rangle$ ($t_3$) | Yes |
| $B$ | $(1,2)$ | $\langle 1,2 \rangle$ ($t_1, t_2, t_3$) | Yes |
| $B$ | $(1,5)$ | $\langle 1,2,3,4,5 \rangle$ ($t_1$)<br>$\langle 1,2,4,5 \rangle$ ($t_2$) | Yes |
| $B$ | $(1,6)$ | $\langle 1,2,3,4,6 \rangle$ ($t_3$)<br>$\langle 1,2,4,6 \rangle$ (none) | **Yes**, through $t_3$ |
| $B$ | $(5,6)$ | $\langle 5,6 \rangle$ ($t_1, t_2$) | Yes |

**Conclusion.** Every DU pair of $A$ and $B$ has at least one def-clear path executed, so $t_1, t_2, t_3$ **achieve All-Uses coverage**.

> [!warning] A Trap in This Example
> It is easy to scan the matrix, notice that $\langle 1,2,4,6 \rangle$ is executed by nothing, and conclude that the pair $(1,6)$ of $A$ is uncovered. That is wrong for All-Uses. The pair $(1,6)$ of $A$ has **two** def-clear paths, and $t_2 = \langle 1,2,4,5,6 \rangle$ **is** the second one: $A$ is defined at node 1 and untouched by nodes 2, 4, and 5, so it reaches the output at node 6. The same reasoning is what makes the pair $(1,6)$ of $B$ covered by $t_3$. If another source reports that All-Uses fails here, re-check the pair $(1,6)$ of $A$ against $t_2$.

A pair needs only **one** executed path to count for All-Uses. The path $\langle 1,2,4,6 \rangle$ does still matter, but for a stronger criterion; see [[#7.4 All-DU-Paths|7.4]].

Concrete inputs for these paths (one possible choice, derived here):

| Test | Path | Input $(A, B)$ | Check | Output $(A, B)$ |
| :---: | :--- | :---: | :--- | :---: |
| $t_1$ | $\langle 1,2,3,4,5,6 \rangle$ | $(5, 2)$ | $B>1$, $A$ becomes $12$, $12>10$, $B = 12+2 = 14$ | $(12, 14)$ |
| $t_2$ | $\langle 1,2,4,5,6 \rangle$ | $(20, 0)$ | $B \le 1$, $20>10$, $B = 20+0 = 20$ | $(20, 20)$ |
| $t_3$ | $\langle 1,2,3,4,6 \rangle$ | $(0, 2)$ | $B>1$, $A$ becomes $7$, $7 \le 10$ | $(7, 2)$ |

#### Interactive DU-Pair Coverage Checker

Enter a loop-free CFG, its definitions and uses, and the paths executed by your tests. The checker lists each DU pair and its def-clear paths, marks covered paths, and evaluates All-Defs, All-Uses, and All-DU-Paths. Its preset reproduces the running $A$ and $B$ example above.

```dataviewjs
const p = "Assets/Simulators/du-pair-coverage-checker.html";
let html = await app.vault.adapter.read(p);
const simCss = await app.vault.adapter.read("Assets/Simulators/simulators.css");
html = html.replace("<link rel=\"stylesheet\" href=\"simulators.css\">", `<style>${simCss}</style>`);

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
  if (doc?.body) new ResizeObserver(resize).observe(doc.body);
});

f.srcdoc = html;
```

### 7.4 All-DU-Paths

**All-DU-Paths**: for every variable $v$, **every** du-path from **every** definition of $v$ to **every** use of $v$ must be covered. It is the strongest data flow criterion.

Why is it more powerful? Because it tests:

- data **creation**,
- data **propagation**,
- **alternative execution paths** between a definition and a use,
- **hidden data dependencies** that only appear on some routes.

#### A diamond

Take a graph with a definition at node 1, two routes to node 4 ($p_1$ through node 2 and $p_2$ through node 3), and a c-use of the variable at node 4. Node 1 is the only definition node and node 4 the only use node.

- $p_1$ alone satisfies All-Defs and All-Uses, since the single pair $(1,4)$ is reached.
- $p_1$ alone does **not** satisfy All-DU-Paths, because the du-path through node 3 is untested.
- $p_1$ and $p_2$ **together** satisfy All-DU-Paths.

#### A larger example

```mermaid
flowchart TD
    N1["1: x = 42"] --> N2["2"]
    N1 --> N3["3"]
    N2 --> N4["4"]
    N3 --> N4
    N4 --> N5["5: z = x * 2"]
    N4 --> N6["6: z = x - 5"]
    N5 --> N7(["7: exit"])
    N6 --> N7

    classDef n fill:transparent,stroke:#3498db,stroke-width:2px
    classDef e fill:transparent,stroke:#9b59b6,stroke-width:2px
    class N1,N2,N3,N4,N5,N6 n
    class N7 e
```

The variable $x$ is defined at node 1 and used at nodes 5 and 6 (both c-uses). So there are two DU pairs, $(1,5)$ and $(1,6)$. Each has two du-paths, one through node 2 and one through node 3.

| Criterion for $x$ | What must be covered | Test paths |
| :--- | :--- | :--- |
| All-Defs | One use of the single definition | $[1,2,4,6,7]$ |
| All-Uses | Both pairs, $(1,5)$ and $(1,6)$ | $[1,2,4,5,7]$ and $[1,2,4,6,7]$ |
| All-DU-Paths | All four du-paths | $[1,2,4,5,7]$, $[1,3,4,5,7]$, $[1,2,4,6,7]$, $[1,3,4,6,7]$ |

The count of du-paths here is $2 + 2 = 4$, and four complete paths are needed because each complete path exercises only one of them (it ends at either node 5 or node 6, not both).

#### The running program against All-DU-Paths

The three tests $t_1, t_2, t_3$ from [[#7.3 All-Uses|7.3]] satisfy All-Uses. Do they satisfy All-DU-Paths? Check every du-path in the table of 7.3 that was marked "none":

| Variable | Pair | Uncovered du-path |
| :---: | :---: | :---: |
| $A$ | $(1,6)$ | $\langle 1,2,4,6 \rangle$ |
| $B$ | $(1,6)$ | $\langle 1,2,4,6 \rangle$ |

Both missing du-paths are the **same route** through the graph: node 2 false, node 4 false. So $t_1, t_2, t_3$ do **not** achieve All-DU-Paths. One further test that follows $\langle 1,2,4,6 \rangle$ closes the gap.

| Test | Path | Input $(A, B)$ | Check | Output $(A, B)$ |
| :---: | :--- | :---: | :--- | :---: |
| $t_4$ | $\langle 1,2,4,6 \rangle$ | $(0, 0)$ | $B \le 1$, $0 \le 10$ | $(0, 0)$ |

With $t_1, t_2, t_3, t_4$, every du-path of every pair is executed, so All-DU-Paths is achieved. This is the practical meaning of "stronger": the same suite that satisfies All-Uses can still leave a route between a definition and a use untested.

### 7.5 The Subsumption Hierarchy

Criteria can be arranged so that an arrow from criterion $X$ to criterion $Y$ means **$X$ subsumes $Y$**: any test set that satisfies $X$ also satisfies $Y$, so $X$ is stronger.

```mermaid
flowchart TD
    PC["Path coverage"] --> ADU["All-DU-Paths"]
    ADU --> AU["All-Uses"]
    AU --> APS["All-P-Uses / Some-C-Uses"]
    AU --> ACS["All-C-Uses / Some-P-Uses"]
    APS --> AP["All-P-Uses"]
    APS --> AD["All-Defs"]
    ACS --> AD
    ACS --> AC["All-C-Uses"]

    classDef top fill:transparent,stroke:#9b59b6,stroke-width:2px
    classDef mid fill:transparent,stroke:#3498db,stroke-width:2px
    classDef low fill:transparent,stroke:#2ecc71,stroke-width:2px
    class PC,ADU top
    class AU,APS,ACS mid
    class AP,AD,AC low
```

Reading the hierarchy:

- Path coverage is at the top, then All-DU-Paths, then All-Uses.
- All-Uses subsumes both mixed variants, and each mixed variant subsumes All-Defs and its own pure variant (All-P-Uses or All-C-Uses).
- All-Defs, All-P-Uses, and All-C-Uses are at the bottom.

> [!tip] Choosing a Criterion
> The strength order and the effort order are the same, so selecting a criterion is a trade-off. All-Defs is the cheapest and weakest: it confirms that every assigned value is used somewhere. All-Uses checks every definition-to-use relationship once. All-DU-Paths also checks each way a relationship can arise, at the cost of many more tests ([[#9. Advantages and Limitations|section 9]]). Subsumption says only which criterion implies which, not how many tests each will need.

---

## 8. Full Worked Example Across the Criteria

One program, taken through all seven steps and all three criteria.

```text
1  read(x);
2  if (x > 0)
3      y = x + 1;
4  else   y = 1;
5  z = y * 2;
6  if (z > 10)
7      print(z);
8  else   print(y);
```

**Step 1 - Build the CFG.**

```mermaid
flowchart TD
    N1["1: read(x)"] --> N2["2: if (x > 0)"]
    N2 -->|"T"| N3["3: y = x + 1"]
    N2 -->|"F"| N4["4: y = 1"]
    N3 --> N5["5: z = y * 2"]
    N4 --> N5
    N5 --> N6["6: if (z > 10)"]
    N6 -->|"T"| N7["7: print(z)"]
    N6 -->|"F"| N8["8: print(y)"]

    classDef n fill:transparent,stroke:#3498db,stroke-width:2px
    class N1,N2,N3,N4,N5,N6,N7,N8 n
```

**Steps 2 and 3 - Definitions and uses.**

| Variable | Definitions | Uses |
| :---: | :--- | :--- |
| $x$ | $d_1(x)$ at 1 | $u_1(x)$ at 2 (p-use), $u_2(x)$ at 3 (c-use) |
| $y$ | $d_1(y)$ at 3, $d_2(y)$ at 4 | $u_1(y)$ at 5 (c-use), $u_2(y)$ at 8 (c-use) |
| $z$ | $d_1(z)$ at 5 | $u_1(z)$ at 6 (p-use), $u_2(z)$ at 7 (c-use) |

**Step 4 - DU pairs and their du-paths.** Each pair here has exactly **one** du-path. Branch outcomes follow from the node sequence: for instance $\langle 3,5,6,8 \rangle$ ends with the false branch of node 6, because node 8 is that branch's target.

| Variable | DU pair | Du-path |
| :---: | :---: | :--- |
| $x$ | $(1,2)$ | $\langle 1,2 \rangle$ |
| $x$ | $(1,3)$ | $\langle 1,2,3 \rangle$ |
| $y$ | $(3,5)$ | $\langle 3,5 \rangle$ |
| $y$ | $(3,8)$ | $\langle 3,5,6,8 \rangle$ |
| $y$ | $(4,5)$ | $\langle 4,5 \rangle$ |
| $y$ | $(4,8)$ | $\langle 4,5,6,8 \rangle$ |
| $z$ | $(5,6)$ | $\langle 5,6 \rangle$ |
| $z$ | $(5,7)$ | $\langle 5,6,7 \rangle$ |

There is no pair $(3,7)$ or $(4,7)$, because node 7 prints $z$, not $y$.

**Step 5 - Test cases.**

| Test | Input $x$ | Computation | Path executed |
| :---: | :---: | :--- | :--- |
| $T_1$ | $10$ | $x > 0$ true; $y = 11$; $z = 22 > 10$ true; prints $22$ | $\langle 1,2,3,5,6,7 \rangle$ |
| $T_2$ | $1$ | $x > 0$ true; $y = 2$; $z = 4 \le 10$; prints $2$ | $\langle 1,2,3,5,6,8 \rangle$ |
| $T_3$ | $-2$ | $x > 0$ false; $y = 1$; $z = 2 \le 10$; prints $1$ | $\langle 1,2,4,5,6,8 \rangle$ |

**Step 6 - Coverage matrix.**

| Pair | Du-path | $T_1$ | $T_2$ | $T_3$ |
| :---: | :--- | :---: | :---: | :---: |
| $(1,2)$ | $\langle 1,2 \rangle$ | Yes | Yes | Yes |
| $(1,3)$ | $\langle 1,2,3 \rangle$ | Yes | Yes | - |
| $(3,5)$ | $\langle 3,5 \rangle$ | Yes | Yes | - |
| $(3,8)$ | $\langle 3,5,6,8 \rangle$ | - | Yes | - |
| $(4,5)$ | $\langle 4,5 \rangle$ | - | - | Yes |
| $(4,8)$ | $\langle 4,5,6,8 \rangle$ | - | - | Yes |
| $(5,6)$ | $\langle 5,6 \rangle$ | Yes | Yes | Yes |
| $(5,7)$ | $\langle 5,6,7 \rangle$ | Yes | - | - |

**Step 7 - Criteria results.**

*All-Defs.* The four definitions are $\text{DEF}(x)=1$, $\text{DEF}(y)=3$, $\text{DEF}(y)=4$, $\text{DEF}(z)=5$. Each needs one use reached. The definition at node 3 is exercised only by $T_1$ or $T_2$, and the definition at node 4 only by $T_3$. So All-Defs is covered by **$T_1 + T_3$** or **$T_2 + T_3$**, two tests at minimum.

*All-Uses.* All eight pairs must be covered. Three of them force all three tests:

- $(5,7)$ is covered only by $T_1$, because only $T_1$ makes $z > 10$.
- $(3,8)$ is covered only by $T_2$, the one test that goes through node 3 and then to node 8.
- $(4,5)$ and $(4,8)$ are covered only by $T_3$, the only test through node 4.

So All-Uses is covered by **$T_1 + T_2 + T_3$**.

*All-DU-Paths.* The required du-paths are the eight listed in step 4. Because every pair has only one du-path here, the requirement is the same eight items, and again **$T_1 + T_2 + T_3$** covers them. In this particular program All-Uses and All-DU-Paths demand the same tests, which is not true in general; the running program of [[#7. Data Flow Coverage Criteria|section 7]] shows the difference.

---

## 9. Advantages and Limitations

| | Point | Detail |
| :--- | :--- | :--- |
| **Advantage** | Detects indirect defects | Uninitialized variables, dead assignments, and data dependency issues that control flow measures can miss. |
| **Advantage** | Improves reliability | Verifies that variables are used correctly, not only that code runs. |
| **Advantage** | Complements control flow testing | Focuses on how data moves and adds deeper coverage on top of structural criteria. |
| **Limitation** | Path explosion | The number of du-paths grows quickly. |
| **Limitation** | Manual effort | Finding definitions, uses, and pairs by hand is time-consuming without tools. |
| **Limitation** | Complexity | The analysis must be done in detail. |

> [!example]- Why du-paths Grow So Quickly (illustration)
> In the larger example of [[#7.4 All-DU-Paths|7.4]], each two-way decision that sits between a definition and a use, and does not redefine the variable, offers two routes. If $k$ such decisions follow one another before the use, a single DU pair has
>
> $$2^k$$
>
> du-paths. The example above has $k=1$ for each pair and so $2$ du-paths each. With $k=10$ there would be $1024$ for a single pair, which is why All-DU-Paths is applied selectively.

Return to the fragment from the start: `int x; if (x > 5) ...`. Control flow criteria reported nothing wrong. A data-oriented view, which lists definitions and uses per variable, shows at once that the p-use of $x$ has no definition behind it.

---

## 10. AI in White-Box Testing

AI tools can speed up several white-box activities. Each area below ties back to the data flow ideas of this note.

| Area | What AI can do | Connection to data flow testing |
| :--- | :--- | :--- |
| **Code understanding** | Analyze source structure, identify complex logic and risky areas, explain behaviour | Helps locate the variables and branches where definitions and uses are intricate. |
| **Test case generation** | Generate unit tests, suggest boundary and edge cases, improve statement and branch coverage | Provides candidate inputs for the test-creation step of the process. |
| **Coverage analysis** | Detect untested code paths, recommend additional tests, highlight dead or unreachable code | Corresponds to finding uncovered pairs or du-paths in a coverage matrix. |
| **Static analysis** | Detect coding defects and vulnerabilities, find uninitialized variables and data-flow anomalies, identify code smells | Directly addresses the anomalies in [[#3. Data-Flow Anomalies|section 3]]. |
| **Refactoring and test maintenance** | Generate mocks and stubs, update tests after code changes, improve test suite readability | Keeps tests aligned with the code as definitions and uses move. |

> [!important] AI Accelerates, It Does Not Replace
> AI does not replace white-box testing. It speeds up white-box activities, while engineers provide the validation and judgment.

> [!tip] Checking AI-Generated Tests
> One practical way to apply that judgment is to run generated tests against a DU pair coverage matrix like the ones in [[#7.3 All-Uses|7.3]] and [[#8. Full Worked Example Across the Criteria|8]]. Passing tests do not show that every definition-to-use relationship has been exercised.

---

## 11. Quick Reference and Pitfalls

### 11.1 Key Definitions

| Term | Meaning |
| :--- | :--- |
| **Definition (DEF)** | A statement that gives a variable a value: assignment left side, call-by-reference parameter, or input statement. |
| **Use** | A read of a variable's value. |
| **c-use** | A use in a calculation: assignment right side or call-by-value parameter. |
| **p-use** | A use in a predicate, such as an `if` or `while` condition. |
| **Def-clear path for $v$** | A path with no redefinition of $v$ on it. |
| **Complete path** | A path from an entry node to an exit node. |
| **DU pair $(d,u)$** | A definition at $d$ and a use at $u$ joined by a def-clear path. |
| **DU path** | A specific def-clear path realising a DU pair. |
| **DFG** | A CFG annotated with DEF and USE information. |

### 11.2 Criteria at a Glance

| Criterion | Requirement | Relative strength |
| :--- | :--- | :---: |
| All-Defs | Each definition reaches at least one use | Weakest |
| All-C-Uses, All-P-Uses | Each definition reaches every c-use, or every p-use | Weak to middle |
| All-C-Uses / Some-P-Uses, All-P-Uses / Some-C-Uses | The pure variant, with the other kind of use as a fallback | Middle |
| All-Uses | Each definition reaches every use, by at least one path | Middle to strong |
| All-DU-Paths | Each definition reaches every use, by every du-path | Strongest |

### 11.3 Results of the Worked Examples

| Program | Tests | All-Defs | All-Uses | All-DU-Paths |
| :--- | :--- | :---: | :---: | :---: |
| A and B program | $t_1$ alone | Achieved | Not achieved | Not achieved |
| A and B program | $t_1, t_2, t_3$ | Achieved | Achieved | Not achieved (missing $\langle 1,2,4,6 \rangle$) |
| A and B program | $t_1, t_2, t_3, t_4$ | Achieved | Achieved | Achieved |
| Program of section 8 | $T_1, T_2, T_3$ | Achieved | Achieved | Achieved |
| Program of section 8 | $T_1, T_3$ or $T_2, T_3$ | Achieved | Not achieved | Not achieved |

### 11.4 Key Pitfalls

> [!warning] Watch Out For
> - **Declaration is not definition.** `int x;` gives no value.
> - **`x = x + 1` is both a use and a definition.** The use is read first.
> - **Redefinition breaks a pair.** In the `x = 5 ... x = 10 ... print(x)` example, $(1,4)$ is not a DU pair.
> - **The end node may redefine.** A path to a use at `A = A + 7` is still def-clear, since the read precedes the write.
> - **A pair can have several paths.** All-Uses needs **one** executed; All-DU-Paths needs **all**. Before declaring a pair uncovered, check every one of its paths against every test.
> - **All-Defs is weak.** One use per definition is all it asks.
> - **No definition means no pair.** A use without any reaching definition is an anomaly (UR), found by examining definition-use sequences rather than by covering pairs.
> - **Control flow coverage does not imply data flow correctness.** A fully covered CFG can still contain an uninitialized variable.
> - **Hierarchy is not effort.** Subsumption says which criterion implies which, not how many tests are needed.