---
title: Morphological Image Processing - Dilation, Erosion, Opening, Closing, and Basic Binary Algorithms (Digital Image Processing)
aliases:
  - Morphological Image Processing
  - Binary Morphology
  - Dilation and Erosion
  - Opening and Closing
tags:
  - digital-image-processing
  - morphological-image-processing
  - binary-images
  - structuring-element
  - dilation
  - erosion
  - opening
  - closing
  - hit-or-miss
  - boundary-extraction
  - region-filling
  - connected-components
---

# Morphological Image Processing

> [!abstract] ملخص سريع للمحاضرة
> <div class="rtl-summary" dir="rtl" style="direction:rtl;text-align:right;unicode-bidi:plaintext">
>
> <p dir="rtl" style="direction:rtl;text-align:right">الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Morphological Image Processing</span> هي عمليات بنعدّل وننضّف بيها شكل الأجسام في الصور الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Binary</span> (أبيض وأسود / 1 و 0) بعد الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Thresholding</span>، وده عن طريق ماسك صغير بنمشيه على الصورة اسمه <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Structuring Element (SE)</span> عشان نختبر تلامسه أو تطابقه مع شكل الجسم.</p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b style="display:inline-block;direction:ltr">Dilation</b> — التمدد <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">A ⊕ B</span>: بيكبّر الأبيض (<span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Foreground</span>) عند أي تلامس مع الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">SE</span>؛ بيلحم الخطوط المقطوعة ويسد الفجوات الصغيرة.</p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b style="display:inline-block;direction:ltr">Erosion</b> — التآكل <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">A ⊖ B</span>: بيصغّر الأبيض (النقطة تفضل أبيض بس لو الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">SE</span> دخل كله جوه الجسم)؛ بيمسح الضوضاء والنقط الصغيرة ويقطع الكباري الرفيعة.</p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b style="display:inline-block;direction:ltr">Opening</b> — الفتح <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">A ∘ B = (A ⊖ B) ⊕ B</span>: <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Erosion</span> ثم <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Dilation</span>؛ بيشيل النقط والزوائد الصغيرة مع الحفاظ على الحجم الأصلي للأجسام الكبيرة.</p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b style="display:inline-block;direction:ltr">Closing</b> — الغلق <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">A • B = (A ⊕ B) ⊖ B</span>: <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Dilation</span> ثم <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Erosion</span>؛ بيملى الشروخ والخروم السودة جوه الأجسام مع الحفاظ على حجمها.</p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b style="display:inline-block;direction:ltr">Hit-or-Miss</b> — المطابقة <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">(A ⊖ B₁) ∩ (Aᶜ ⊖ B₂)</span>: بيدور على شكل محدد بالظبط (<span dir="ltr" style="direction:ltr;unicode-bidi:isolate">B₁</span> للجسم و<span dir="ltr" style="direction:ltr;unicode-bidi:isolate">B₂</span> للخلفية المحيطة، ولازم ما يتقاطعوش).</p>
>
> </div>
>
> ```dataviewjs
> const p = "Assets/Simulators/morphology-operations-pixel-sim.html";
> const html = await app.vault.adapter.read(p);
>
> const f = dv.container.createEl("iframe");
> f.scrolling = "no";
> f.setAttribute("allowtransparency", "true");
> f.style.cssText = "width:100%;border:none;background-color:transparent!important;overflow:hidden;box-sizing:border-box";
>
> const resize = () => {
>   const doc = f.contentDocument;
>   if (doc?.body) {
>     f.style.height = (Math.ceil(doc.body.getBoundingClientRect().height) + 4) + "px";
>   }
> };
>
> f.addEventListener("load", () => {
>   resize();
>   const doc = f.contentDocument;
>   if (doc?.body) {
>     new ResizeObserver(resize).observe(doc.body);
>   }
> });
>
> f.srcdoc = html;
> ```
>
> <div class="rtl-summary" dir="rtl" style="direction:rtl;text-align:right;unicode-bidi:plaintext">
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin-top:0.7em"><b>الخوارزميات الأساسية:</b></p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b dir="ltr" style="direction:ltr;unicode-bidi:isolate">Boundary Extraction</b> — استخراج الحواف: بنطرح المتآكل من الصورة الأصلية <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">β(A) = A − (A ⊖ B)</span>، وسمك الحافة بيتحدد بحجم الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">SE</span>.</p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b dir="ltr" style="direction:ltr;unicode-bidi:isolate">Region Filling</b> — ملء التجويفات: نحط <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Seed</span> جوه تجويف مقفول ونكرر الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Dilation</span> داخل الخلفية <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Aᶜ</span> (بـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Cross SE</span> عشان ما يسربش من الحواف المايلة) لحد ما يتملي.</p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b dir="ltr" style="direction:ltr;unicode-bidi:isolate">Connected Components</b> — فصل الأجسام المتصلة: نحط <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Seed</span> جوه جسم ونكرر الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Dilation</span> داخل <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">A</span> عشان نستخرجه كامل ونعدّه (<span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Cross = 4-conn</span>، <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Square = 8-conn</span>).</p>
>
> </div>
>
> ```dataviewjs
> const p = "Assets/Simulators/morphology-algorithms-pixel-sim.html";
> const html = await app.vault.adapter.read(p);
>
> const f = dv.container.createEl("iframe");
> f.scrolling = "no";
> f.setAttribute("allowtransparency", "true");
> f.style.cssText = "width:100%;border:none;background-color:transparent!important;overflow:hidden;box-sizing:border-box";
>
> const resize = () => {
>   const doc = f.contentDocument;
>   if (doc?.body) {
>     f.style.height = (Math.ceil(doc.body.getBoundingClientRect().height) + 4) + "px";
>   }
> };
>
> f.addEventListener("load", () => {
>   resize();
>   const doc = f.contentDocument;
>   if (doc?.body) {
>     new ResizeObserver(resize).observe(doc.body);
>   }
> });
>
> f.srcdoc = html;
> ```

## Contents

- [[#1. Foundations of Binary Morphology|1. Foundations of Binary Morphology]]
- [[#2. Dilation|2. Dilation]]
- [[#3. Erosion|3. Erosion]]
- [[#4. Opening and Closing|4. Opening and Closing]]
- [[#5. Hit-or-Miss Transform|5. Hit-or-Miss Transform]]
- [[#6. Basic Morphological Algorithms|6. Basic Morphological Algorithms]]
- [[#7. Quick Reference and Pitfalls|7. Quick Reference and Pitfalls]]

> [!warning] Notation
> $A$ = binary image as a **set** of foreground (1) pixel coordinates; background = 0. $B$ = structuring element (SE). $A^c$ = complement, $A-B$ = difference, $\hat{B}$ = reflection, $(A)_z$ = translation by $z$. Operators: $\oplus$ dilation, $\ominus$ erosion, $\circ$ opening, $\bullet$ closing, $\circledast$ hit-or-miss. In exercises $B^1..B^4$ are four **different** SEs (labels, not powers); in hit-or-miss $B_1,B_2$ are the foreground/background parts of **one** composite element. $X_k$ = result after $k$ iterations.

---

## 1. Foundations of Binary Morphology

### 1.1 What Morphological Operators Do

Morphological operators are **non-linear** operations that act on the **shape of foreground regions** using only the **relative ordering** of pixel values rather than numerical intensities — making them especially suited to **binary images** in $\mathbb{Z}^2$ (used in image enhancement, noise reduction, curve filling, and segmentation). They combine a small scanning shape (the **structuring element, SE**) with the binary image via a union-type test (does the SE touch any foreground?) or an intersection-type test (does the SE fit entirely inside foreground?). They are mainly used to **clean up thresholding output** (specks, holes, thin bridges, ragged edges). Everything below is built from two primitives:

| Operator | Test at each position | Effect |
| :--- | :--- | :--- |
| **Dilation** | SE overlaps $\ge 1$ foreground pixel | Foreground **expands** |
| **Erosion** | SE fits entirely inside foreground | Foreground **shrinks** |

### 1.2 Sets, Translation, Reflection

Treating the image as a set $A$ lets operators use set notation. Two geometric moves appear in the definitions:

$$(A)_z = \{c \mid c = a+z,\ a\in A\} \qquad \hat{B} = \{w \mid w = -b,\ b\in B\}$$

Reflection = 180° rotation about the origin. If $B$ is symmetric about its origin (centered square, disk, cross) then $\hat{B}=B$ and the distinction vanishes; it matters only for asymmetric SEs (e.g. origin at a corner).

Basic set operations: $A\cup B$ (in either), $A\cap B$ (in both), $A^c$ (outside $A$), $A-B = A\cap B^c$ (in $A$ not $B$).

![[Assets/Figures/set-operations.svg]]

![[Assets/Figures/translation-reflection.svg]]

### 1.3 Structuring Elements

A small binary mask with a designated **origin** (usually center), scanned across the image; the output pixel sits at the SE origin. **Shape and size** select which features are affected. Examples: cross, $3\times3$ square, horizontal line, diamond.

Both the SE and the image set $A$ are stored as **rectangular arrays** by appending the smallest necessary number of background (`0`) pixels around non-rectangular shapes (and a background border around $A$).

> [!tip] SE Origin Placement
> - **Even-length SEs** (e.g., a 6-pixel line) have no single center pixel, so the origin must be stated explicitly (and may be a corner, as in Exercise 9.6 [[#3.5 Exercise 9.6 Combining Dilations and Erosions (Question 2)|3.5]]).
> - **Off-center or external origins:** The origin does not even have to lie inside the SE foreground — placing it outside $B$ shifts the output relative to $A$ (see [[#3.6 Tutorial Exercises Origin Outside B, Inferring SEs, and Counting Disks|3.6]]).

![[Assets/Figures/structuring-element-examples.svg]]

![[Assets/Figures/se-rectangular-array.svg]]

### 1.4 How the Operators Relate

```mermaid
flowchart LR
    BASE["Binary image A + SE B"] --> DIL["Dilation A ⊕ B"]
    BASE --> ERO["Erosion A ⊖ B"]
    ERO -->|then dilate| OPEN["Opening: remove small objects"]
    DIL -->|then erode| CLOSE["Closing: fill small holes"]
    ERO --> HM["Hit-or-miss: two erosions intersected"]
    ERO --> BND["Boundary: A minus its erosion"]
    DIL --> FILL["Region filling: dilation limited by A complement"]
    DIL --> CC["Connected components: dilation limited by A"]
```

---

## 2. Dilation

### 2.1 Idea and Definition

Dilation **expands** connected sets: grows features, fills small holes and edge gaps. It also grows noise, so it is usually paired with erosion.

$$A \oplus B = \{z \mid (\hat{B})_z \cap A \neq \emptyset\} = \bigcup_{b\in B}(A)_b$$

Read: reflect $B$, place its origin at $z$, keep $z$ if it overlaps any foreground pixel. Equivalently, dilation is the **union of copies of $A$ shifted by every element of $B$**. Scanning rule: output 1 if any 1-valued SE element lands on a 1-valued pixel, else 0. In 1D: $g(x)=f(x)\oplus SE$; MATLAB `imdilate`.

> [!note] Repeated Dilation Does Not Always Flood the Plane
> Successive application of dilation will **not** turn every pixel into foreground unless $B$ contains foreground pixels spanning **both** horizontal and vertical directions (a purely 1D horizontal SE only expands horizontally).

### 2.2 One-Dimensional Worked Example

$f = 1\ 0\ 0\ 0\ 1\ 1\ 1\ 0\ 1\ 1$, SE $=1\ 1\ 1$ (origin at middle). Edge convention: SE positions hanging off the signal are ignored (equivalent to pad 0 for dilation, pad 1 for erosion).

| $i$ | under SE (L,C,R) | any 1? | $g(i)$ |
| :---: | :---: | :---: | :---: |
| 0 | -,1,0 | yes | 1 |
| 1 | 1,0,0 | yes | 1 |
| 2 | 0,0,0 | no | 0 |
| 3 | 0,0,1 | yes | 1 |
| 4 | 0,1,1 | yes | 1 |
| 5 | 1,1,1 | yes | 1 |
| 6 | 1,1,0 | yes | 1 |
| 7 | 1,0,1 | yes | 1 |
| 8 | 0,1,1 | yes | 1 |
| 9 | 1,1,- | yes | 1 |

$$f\oplus SE = 1\ 1\ 0\ 1\ 1\ 1\ 1\ 1\ 1\ 1$$

Each run of 1s grew one pixel per side; the 1-pixel gap at 7 filled; the 3-pixel gap (1–3) shrank to one pixel (a gap $g$ becomes $g-2$, vanishing if $g\le2$).

### 2.3 Effect of Element Shape

For a square $A$ of side $d$, centered origin: dimensions **add**.

| SE | $A\oplus B$ | Growth per side |
| :--- | :--- | :--- |
| square $\tfrac{d}{4}\times\tfrac{d}{4}$ | side $\tfrac{5d}{4}$ | $\tfrac{d}{8}$ all sides |
| rectangle $\tfrac{d}{4}$ wide, $d$ tall | $\tfrac{5d}{4}$ wide, $2d$ tall | $\tfrac{d}{8}$ left/right, $\tfrac{d}{2}$ top/bottom |

The object grows most along the SE's long axis. A pixel-level 2D example: a 3-row block dilated by a **diagonal-line SE** is smeared into a slanted band, not enlarged evenly.

![[Assets/Figures/dilation-square-vs-elongated.svg]]

![[Assets/Figures/dilation-pixel-grid-diagonal-se.svg]]

### 2.4 Application: Broken Text

Low-resolution scanned text has broken characters. Dilation with a $3\times3$ cross $B=\begin{bmatrix}0&1&0\\1&1&1\\0&1&0\end{bmatrix}$ joins gaps of ~1 pixel so characters connect (helps recognition), at the cost of thicker, bolder strokes.

![[Assets/Figures/dilation-broken-text.svg]]

### 2.5 Tutorial Exercises: 2D Dilation & Inverse Dilation (Questions 1 & 10)

> [!question] Question 1 — 2D Dilation and Erosion on a $6\times 6$ Binary Grid
> Compute the dilation $I \oplus SE$ and erosion $I \ominus SE$ for the $6\times 6$ binary image $I$ using the $3\times 3$ diagonal $SE = \text{diag}(1,1,1)$ with center origin. (For erosion, assume **1-padding** at the border; see [[#3.2 One-Dimensional Worked Example|Section 3]] for erosion.)
>
> > [!example]- Solution (Dilation & Erosion)
> > 1. **Dilation $I \oplus SE$:** Reflecting $SE$ gives $\widehat{SE} = SE$ (symmetric about center). Place $\widehat{SE}$ centered at each pixel $(r,c)$ and output `1` if any diagonal neighbor $(r-1,c-1), (r,c), (r+1,c+1)$ inside $I$ is `1` (border overhangs ignored / 0-padded).
> > 2. **Erosion $I \ominus SE$:** Under **1-padding**, border cells outside the $6\times 6$ grid count as `1`, so pixels like $(0,4)$, $(1,5)$, $(2,0)$, $(2,5)$, and $(5,3)$ survive because their in-bounds diagonal neighbors are all `1`.
> >
> > ![[Assets/Figures/tutorial-q1-dilation-erosion.svg]]

> [!question] Question 10 — Finding $B_2$ from $Y = X \oplus B_2$
> Given binary input $X$ and dilated output $Y = X \oplus B_2$ (origin at bottom-left $\times$), find the structuring element $B_2$ and mark its origin.
>
> > [!example]- Solution
> > Use the shift identity $X \oplus B_2 = \bigcup_{x \in X} (B_2)_x$: any **isolated** foreground pixel $x \in X$ produces a direct translated copy of $B_2$ centered at $x$ in $Y$.
> > - Inspecting the isolated pixel at row 4, col 2 (or row 6, col 4) of $X$, its four output pixels in $Y$ lie at offsets $(-1,-2), (-1,0), (0,-2), (0,-1)$ relative to $x$.
> > - Therefore $B_2 = \begin{bmatrix} 1 & 0 & 1 \\ 1 & 1 & \mathbf{0} \end{bmatrix}$ with origin at the **bottom-right** `0` (and its reflection $\hat{B}_2 = \begin{bmatrix} \mathbf{0} & 1 & 1 \\ 1 & 0 & 1 \end{bmatrix}$ has origin at the top-left `0`).
> >
> > ![[Assets/Figures/tutorial-q10-inverse-dilation.svg]]

---

## 3. Erosion

### 3.1 Idea and Definition

Erosion **shrinks** connected sets: shrinks features, removes bridges/branches/protrusions thinner than the SE.

$$A \ominus B = \{z \mid (B)_z \subseteq A\} = \bigcap_{b\in B}(A)_{-b}$$

Read: place $B$ (no reflection) at $z$; keep $z$ only if the SE lies **entirely** inside $A$. Scanning rule: output 1 only if every 1-valued SE element lands on a 1-valued pixel. In 1D: $g(x)=f(x)\ominus SE$; MATLAB `imerode`.

> [!tip] Duality
> $(A\ominus B)^c = A^c \oplus \hat{B}$: eroding the foreground = dilating the background. This lets complement-based algorithms (hit-or-miss, region filling) reuse the same two operators.

> [!note] Fixed-Point and Self-Erosion Properties
> - **Repeated erosion** does not always empty the image (e.g., an SE with a single `1` at its origin leaves $A$ unchanged).
> - **Erosion of a shape by itself** ($A \ominus A$) produces a **single foreground pixel** at its origin.

### 3.2 One-Dimensional Worked Example

Same $f$ and SE as [[#2.2 One-Dimensional Worked Example|2.2]], same edge convention. Erosion asks "are **all** pixels under the SE 1?":

| $i$ | under SE (L,C,R) | all 1? | $g(i)$ |
| :---: | :---: | :---: | :---: |
| 0 | -,1,0 | no | 0 |
| 1 | 1,0,0 | no | 0 |
| 2 | 0,0,0 | no | 0 |
| 3 | 0,0,1 | no | 0 |
| 4 | 0,1,1 | no | 0 |
| 5 | 1,1,1 | yes | 1 |
| 6 | 1,1,0 | no | 0 |
| 7 | 1,0,1 | no | 0 |
| 8 | 0,1,1 | no | 0 |
| 9 | 1,1,- | yes (edge ignored) | 1 |

$$f\ominus SE = 0\ 0\ 0\ 0\ 0\ 1\ 0\ 0\ 0\ 1$$

Each run lost one pixel per side (the length-3 run became a single pixel at 5); short runs vanished. The 1 at position 9 survives only because the overhanging SE position was ignored (with pad 0 it would be 0).

> [!tip] Side by Side
> Input `1 0 0 0 1 1 1 0 1 1`; dilation `1 1 0 1 1 1 1 1 1 1`; erosion `0 0 0 0 0 1 0 0 0 1`. Dilation grows, erosion shrinks; eroding the 1s behaves like dilating the 0s.

```dataviewjs
const p = "Assets/Simulators/morphology-1d.html";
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

#### Interactive 2D Morphology Sandbox

Use this sandbox to compare dilation, erosion, opening, closing, repeated cleanup, and boundary extraction on a 2D binary image. Paint the input, edit the structuring element, set the origin or SE foreground cells, and inspect individual output pixels.

```dataviewjs
const p = "Assets/Simulators/morphology-2d.html";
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

### 3.3 Effect of Element Shape

For square $A$ of side $d$, centered origin: dimensions **subtract**.

| SE | $A\ominus B$ | Shrinkage |
| :--- | :--- | :--- |
| square $\tfrac{d}{4}\times\tfrac{d}{4}$ | side $\tfrac{3d}{4}$ | $\tfrac{d}{8}$ all sides |
| rectangle $\tfrac{d}{4}$ wide, $d$ tall | horizontal **line** length $\tfrac{3d}{4}$ | $\tfrac{d}{8}$ left/right; all height |

The tall SE fits only along the middle row, collapsing the square to a line. Pixel-level 2D: a 3-row block eroded by a **vertical 3-line SE** keeps full width but becomes a single row (top/bottom rows fail the fit).

![[Assets/Figures/erosion-square-vs-elongated.svg]]

![[Assets/Figures/erosion-pixel-grid-vertical-se.svg]]

### 3.4 Size Filtering (Erode then Dilate)

Erosion deletes any object that cannot contain the SE; dilating afterwards regrows survivors to original size but cannot revive deleted ones. Squares of side $1,3,5,7,9,15$ with a $13\times13$ square SE:

| side $s$ | after erosion | after dilation |
| :---: | :--- | :--- |
| $1,3,5,7,9$ | gone | stay gone |
| $15$ | $15-13+1=3$ | $3+13-1=15$ |

Net effect: all squares smaller than the SE removed, large ones kept at full size. This erode-then-dilate pair is exactly the **opening** ([[#4. Opening and Closing|Section 4]]).

> [!question] Question 6 (Q18) — Why Did Full Reconstruction Succeed Here?
> Opening generally rounds corners and does not restore arbitrary shapes. Full reconstruction of the $15\times 15$ squares succeeded here for **two** reasons:
> 1. **Survivors remained:** the $15\times 15$ squares were larger than the $13\times 13$ SE, so they were not completely eroded ($3\times 3$ cores survived).
> 2. **Matching geometry:** both the objects and the SE were **squares** (aligned to the grid), so dilating the $3\times 3$ square residue by the $13\times 13$ square SE reconstructed the exact $15\times 15$ square.

![[Assets/Figures/erosion-squares-size-filter.svg]]

### 3.5 Exercise 9.6 Combining Dilations and Erosions (Question 2)

**Problem.** For a cross $A$ and SEs $B^1..B^4$, evaluate (a) $(A\ominus B^4)\oplus B^2$, (b) $(A\ominus B^1)\oplus B^3$, (c) $(A\oplus B^1)\oplus B^3$, (d) $(A\oplus B^3)\ominus B^2$.

**Shapes** (lengths in $L$; positions measured from center of $A$):

| Shape | Description |
| :---: | :--- |
| $A$ | cross of five $L\times L$ squares; overall $3L\times3L$, arms $L$ thick |
| $B^1$ | vertical rectangle $\tfrac{L}{4}$ wide, $L$ tall; center origin |
| $B^2$ | plus with $\tfrac{L}{4}$-thick bars, span $\tfrac{3L}{4}$; center origin |
| $B^3$ | square side $\tfrac{L}{2}$, origin at **bottom-right corner** |
| $B^4$ | disk diameter $L$; center origin |

**Tools.** Write $A=H\cup V$ (horizontal/vertical bars). (1) Rectangle dilation adds extents per coordinate; (2) rectangle erosion subtracts them (empty if reversed); (3) dilation distributes over $\cup$; (4) a rectangular SE inside a cross must lie in one bar, so $A\ominus R=(H\ominus R)\cup(V\ominus R)$; (5) erosion by a union of SEs = intersection of erosions (split the plus $B^2$ into two bars). A corner-origin $B^3$ shifts results left/up by up to $\tfrac{L}{2}$.

**Results** (each part: erode/dilate per the tools, then read extents):

| Part | Intermediate | Final shape |
| :---: | :--- | :--- |
| (a) | thin cross of center-lines (reach $L$) + small 4-point star at hub (disk fits only on arm center-lines) | plus with $\tfrac{3L}{4}$-thick bands to $\tfrac{9L}{8}$ and $\tfrac{L}{4}$ nubs to $\tfrac{11L}{8}$ |
| (b) | rectangle $\tfrac{3L}{4}\times2L$ + zero-thickness line length $\tfrac{11L}{4}$ | rectangle $\tfrac{5L}{4}\times\tfrac{5L}{2}$ + rectangle $\tfrac{13L}{4}\times\tfrac{L}{2}$ (shifted) |
| (c) | cross bars $\tfrac{13L}{4}\times2L$ and $\tfrac{5L}{4}\times4L$ | fatter cross bars $\tfrac{15L}{4}\times\tfrac{5L}{2}$ and $\tfrac{7L}{4}\times\tfrac{9L}{2}$ (shifted) |
| (d) | cross $C$ bars $\tfrac{7L}{2}\times\tfrac{3L}{2}$ (shifted by $(-\tfrac{L}{4},\tfrac{L}{4})$) | cross arms $\tfrac{3L}{4}$ thick, span $\tfrac{11L}{4}$, hub $\tfrac{5L}{4}$ square, centered $(-\tfrac{L}{4},\tfrac{L}{4})$ |

![[Assets/Figures/exercise-9-6-setup.svg]]

![[Assets/Figures/exercise-9-6-solutions.svg]]

> [!tip] Sanity Checks
> Mixing different SEs is **not** an opening/closing, so $A$ need not return. Parts (b),(c),(d) shift because $B^3$ has a corner origin. Verify dilations by adding extents and erosions by subtracting them.

### 3.6 Tutorial Exercises: Origin Outside B, Inferring SEs, and Counting Disks

> [!question] Question 4 (Problem 3) — Erosion Lying Outside $A$
> $A \ominus B \subseteq A$ holds whenever the origin of $B$ is inside $B$. Give an example where $A \ominus B$ lies outside, or partially outside, $A$.
>
> > [!example]- Solution
> > Place the **origin of $B$ outside $B$** (for example, $B$ is a small square located down and to the right of its origin). Wherever $(B)_z \subseteq A$, the origin $z$ sits up and to the left of $B$, shifting $A \ominus B$ so it lies **partially (or completely) outside $A$**.
> >
> > ![[Assets/Figures/tutorial-q4-origin-outside.svg]]

> [!question] Question 5 (Prob 5) — Inferring SEs & Operations on a U-Shape
> Given the U-shaped binary set $A$ (dashed outline), determine the structuring element (with origin) and morphological operation(s) that produce outputs (a), (b), and (c).
>
> > [!example]- Solution
> > - **(a) Erosion by a small square SE** with origin at its **bottom-right corner** — the bottom and right boundaries remain aligned with $A$ while the top and left boundaries shrink inward.
> > - **(b) Erosion by a tall vertical rectangle SE** with origin near its **bottom** — the tall rectangle only fits along the two vertical arms when its origin sits near the bottom of each arm.
> > - **(c) Erosion by a medium square SE** (center origin, leaving two thin vertical bars) **followed by dilation with a circular disk SE** (center origin, rounding the bar ends into capsules).
> >
> > ![[Assets/Figures/tutorial-q5-infer-se.svg]]

> [!question] Question 8 — Counting Touching Black Disks
> Given an image containing a cluster of **touching black disks** on a white background, design an algorithm to count the number of disks.
>
> > [!example]- Solution
> > 1. **Invert** the image so the disks become white foreground ($1$) and the background becomes black ($0$).
> > 2. **Erode** using a circular disk SE of the **same size** as one disk — each disk collapses to a single white pixel (or tiny 1–2 px center mark) at its center, separating touching disks cleanly.
> > 3. **Count** the remaining white pixels (or connected components).
> >
> > ![[Assets/Figures/tutorial-q8-counting-disks.svg]]

---

## 4. Opening and Closing

### 4.1 Definitions

Same SE $B$ for both steps; the **order** is the point.

| Operator | Definition | Order |
| :--- | :--- | :--- |
| **Opening** | $A\circ B=(A\ominus B)\oplus B$ | erode, then dilate |
| **Closing** | $A\bullet B=(A\oplus B)\ominus B$ | dilate, then erode |

Erosion deletes what $B$ cannot fit inside; the dilation regrows survivors but not deletions. Dilation fills gaps/merges neighbours; the erosion shrinks back but not the fills. Using **different** elements for the two steps is *not* an opening/closing (cf. Exercise 9.6).

> [!tip] Geometric Reading
> $A\circ B$ = union of all translates of $B$ fitting **inside** $A$ (roll $B$ inside the object). $A\bullet B$ = complement of the union of translates of $B$ fitting inside the **background** (roll $B$ outside). Opening smooths from inside, closing from outside.

### 4.2 Effects

| Feature | Opening | Closing |
| :--- | :--- | :--- |
| small light specks | **removed** | kept |
| small dark holes / gaps | kept | **filled** |
| thin bridges / isthmuses | **broken** | kept/fused |
| protrusions / sharp convex corners | **rounded/cut** | kept |
| narrow breaks in thin features | kept open | **joined** |
| bulk size of survivors | ~restored | ~restored |

Both smooth contours while keeping large-feature size: opening deletes light noise, closing plugs dark noise, without the inflation of a lone dilation.

> [!note] Opening vs. Erosion & Closing vs. Dilation
> - **Opening vs. Erosion:** Opening **preserves** the original bulk size of surviving objects, whereas erosion shrinks them.
> - **Closing vs. Dilation:** Closing **preserves** the original bulk size of objects, whereas dilation grows them.

![[Assets/Figures/opening-closing-effects.svg]]

### 4.3 Worked Illustration (Disk SE)

For a bracket-like set $A$ and small disk $B$: (1) $A\ominus B$ keeps only where the disk fits (necks vanish); (2) $(A\ominus B)\oplus B=A\circ B$ regrows bodies to ~original size, deletions stay deleted, unreachable corners rounded; (3) $A\oplus B$ grows and closes gaps/notches; (4) $(A\oplus B)\ominus B=A\bullet B$ shrinks back but fills stay filled. Hence $A\circ B\subseteq A\subseteq A\bullet B$.

![[Assets/Figures/opening-closing-brackets.svg]]

### 4.4 Properties

| Property | Statement |
| :--- | :--- |
| Bounds | $A\circ B\subseteq A\subseteq A\bullet B$ |
| Idempotence | $(A\circ B)\circ B=A\circ B$; $(A\bullet B)\bullet B=A\bullet B$ |
| Duality | $(A\circ B)^c=A^c\bullet\hat{B}$; $(A\bullet B)^c=A^c\circ\hat{B}$ |
| Monotonicity | $A\subseteq C\Rightarrow A\circ B\subseteq C\circ B$ and $A\bullet B\subseteq C\bullet B$ |

Idempotence means one pass suffices (after opening, everything left already contains $B$). Duality pairs opening with closing **of the complement** using $\hat{B}$ (drop the reflection only for symmetric $B$).

### 4.5 Worked Example: Noisy Fingerprint

Thresholded fingerprint $A$ with light specks + dark ridge breaks; $B=3\times3$ square.

| Stage | Expression | Effect |
| :--- | :--- | :--- |
| 1 | $A\ominus B$ | delete specks, thin ridges (some break) |
| 2 | $(A\ominus B)\oplus B=A\circ B$ | regrow ridges; specks gone, some breaks remain |
| 3 | $(A\circ B)\oplus B$ | grow so broken ends touch |
| 4 | $[(A\circ B)\oplus B]\ominus B=(A\circ B)\bullet B$ | shrink back, keep the joins |

Opening-then-closing removes both noise types while preserving ridges. Order is a design choice: open first if light specks dominate, close first if dark holes/breaks dominate.

![[Assets/Figures/fingerprint-opening-closing.svg]]

### 4.6 Choosing SE Size

$B$ is a size threshold: **larger** than the noise to delete it, **smaller** than a real feature's narrowest part to keep it. The $13\times13$ size filter of [[#3.4 Size Filtering (Erode then Dilate)|3.4]] is an opening.

---

## 5. Hit-or-Miss Transform

### 5.1 Purpose and Composite Element

Responds to **shape**, not size: locates positions where a foreground pattern occurs together with a specified background pattern. Uses a pair $B=(B_1,B_2)$: $B_1$ = foreground template ("hit"), $B_2$ = background template ("miss"), **disjoint** ($B_1\cap B_2=\emptyset$). Commonly fix a window $W$ (e.g. $3\times3$) and set $B_2=W-B_1$.

### 5.2 Definition

$$A\circledast B=(A\ominus B_1)\cap(A^c\ominus B_2)$$

Two erosions intersected: $A\ominus B_1$ marks origins where the foreground template fits in $A$; $A^c\ominus B_2$ marks origins where the background template fits in $A^c$; the intersection keeps origins where **both** hold. The background test is essential: foreground-only erosion would also fire inside any larger blob containing $B_1$, so it cannot pin down exact shape/size. No new primitive is introduced — just erosion on $A$ and on $A^c$ plus intersection.

### 5.3 Worked Example

$A$ = several solid rectangles of different sizes; $W=3\times3$; $B_1$ = small cross; $B_2=W-B_1$ = four corner cells.

| Panel | Quantity | Shows |
| :---: | :--- | :--- |
| (a),(b) | $A$, $B_1$ | input rectangles; foreground cross |
| (c) | $A\ominus B_1$ | fires inside every rectangle big enough to contain the cross |
| (d),(e) | $A^c$, $B_2$ | background; corner template |
| (f) | $A^c\ominus B_2$ | fails deep inside any rectangle |
| (g) | intersection | only origins whose $3\times3$ neighbourhood equals the template exactly |

Too-big rectangles fail (f); too-small fail (c); only the exact target survives (g).

![[Assets/Figures/hit-or-miss-panels.svg]]

> [!warning] Disjointness
> If $B_1$ and $B_2$ overlap, no pixel can be both foreground and background, so the transform is identically empty. Build $B_2=W-B_1$ or check disjointness.

### 5.4 Tutorial Exercise: Locating Character "T" in "UTK" (Question 7 / Q19)

> [!question] Question 7 — Hit-or-Miss on `"UTK"` with Template `"T"`
> Sketch the result of applying the hit-or-miss transform to the image `"UTK"` using template `"T"`. State your border and origin choice.
>
> > [!example]- Solution
> > 1. Surround `"T"` with a **1-pixel background border** to form window $W$, giving $B_1 = \text{``T''}$ and $B_2 = W - B_1$ (without the background border, `"T"` could still match inside thicker strokes).
> > 2. Place the **origin** at the horizontal/vertical midpoint of the sub-image (inside the vertical stem of `"T"`).
> > 3. The hit-or-miss output is a **single point** at the exact location of `"T"`'s origin. Because the origin lies inside `"T"`, running **connected-component extraction** seeded at that hit pixel recovers the full `"T"` character.
> >
> > ![[Assets/Figures/tutorial-q7-hit-or-miss-utk.svg]]

### 5.5 Uses

Shape/corner/endpoint detection; pruning/thinning skeletons via template families; locating a known object of known size (the background test fixes scale, distinguishing it from larger look-alikes).

---

## 6. Basic Morphological Algorithms

Iterative procedures: start from a seed, grow by repeated dilation **clipped by an intersection** so growth stays in a prescribed region. They differ only in constraint and seed.

| Algorithm | Iteration | Constraint | Seed $X_0$ | Stop | Answer |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Region filling | $X_k=(X_{k-1}\oplus B)\cap A^c$ | background | point in hole | $X_k=X_{k-1}$ | $X_k\cup A$ |
| Connected components | $X_k=(X_{k-1}\oplus B)\cap A$ | foreground | point in blob | $X_k=X_{k-1}$ | $X_k$ |
| Boundary | not iterative | — | — | — | $\beta(A)=A-(A\ominus B)$ |

The intersection is the whole trick: dilation alone floods the image; clipping to $A^c$ or $A$ confines growth to one hole or one blob. Convergence is guaranteed ($X_{k-1}\subseteq X_k$, bounded by the constraint).

#### Interactive Algorithm Stepper

Step through region filling and connected-component extraction, or switch to hit-or-miss mode to inspect $B_1$, $B_2$, the two erosions, and their intersection.

```dataviewjs
const p = "Assets/Simulators/morphology-algorithms.html";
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

### 6.1 Boundary Extraction

$\beta(A)=A-(A\ominus B)$: erosion peels a layer of thickness set by $B$; subtracting leaves that layer. $3\times3$ square/cross gives a **1-pixel** boundary; larger $B$ gives a thicker band. Purely set-based (no gradients/thresholds).

![[Assets/Figures/boundary-extraction-grid.svg]]

![[Assets/Figures/boundary-extraction-profile.svg]]

### 6.2 Region Filling (Hole Filling)

$X_0=p$ (a point **inside a closed boundary's hole**); $X_k=(X_{k-1}\oplus B)\cap A^c$; stop at $X_k=X_{k-1}$; result $X_k\cup A$. Grow one pixel per step (cross SE), clip to background so growth spreads through the hole but cannot cross the foreground boundary; union with $A$ to plug the hole.

![[Assets/Figures/region-filling-iterations.svg]]

> [!warning] Seed, Closed Boundary, and Why Cross SE Beats 3×3 Square
> - A seed on the foreground or outside fills the wrong region; a one-pixel gap in the boundary lets the fill leak out.
> - **All-ones $3\times 3$ SE trap:** If the boundary $A$ has **diagonal steps** (an 8-connected boundary like the one above), using a $3\times 3$ **square of all 1s** dilates diagonally across the 1-pixel boundary and **floods the entire image**. An all-ones square SE only works when all boundaries are strictly horizontal and vertical.

### 6.3 Extraction of Connected Components

$X_0=p$ (a point **in the blob**); $X_k=(X_{k-1}\oplus B)\cap A$; stop at $X_k=X_{k-1}$; then $X_k$ **is** the component. Same loop as filling but clipped to foreground. SE choice fixes connectivity: $3\times3$ **cross** = 4-connectivity; $3\times3$ **square** = 8-connectivity.

![[Assets/Figures/connected-components-iterations.svg]]

> [!tip] One Loop, Two Uses
> Filling grows in $A^c$ from a hole seed and returns $X_k\cup A$; components grow in $A$ from a foreground seed and return $X_k$.

### 6.4 Worked Application: Bone Fragments in an X-ray

(1) Threshold the X-ray to binary bright regions; (2) erode with $5\times5$ square to delete tiny specks (size filter); (3) extract connected components and count pixels; (4) classify by size.

| Comp | px | | Comp | px | | Comp | px |
| :---: | :---: | :--- | :---: | :---: | :--- | :---: | :---: |
| 01 | 11 | | 06 | 1 | | 11 | 11 |
| 02 | 9 | | 07 | 1 | | 12 | 9 |
| 03 | 9 | | 08 | 743 | | 13 | 9 |
| 04 | 39 | | 09 | 7 | | 14 | 674 |
| 05 | 133 | | 10 | 11 | | 15 | 85 |

Dominant components 08 (743) and 14 (674) are the long bones; 05 (133), 15 (85) smaller fragments; 1–11 px are noise discarded by a size threshold. Eroding first keeps the component list short and meaningful.

![[Assets/Figures/xray-bone-fragments.svg]]

### 6.5 Exercise: Reading a Cleaning Pipeline (Question 3 / Problem 9.17)

Let $B$ be a disk SE just large enough to enclose each noise speck, and trace the four-step sequence $C = A\ominus B$, $D = C\oplus B = A\circ B$, $E = D\oplus B$, $F = E\ominus B = (A\circ B)\bullet B$:

| Change | Operator | Why |
| :--- | :--- | :--- |
| light specks outside vanish | opening | specks cannot contain SE |
| sharp convex corners rounded | opening | SE cannot reach outer corners |
| dark holes shrink/vanish | closing | dilation grows into hole; erosion keeps it |
| narrow notches/gaps plugged | closing | dilation bridges; erosion keeps bridge |
| bulk size ~unchanged | both | second step restores size |

![[Assets/Figures/problem-9-17-panels.svg]]

> [!tip] Reading Before/After
> Ask: was material removed (opening/erosion) or added (closing/dilation), and was it light-on-dark (foreground) or dark-on-light (holes)? Opening acts on light noise/outer corners; closing on dark noise/inner corners.

### 6.6 Exercise: Separating Round Particles (Question 9 / Problem 9.36)

**Problem.** All particles are equal-size round disks; some overlap in groups of $\ge2$. Produce three images: (a) particles merged with the image boundary; (b) overlapping particles; (c) non-overlapping particles. Let $A$ = thresholded particles, $D$ = a disk equal to one particle.

- **(a) Border-connected:** Seed the component loop at the border ($X_0=A\cap\partial(\text{image})$, $X_k=(X_{k-1}\oplus B)\cap A$ to convergence). *Tutorial variant:* pad/color the image border foreground, extract the connected component starting from a border pixel, then subtract the added border.
- **(b) Overlapping groups:** Erode $A$ by $D$: an isolated single disk shrinks to **one point**; an overlap leaves **more than one point / a connected residue**. Reconstruct each residue within $A$ and keep blobs whose residue exceeds a single point (or compute $A - (\text{(a)} \cup \text{(c)})$).
- **(c) Isolated single disks:** $A-\text{(a)}-\text{(b)}$, or apply hit-or-miss with a single-disk template surrounded by a background border (then reconstruct via connected components / dilation by $D$).

> [!warning] Assumption
> (b) relies on all particles being identical disks and overlaps being proper; varying sizes would break the single-disk size reference.

![[Assets/Figures/problem-9-36-particles.svg]]

### 6.7 Practical Pipelines (Tutorial Questions 11–13)

> [!question] Question 11 — Background Replacement (Morning Sky → Night Sky)
> Propose a pipeline to replace the morning sky background of a street photo with a night sky image.
>
> ```mermaid
> flowchart LR
>     IN["Morning street image"] --> SEG["Threshold bright/sky region<br/>(RGB / HSV sky mask M₀)"]
>     SEG --> MORPH["Opening (remove specks)<br/>+ Closing / Fill (plug wires)"]
>     MORPH --> CC["Keep top-border<br/>connected component M"]
>     CC --> COMP["Composite:<br/>M·Night + (1−M)·Morning"]
> ```
>
> > [!example]- Pipeline Steps
> > 1. **Segment sky:** Threshold high-brightness / low-saturation (or blue-channel) pixels to build an initial binary sky mask $M_0$.
> > 2. **Morphological cleanup:** Apply **opening** to delete isolated bright specks on buildings/cars, then **closing** (or hole filling) to bridge thin overhead wires and gaps inside the sky mask.
> > 3. **Spatial filtering:** Extract connected components touching the **top image border** so bright patches on the street are excluded.
> > 4. **Composite:** Blend $\text{Output} = (M \odot I_{\text{night}}) + ((1 - M) \odot I_{\text{morning}})$ (optionally feathering the mask boundary with a small blur).

> [!question] Question 12 — Coin Counting & Highlighting (50 vs. 25)
> Design a pipeline to highlight large coins (value `50`) in red, small coins (value `25`) in blue, and compute the total money. How would you generalize it to mixed colored coins on a white background?
>
> ```mermaid
> flowchart LR
>     C1["Grayscale + Otsu threshold"] --> C2["Fill holes + Opening<br/>(clean solid disks)"]
>     C2 --> C3["Erode / Open by SE<br/>between r₂₅ and r₅₀"]
>     C3 --> C4["Large coins (50):<br/>β(L) → red outline"]
>     C2 --> C5["Small coins (25) = All − Large:<br/>β(S) → blue outline"]
>     C4 --> SUM["Total = 50·N₅₀ + 25·N₂₅"]
>     C5 --> SUM
> ```
>
> > [!example]- Pipeline Steps & Generalization
> > 1. **Binarize & clean:** Threshold the grayscale image, run **region/hole filling** so embossed coin faces become solid disks, and apply a small **opening** to remove background noise.
> > 2. **Separate by size:** Apply **erosion** (or opening) with a disk SE larger than a `25`-coin and smaller than a `50`-coin → only `50`-coins survive (reconstruct via connected components / dilation). Subtract from the full coin mask to get `25`-coins. (Equivalently, label connected components and threshold area.)
> > 3. **Highlight & sum:** Use **boundary extraction** $\beta(A) = A - (A\ominus B)$ (dilated slightly for visibility) to draw red rings on `50`-coins and blue rings on `25`-coins, then sum $50\cdot N_{50} + 25\cdot N_{25}$.
> > 4. **Generalization (mixed colored coins on a white background):**
> >    - **Invert** thresholding (coins are darker than the white background, or combine luminance + saturation so bright silver highlights aren't missed) and fill holes.
> >    - If coins touch, separate them using **distance transform + watershed** (or repeated erosion).
> >    - Classify each coin using **both size (area/radius) AND color** (e.g., HSV hue/saturation separates copper pennies from silver dimes/nickels/quarters).

> [!question] Question 13 — Leaf Shape Matching via Binary Similarity Score
> Given 5 training leaf images and 1 test leaf image, design an algorithm that outputs a numerical similarity score for each training leaf and picks the closest match.
>
> ```mermaid
> flowchart LR
>     L1["Convert RGB → Gray → Threshold<br/>(leaf = 1, background = 0)"] --> L2["Morphological cleanup (optional)<br/>+ Resize test to train shape"]
>     L2 --> L3["Pixel-wise intersection<br/>Iᵢ = Trainᵢ ∩ Test"]
>     L3 --> L4["Count intersection pixels cᵢ<br/>Score = cᵢ / |Test| (or IoU)"]
>     L4 --> L5["Pick argmaxᵢ Score(i)"]
> ```
>
> > [!example]- Algorithm Steps (Tutorial 8 Solution)
> > 1. Convert each color image to grayscale and threshold to binary (leaf = `255`/`1`, background = `0`; morphological closing/opening can clean ragged edges or stem gaps).
> > 2. Resize the testing mask to the same dimensions as the training masks (optionally align bounding boxes).
> > 3. Compute the pixel-wise **intersection** between the test mask and each of the 5 training masks.
> > 4. Count the foreground pixels $c_i$ in each intersection.
> > 5. Compute similarity score: $\text{similarity}_i = \frac{c_i}{\text{foreground pixels in test image}}$ (note: using **IoU** $\frac{c_i}{|\text{Train}_i \cup \text{Test}|}$ or **Dice** $\frac{2c_i}{|\text{Train}_i|+|\text{Test}|}$ prevents an oversized training leaf from scoring artificially high).
> > 6. Select the training image with the highest similarity score (here, Training Sample #3).

---

## 7. Quick Reference and Pitfalls

### 7.1 Operator Summary

| Operator | Formula | Effect |
| :--- | :--- | :--- |
| Dilation | $A\oplus B=\{z\mid(\hat{B})_z\cap A\neq\emptyset\}$ | grow; fill small gaps |
| Erosion | $A\ominus B=\{z\mid(B)_z\subseteq A\}$ | shrink; delete small objects |
| Opening | $(A\ominus B)\oplus B$ | remove light specks, break bridges, round outer corners |
| Closing | $(A\oplus B)\ominus B$ | fill dark holes, join breaks, round inner corners |
| Hit-or-miss | $(A\ominus B_1)\cap(A^c\ominus B_2)$ | locate exact fg+bg pattern |
| Boundary | $A-(A\ominus B)$ | SE-thick contour |
| Region filling | $(X_{k-1}\oplus B)\cap A^c$, then $\cup A$ | plug hole from interior seed |
| Components | $(X_{k-1}\oplus B)\cap A$ | extract one blob from seed |

### 7.2 Duality / Reflection

$(A\ominus B)^c=A^c\oplus\hat{B}$; $(A\circ B)^c=A^c\bullet\hat{B}$; symmetric $B\Rightarrow\hat{B}=B$; $A\circ B\subseteq A\subseteq A\bullet B$; idempotence for opening/closing.

### 7.3 Pitfalls

> [!warning] Avoid
> - **Reflection:** dilation uses $\hat{B}$, erosion uses $B$; asymmetric SEs shift/mis-shape if forgotten.
> - **Origin outside $B$:** $A\ominus B \subseteq A$ only holds when $0\in B$; an external origin shifts the output outside $A$.
> - **Mixed elements** are not opening/closing; $A$ is not restored.
> - **Border conventions** (ignore/pad 0/pad 1) change edge results; state them.
> - **SE size:** larger than a feature deletes/merges it; smaller than noise fails to remove noise.
> - **Successive dilation:** does not fill the whole plane unless $B$ spans both horizontal and vertical directions.
> - **Hit-or-miss:** $B_1,B_2$ must be disjoint or result is empty; include a background border around $B_1$.
> - **Seeds & connectivity:** filling needs an interior seed + closed boundary (use **cross SE**, not $3\times 3$ all-ones, on diagonal boundaries or it leaks out!); components need a seed in the blob.
> - **Constraint direction:** filling $\cap A^c$, components $\cap A$; swapping floods or empties.
> - **Iteration:** opening/closing converge in one pass; filling/components need repeats until $X_k=X_{k-1}$.
> - **Non-invertible:** erosion can disconnect, dilation can merge; the opposite operation alone does not undo them.

### 7.4 Workflow & Tool Selection

Clean with **opening then closing**, then measure/locate with **boundary, region filling, connected components, hit-or-miss**. Every tool is dilation + erosion combined with intersection, difference and complement.

```mermaid
flowchart TD
    Q["What do you need to do?"] --> NOISE["Remove noise / smooth"]
    Q --> FIND["Locate exact shape+size"]
    Q --> EXTRACT["Extract region or edge"]
    Q --> COUNT["Separate / count touching objects"]

    NOISE -->|light specks / thin bridges| OPEN["Opening: A ∘ B"]
    NOISE -->|dark holes / narrow breaks| CLOSE["Closing: A • B"]
    FIND -->|foreground + background template| HM["Hit-or-Miss: (A⊖B₁) ∩ (Aᶜ⊖B₂)"]
    EXTRACT -->|1-px outline| BND["Boundary: A − (A⊖B)"]
    EXTRACT -->|interior hole| FILL["Region Filling: (Xₖ₋₁⊕B) ∩ Aᶜ"]
    EXTRACT -->|single connected blob| CC["Connected Components: (Xₖ₋₁⊕B) ∩ A"]
    COUNT -->|equal-size disks| ERO_CNT["Erode by disk SE → count centers"]
```