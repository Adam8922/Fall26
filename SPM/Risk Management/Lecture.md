---
title: Risk Management in Software Projects (Software Project Management, Lecture 8)
aliases:
  - Risk Analysis and Management
  - Software Risk Management
  - Risk Matrix and Risk Profiling
  - Software Project Management Lecture 8
tags:
  - software-project-management
  - project-planning
  - risk-management
  - risk-analysis
  - risk-identification
  - risk-matrix
  - risk-profiling
---

# Risk Management in Software Projects

## Contents

- [[#1. Risk and Risk Management Basics|1. Risk and Risk Management Basics]]
- [[#2. Categories of Software Risks|2. Categories of Software Risks]]
- [[#3. Principles and Tasks of Risk Management|3. Principles and Tasks of Risk Management]]
- [[#4. Risk Identification|4. Risk Identification]]
- [[#5. Assessing Probability and Estimating Impact|5. Assessing Probability and Estimating Impact]]
- [[#6. Ranking Risks by Probability and Impact|6. Ranking Risks by Probability and Impact]]
- [[#7. Treating Risks and Risk Profiling|7. Treating Risks and Risk Profiling]]
- [[#8. Quick Reference and Pitfalls|8. Quick Reference and Pitfalls]]

> [!warning] Scales and Labels Overlap
> Several different scales and repeated terms appear across risk-assessment tools:
> - **"Moderate"** appears as a probability level, as an impact level, and as a risk rating in the matrix. Always specify which one you mean.
> - The **matrix** (Section 6.1) uses five probability levels and five impact levels; the **worked examples** (Section 6.4) use three probability levels and four effect levels; and the **risk profile** (Section 7.2) uses numeric 1 to 5 scales. There is no direct one-to-one conversion between them.
> - Risk category taxonomies also vary slightly between **project, product, and business** risks versus **project, technical, and business** risks (see Section 2.3).

---

## 1. Risk and Risk Management Basics

### 1.1 Where Risk Analysis Fits

Software project planning has five major activities, with **risk analysis** as the third core area:

| Planning activity | Scope |
| :--- | :--- |
| Estimation (of work, resources, time) | Predicting work effort, resource needs, and duration |
| Scheduling | Sequencing tasks and building the project timeline |
| **Risk analysis** | **Identifying, assessing, prioritizing, and treating potential risks (focus here)** |
| Quality management planning | Planning standards and reviews to ensure deliverable quality |
| Change management planning | Controlling changes to scope, requirements, and plans |

### 1.2 What Is a Risk

> [!important] Definition of a Risk
> A **risk** is a **potential problem** that may or may not happen.

The key word is *potential*. A problem that has already happened is no longer a risk; it is an active issue the project must deal with.

### 1.3 Risk Analysis and Management

**Risk analysis and management** can be viewed in two complementary ways:

- A **series of steps** the software team follows to manage risks.
- A **systematic approach** to identify, assess, and understand risk, so that later management decisions and actions are well guided.

**Who is responsible?** Everyone involved in the software process, which includes both **managers and software engineers**. It is not the project manager's job alone.

### 1.4 The Two Characteristics of a Software Risk

Although definitions of software risk vary in detail, there is general agreement that every risk has two characteristics:

| Characteristic | Meaning |
| :--- | :--- |
| **Uncertainty** | The risk may or may not happen. No risk is 100% probable. |
| **Loss** | If the risk becomes real, unwanted consequences or losses follow. |

These two characteristics correspond directly to the two quantities used to evaluate risks: uncertainty maps to **probability**, and loss maps to **impact**.

> [!warning] Probability Alone Does Not Determine Loss
> While a highly probable risk is often associated with high project loss as a rough rule of thumb, probability alone does not determine severity. Risks are ranked by **both** probability and impact—as shown in Section 6, the same probability can produce very different ratings depending on the impact.

### 1.5 Proactive versus Reactive Strategies

| Aspect | Proactive | Reactive |
| :--- | :--- | :--- |
| **Timing** | Pre-disaster activities | Post-disaster activities |
| **Goal** | Reduce the risk itself | Reduce the impact after the fact |
| **When it starts** | Long before work is initiated | After something goes wrong |
| **What the team does** | Identify potential risks, assess probability and impact, rank by importance, then avoid them | Do little about risks until a problem appears, then switch to an action "plan B" to correct it |
| **Characterization** | The more intelligent strategy | "Fire-fighting" mode |

Reactive risk handling is commonly seen in agile settings when a team does little about risks until a problem actually surfaces.

---

## 2. Categories of Software Risks

### 2.1 Risks by What They Affect

| Risk type | What it affects |
| :--- | :--- |
| **Project risks** | Cost, schedule, or resources |
| **Product risks** | The quality or performance of the software being developed |
| **Business risks** | The whole organization |

### 2.2 Project, Technical, and Business Risks

Another common breakdown splits software project risks into **project**, **technical**, and **business** risks:

```mermaid
flowchart TD
    R["Software project risks"] --> P["Project risks<br/>Threaten the plan"]
    R --> T["Technical risks<br/>Threaten quality and timeliness"]
    R --> B["Business risks<br/>Threaten viability of the software"]
    B --> M["Market risk"]
    B --> S["Strategic risk"]
    B --> L["Sales risk"]

    style R fill:transparent,stroke:#7f8c8d,stroke-width:2px
    style P fill:transparent,stroke:#3498db,stroke-width:2px
    style T fill:transparent,stroke:#f39c12,stroke-width:2px
    style B fill:transparent,stroke:#9b59b6,stroke-width:2px
    style M fill:transparent,stroke:#9b59b6,stroke-width:1px
    style S fill:transparent,stroke:#9b59b6,stroke-width:1px
    style L fill:transparent,stroke:#9b59b6,stroke-width:1px
```

| Category | What it threatens | Details |
| :--- | :--- | :--- |
| **Project risks** | The project plan | If they occur, the schedule slips and costs increase. They affect the budget, schedule, and requirements of tasks. |
| **Technical risks** | The quality and timeliness of the software | If they occur, implementation may become difficult or impossible. They point to potential design, implementation, interface, verification, and maintenance problems. |
| **Business risks** | The viability of the software to be built | Three kinds are named: market, strategic, and sales (below). |

The three kinds of business risk:

| Kind | Situation |
| :--- | :--- |
| **Market risk** | Building an excellent product that nobody really wants |
| **Strategic risk** | Building a product that no longer fits the company's overall business strategy |
| **Sales risk** | Building a product that the sales force does not understand how to sell |

### 2.3 Comparing the Two Taxonomies

> [!warning] Two Slightly Different Category Lists
> - Section 2.1 lists **product** risks (quality or performance), while Section 2.2 lists **technical** risks (quality and timeliness). Although they cover closely related ground, they are named differently across frameworks.
> - **Project** risks are described as affecting "cost, schedule, resources" in Section 2.1, and "budget, schedule, requirements" in Section 2.2.
>
> Both formulations are kept here—verify which taxonomy is expected for assessments.

---

## 3. Principles and Tasks of Risk Management

### 3.1 The Seven Principles

| # | Principle | What it means |
| :---: | :--- | :--- |
| 1 | **Maintain a global perspective** | View software risks within the scope of the whole system, not in isolation. |
| 2 | **Take a forward-looking view** | Think about risks that may arise in the future (for example, from changes to the software) and plan so that future events are manageable. |
| 3 | **Encourage open communication** | Consider a potential risk even if it is mentioned informally. All stakeholders and users should feel free to suggest risks at any time. |
| 4 | **Integration** | Risk consideration must be built into the software process itself. |
| 5 | **Emphasize a continuous process** | The team stays aware of risks throughout the process, updating identified risks as more information becomes available and adding new ones as insight improves. |
| 6 | **Develop a shared product vision** | When the whole team shares the same vision of the software, risks are likely to be identified and assessed better. |
| 7 | **Encourage teamwork** | The talent, skills, and knowledge of all stakeholders are pooled during risk management activities. |

Principles 3, 5, and 7 together explain why responsibility is shared (Section 1.3): risks surface from many people and keep changing as the project moves.

### 3.2 The Five Risk Management Tasks

```mermaid
flowchart LR
    A["1. Identify risks"] --> B["2. Assess probability<br/>of occurrence"]
    B --> C["3. Estimate impact"]
    C --> D["4. Rank by probability<br/>and impact"]
    D --> E(["5. Treat the risks"])
    E -. "revisit as information grows<br/>and new risks appear" .-> A

    style A fill:transparent,stroke:#3498db,stroke-width:2px
    style B fill:transparent,stroke:#f39c12,stroke-width:2px
    style C fill:transparent,stroke:#f39c12,stroke-width:2px
    style D fill:transparent,stroke:#1abc9c,stroke-width:2px
    style E fill:transparent,stroke:#2ecc71,stroke-width:2px
```

The dashed arrow reflects principle 5 (a continuous process): even though the five tasks form a sequence, teams revisit earlier steps as new information emerges.

| Task | Developed in |
| :--- | :--- |
| Identifying risks | [[#4. Risk Identification\|Section 4]] |
| Assessing the probability of occurrence | [[#5. Assessing Probability and Estimating Impact\|Section 5.1]] |
| Estimating impact | [[#5. Assessing Probability and Estimating Impact\|Section 5.2]] |
| Ranking by probability and impact | [[#6. Ranking Risks by Probability and Impact\|Section 6]] |
| Treating the risks | [[#7. Treating Risks and Risk Profiling\|Section 7]] |

---

## 4. Risk Identification

Identifying **known and predictable** risks is the project manager's first step toward avoiding them when possible and controlling them when necessary.

### 4.1 Generic and Product-Specific Risks

For each risk category there are two types of risk.

| Type | Meaning | How it is found |
| :--- | :--- | :--- |
| **Generic risks** | Potential threats to **every** software project | Common to all projects |
| **Product-specific risks** | Risks that depend on the particular product | Only people with a clear understanding of the **technology, the people, and the environment** of this software can identify them |

To find product-specific risks, examine the **project plan** and the **software statement of scope**, then answer one guiding question: which special characteristics of this particular product could threaten our project plan?

### 4.2 The Risk Item Checklist

This checklist is organized around the **causes** of risk.

| Checklist topic | Risks associated with |
| :--- | :--- |
| **Product size** | The overall size of the software to be built or modified |
| **Business impact** | Constraints imposed by management or the marketplace |
| **Customer characteristics** | How sophisticated the customer is, and the developer's ability to communicate with the customer in a timely way |
| **Process definition** | How far the software process is defined and actually followed by the development organization |
| **Development environment** | Availability and quality of the tools used to build the product |
| **Technology to be built** | The complexity of the system and how new the technology it packages is |
| **Staff size and experience** | The overall technical and project experience of the engineers doing the work |

### 4.3 Using the Checklist

- The checklist can be organized in different ways.
- Questions can be answered for each topic so the planner can **estimate the impact** of the risk.
- A **short list of questions** can give a preliminary indication of whether the project is "at risk". That short list is the one in Section 5.1.

---

## 5. Assessing Probability and Estimating Impact

### 5.1 Assessing the Probability of Occurrence

The eight diagnostic questions below are drawn from risk data collected from **experienced project managers around the world**, ordered by their **relative importance** to project success:

| # | Question | A "no" suggests |
| :---: | :--- | :--- |
| 1 | Have top software leads formally committed to support the project? | Weak sponsorship |
| 2 | Do the engineering team and the customers fully understand the requirements? | Requirements may be misread |
| 3 | Have customers been fully involved in defining the requirements? | Requirements may miss real needs |
| 4 | Do end-users have realistic expectations? | Expectations may not be met |
| 5 | Is the project scope stable? | Scope may keep shifting |
| 6 | Does the engineering team have the right mix of skills? | A skills gap |
| 7 | Are the project requirements stable? | Requirements may keep changing |
| 8 | Does the team have experience with the technology to be implemented? | Learning and rework risk |

> [!important] Decision Rule
> - If **any** question gets a negative answer, monitoring and management steps should be put in place.
> - The degree to which a project is at risk is **directly proportional to the number of negative responses**:
>
> $$\text{degree of risk} \;\propto\; N_{\text{neg}}$$
>
> where $N_{\text{neg}}$ is the count of negative answers. With eight questions, $N_{\text{neg}}$ runs from $0$ to $8$.

> [!note] Limits of the Rule
> Although the list is ordered by importance, the counting rule treats every negative answer equally without weights, and the count does not directly map to a specific probability level (such as "likely" or "rare"). Read the questionnaire as a project-level warning check rather than a per-risk probability calculation.

### 5.2 Estimating Risk Impact

Once risks are identified, each one is evaluated with two questions.

| Question | Scale (highest to lowest) |
| :--- | :--- |
| **How likely** is the risk event to occur? (probability) | Almost certain, Likely, Moderate, Unlikely, Rare |
| **What is the consequence** if it occurs? (impact or effect) | Extreme, Very high, Moderate, Low, Negligible |

The rows of this table are two independent scales and are not paired. Section 6 combines them.

---

## 6. Ranking Risks by Probability and Impact

### 6.1 The Risk Matrix

Each risk is placed in a cell by its probability (rows) and its impact (columns). The cell gives a rating.

| Probability \ Impact | Extreme | Very high | Moderate | Low | Negligible |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Almost certain** | Severe | Severe | High | Major | Moderate |
| **Likely** | Severe | High | Major | Significant | Moderate |
| **Moderate** | High | Major | Significant | Moderate | Low |
| **Unlikely** | Major | Significant | Moderate | Low | Very low |
| **Rare** | Significant | Moderate | Low | Very low | Very low |

![[Assets/Figures/risk-matrix.svg]]

### 6.2 Reading the Matrix

1. Find the risk's **probability** in the left column.
2. Find its **impact** across the top.
3. The cell where the row and column meet is the **rating**.

For example, a risk that is **Likely** with **Very high** impact is rated **High**. A risk that is **Almost certain** with **Low** impact is rated **Major**.

Working out which pairs produce each rating, written as (probability, impact):

| Rating | Cells that produce it | Count |
| :--- | :--- | :---: |
| **Severe** | (Almost certain, Extreme), (Almost certain, Very high), (Likely, Extreme) | 3 |
| **High** | (Almost certain, Moderate), (Likely, Very high), (Moderate, Extreme) | 3 |
| **Major** | (Almost certain, Low), (Likely, Moderate), (Moderate, Very high), (Unlikely, Extreme) | 4 |
| **Significant** | (Likely, Low), (Moderate, Moderate), (Unlikely, Very high), (Rare, Extreme) | 4 |
| **Moderate** | (Almost certain, Negligible), (Likely, Negligible), (Moderate, Low), (Unlikely, Moderate), (Rare, Very high) | 5 |
| **Low** | (Moderate, Negligible), (Unlikely, Low), (Rare, Moderate) | 3 |
| **Very low** | (Unlikely, Negligible), (Rare, Low), (Rare, Negligible) | 3 |

The counts add up to $3 + 3 + 4 + 4 + 5 + 3 + 3 = 25$, one for each cell.

> [!note] Rating Order
> From highest to lowest severity (top-left down to bottom-right of the matrix), the seven ratings are ordered: **Severe, High, Major, Significant, Moderate, Low, Very low**.

### 6.3 Patterns in the Matrix

> [!tip] Patterns in the Matrix
> - Moving toward **higher probability** or **higher impact** never lowers the rating, confirming that both dimensions matter.
> - Probability alone does not fix the rating: the **Almost certain** row ranges from Severe down to Moderate.
> - Swapping the roles of probability and impact usually gives the same rating—the grid is symmetric across its main diagonal **except for the two corners**: (Almost certain, Negligible) is **Moderate**, whereas (Rare, Extreme) is **Significant**, placing a rare but catastrophic risk above a certain but negligible one.

### 6.4 Worked Example Risk Tables

The table below shows a sample risk analysis for a software project, pairing each risk with a probability and an effect.

| # | Risk | Probability | Effects |
| :---: | :--- | :---: | :---: |
| 1 | Organisational financial problems force reductions in the project budget | Low | Catastrophic |
| 2 | It is impossible to recruit staff with the skills required for the project | High | Catastrophic |
| 3 | Key staff are ill at critical times in the project | Moderate | Serious |
| 4 | Software components that should be reused contain defects which limit their functionality | Moderate | Serious |
| 5 | Changes to requirements that require major design rework are proposed | Moderate | Serious |
| 6 | The organisation is restructured so that different management are responsible for the project | High | Serious |
| 7 | The database used in the system cannot process as many transactions per second as expected | Moderate | Serious |
| 8 | The time required to develop the software is underestimated | High | Serious |
| 9 | CASE tools cannot be integrated | High | Tolerable |
| 10 | Customers fail to understand the impact of requirements changes | Moderate | Tolerable |
| 11 | Required training for staff is not available | Moderate | Tolerable |
| 12 | The rate of defect repair is underestimated | Moderate | Tolerable |
| 13 | The size of the software is underestimated | High | Tolerable |
| 14 | The code generated by CASE tools is inefficient | Moderate | Insignificant |

Counts check: 14 risks in total. By probability: Low 1, Moderate 8, High 5. By effect: Catastrophic 2, Serious 6, Tolerable 5, Insignificant 1.

> [!warning] Different Scales From the Matrix
> This example uses **three** probability levels (Low, Moderate, High) and **four** effect levels (Catastrophic, Serious, Tolerable, Insignificant), so the 5 by 5 matrix in Section 6.1 cannot be applied to it directly without defining a mapping between the two scales. (Here, **CASE** stands for computer-aided software engineering.)

> [!tip] The Standout Risk
> Only one risk combines a **High** probability with a **Catastrophic** effect: risk 2, the impossibility of recruiting staff with the required skills—making it the top priority for attention.

> [!example]- Worked Grouping: Example Risks by Priority
> Sorting by effect first, then by probability within each effect level:
>
> | Effect tier | Higher probability first |
> | :--- | :--- |
> | **Catastrophic** | #2 (High), #1 (Low) |
> | **Serious** | #6, #8 (High); then #3, #4, #5, #7 (Moderate) |
> | **Tolerable** | #9, #13 (High); then #10, #11, #12 (Moderate) |
> | **Insignificant** | #14 (Moderate) |
>
> Within a tier, risks with the same probability tie. Across tiers, because these scales have no predefined matrix, deciding whether #1 (Low probability, Catastrophic) outranks #6 (High probability, Serious) requires management judgment.

```dataviewjs
const p = "Assets/Simulators/risk-matrix-explorer.html";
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

## 7. Treating Risks and Risk Profiling

### 7.1 Treating the Risks

> [!important] Rules for Treatment
> - **Low and very low** level risks can normally be **accepted**, with ongoing monitoring.
> - **All other risks** go into the **management plan**.
> - The plan **catalogues** each risk with its impact and probability and **describes a treatment**.
> - The **treatment** is the action proposed, and usually resources are allocated to carry it out.
> - A common method of treating a risk is to **trigger plan "B"** and then **audit the risk profile**.

In the 5 by 5 matrix, the **Low** and **Very low** ratings cover 6 of the 25 cells, leaving the remaining 19 cells to be tracked in the management plan.

Note that triggering plan "B" also appears in the reactive strategy (Section 1.5)—depending on the team's preparation, that fallback plan may be pre-defined in the management plan or triggered as a contingency once the risk materializes.

### 7.2 Risk Profiling

**Risk profiling** is a technique for recording the relevant details about risks. It acts as a **database of information on risks**. A profile has the following parts.

| Part | What it records |
| :--- | :--- |
| **Risk description** | A clear description of the risk, its cause, and its consequence |
| **Controls or actions already in place** | What is actually happening now that reduces the risk's impact or likelihood |
| **Impact** | A score on a scale of 1 to 5 (1 = minor, 5 = catastrophic) |
| **Likelihood** | A score on a scale of 1 to 5 (1 = remote, 5 = unavoidable) |
| **Weighting** | The risk ranking, a calculated figure: impact times likelihood |
| **Risk owner** | The administrative unit, management position, or group best placed to manage the risk on an ongoing basis |
| **Further actions required** | Controls or solutions not yet acted on that could reduce the risk's impact or likelihood |

### 7.3 The Weighting Formula

> [!important] Weighting
> $$\text{Weighting} = \text{Impact} \times \text{Likelihood}$$

Both scores run from $1$ to $5$, so the weighting runs from $1 \times 1 = 1$ up to $5 \times 5 = 25$. A higher weighting means a higher-ranked risk.

> [!example]- Worked Illustration
> | Risk | Impact | Likelihood | Weighting |
> | :--- | :---: | :---: | :---: |
> | X | 4 | 3 | $4 \times 3 = 12$ |
> | Y | 2 | 5 | $2 \times 5 = 10$ |
>
> Risk X ranks above risk Y, even though Y is more likely, because X's impact is larger.

> [!note] Two Ways of Ranking
> The matrix in Section 6 looks up a **word rating** from qualitative scales, whereas the risk profile **multiplies two numbers** on 1-to-5 scales. Both prioritize risks by probability and impact, but they use distinct scales—for example, the profile labels likelihood from "remote" to "unavoidable" instead of "rare" to "almost certain"—with no direct mapping between them.

```dataviewjs
const p = "Assets/Simulators/risk-profile-calculator.html";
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

## 8. Quick Reference and Pitfalls

### 8.1 Key Points at a Glance

| Topic | Key point |
| :--- | :--- |
| **Risk** | A potential problem; always has uncertainty and loss |
| **Strategies** | Proactive (before the problem, long before work starts) versus reactive (after the problem, plan "B") |
| **Categories** | Project, technical, and business risks (also framed as project, product, and business risks) |
| **Principles** | Global perspective, forward-looking, open communication, integration, continuous process, shared vision, teamwork |
| **Tasks** | Identify, assess probability, estimate impact, rank, treat |
| **Identification** | Generic versus product-specific; seven checklist topics |
| **Probability check** | Eight questions; risk grows with the number of negative answers |
| **Ranking** | 5 by 5 matrix gives one of seven ratings |
| **Treatment** | Accept Low and Very low with monitoring; put the rest in the management plan |
| **Profile** | Seven parts; weighting is impact times likelihood |

### 8.2 Key Pitfalls

> [!warning] Watch Out For
> - **A risk is potential.** A problem that has already happened is no longer a risk, because it is no longer uncertain.
> - **Probability alone is not loss.** Rank by both probability and impact.
> - **"Moderate" has three meanings.** Probability level, impact level, and rating in the matrix.
> - **Three different scales.** The 5 by 5 matrix, the 3×4 worked example table, and the 1 to 5 profile scores use separate scales with no one-to-one conversion.
> - **Product versus technical risks.** Two different category lists are used in practice (project/product/business vs. project/technical/business).
> - **The eight questions are not a probability.** They signal whether a project is at risk, and the rule counts negative answers without weighting them.
> - **Accepting a risk is not ignoring it.** Low and very low risks are accepted with ongoing monitoring.
> - **Multiply for weighting.** In a profile, impact times likelihood, not the sum.