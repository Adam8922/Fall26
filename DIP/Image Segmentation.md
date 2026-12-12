---
title: Image Segmentation - Point/Line/Edge Detection, Canny, and Thresholding (Digital Image Processing)
aliases:
  - Image Segmentation
  - Edge Detection
  - Canny Edge Detector
  - Thresholding
tags:
  - digital-image-processing
  - image-segmentation
  - point-detection
  - line-detection
  - edge-detection
  - gradient
  - sobel
  - prewitt
  - laplacian
  - gaussian-smoothing
  - canny
  - hysteresis-thresholding
  - thresholding
  - adaptive-thresholding
---

# Image Segmentation

> [!abstract] ملخص سريع للمحاضرة
> <div class="rtl-summary" dir="rtl" style="direction:rtl;text-align:right;unicode-bidi:plaintext">
>
> <p dir="rtl" style="direction:rtl;text-align:right">الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Image Segmentation</span> معناها إننا نقسّم الصورة لمناطق أو أجسام، وبنادي كل <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Pixel</span> <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Label</span> بيقول هو تابع لأنهي جزء. وغالبًا بتكون أول خطوة في أي نظام <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Computer Vision</span> أوتوماتيك. فيه طريقتين أساسيتين: <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Edge-based</span> (بندوّر على الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Discontinuity</span> في الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Intensity</span> عشان نلاقي الحدود) و<span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Region-based</span> (بنجمّع البيكسلات المتشابهة، زي الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Thresholding</span>).</p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b dir="ltr" style="direction:ltr;unicode-bidi:isolate">Point / Line Detection</b> — ماسكات 3×3 مجموع معاملاتها صفر: ماسك النقطة (8 في النص و −1 حواليه) وماسكات الخطوط (<span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Horizontal / Vertical / ±45°</span> وفيها معامل 2 في الاتجاه المفضّل). بنحسب الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">R</span> وبنقارن <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">|R|</span> بـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Threshold</span> (بين 7×255 و 8×255 للنقطة، وبين 5×255 و 6×255 للخط).</p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b dir="ltr" style="direction:ltr;unicode-bidi:isolate">Edge Detection</b> — الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Edge</span> هو تغيّر حاد في الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Intensity</span>. بالـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">First derivative</span> بنلاقي الحافة عند <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Local max/min</span>، وبالـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Second derivative</span> عند الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Zero-crossing</span>. الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">∇f = [Gx, Gy]</span>، المقدار <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">√(Gx² + Gy²)</span>، والاتجاه <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">tan⁻¹(Gy / Gx)</span>، والحافة دايمًا عمودية على الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Gradient</span>. الماسكات: <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Roberts / Prewitt / Sobel</span> (الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Sobel</span> أقوى ضد الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Noise</span>) و<span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Laplacian</span>.</p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b dir="ltr" style="direction:ltr;unicode-bidi:isolate">Noise & Gaussian Smoothing</b> — الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Derivatives</span> حساسة جدًا للـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Noise</span> (خصوصًا الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Second</span>)، فبنعمل <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Smoothing</span> بالـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Gaussian (σ)</span> الأول. وبالـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Derivative Theorem of Convolution</span> الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Smoothing + Derivative</span> بيبقوا <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Convolution</span> واحد مع <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Derivative of Gaussian</span> أو <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">LoG</span>. <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">σ</span> صغيرة = تفاصيل دقيقة، و<span dir="ltr" style="direction:ltr;unicode-bidi:isolate">σ</span> كبيرة = حواف كبيرة بس.</p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b dir="ltr" style="direction:ltr;unicode-bidi:isolate">Canny</b> — أربع خطوات: (1) <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Gaussian derivative filtering</span> (2) حساب الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Magnitude</span> والـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Orientation</span> (3) <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Non-maximum suppression</span> عشان الحافة تبقى <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Pixel</span> واحد في العرض (4) <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Hysteresis thresholding</span>: الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">High</span> يبدأ الحافة والـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Low</span> يكمّلها. وده بيحقق: <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Good detection / Good localization / Single response</span>.</p>
>
> <p dir="rtl" style="direction:rtl;text-align:right;margin:0.45em 0"><b dir="ltr" style="direction:ltr;unicode-bidi:isolate">Thresholding</b> — <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Region-based</span>: <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Threshold</span> واحد <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">T</span> لو الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Histogram</span> فيه <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Modes</span> اتنين، وأكتر من واحد (<span dir="ltr" style="direction:ltr;unicode-bidi:isolate">T₁, T₂</span>) لو أكتر. الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Global</span> بيستخدم <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">T</span> واحد للصورة كلها وبيفشل لو الإضاءة مش منتظمة، فنستخدم <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Adaptive</span> (نقسّم الصورة لـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Subimages</span> ولكل واحدة <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">T</span>)، وفي الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">Optimal</span> بنحط <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">T</span> في منطقة تداخل الـ <span dir="ltr" style="direction:ltr;unicode-bidi:isolate">pdfs</span> بتاعة المنطقتين عشان نقلّل الغلط.</p>
>
> </div>

## Contents

- [[#1. Foundations of Image Segmentation|1. Foundations of Image Segmentation]]
- [[#2. Point and Line Detection|2. Point and Line Detection]]
- [[#3. Edge Detection Fundamentals|3. Edge Detection Fundamentals]]
- [[#4. First-Derivative (Gradient) Operators|4. First-Derivative (Gradient) Operators]]
- [[#5. Second-Derivative Operator: The Laplacian|5. Second-Derivative Operator: The Laplacian]]
- [[#6. Noise and Gaussian Smoothing|6. Noise and Gaussian Smoothing]]
- [[#7. Canny Edge Detector|7. Canny Edge Detector]]
- [[#8. Region-Based Segmentation: Thresholding|8. Region-Based Segmentation: Thresholding]]
- [[#9. Quick Reference and Pitfalls|9. Quick Reference and Pitfalls]]

> [!warning] Notation
> $f(x,y)$ = gray level of the image at pixel $(x,y)$; $I$ = input image in the Canny pipeline. $z_1,\dots,z_9$ = gray levels in a $3\times3$ neighbourhood read row by row ($z_5$ = center). $R(x,y)$ = response of a mask centered at $(x,y)$; $T$ = threshold. $G_x, G_y$ = partial derivatives $\partial f/\partial x,\ \partial f/\partial y$; $\nabla f$ = gradient vector; $\nabla^2 f$ = Laplacian. $G_\sigma$ or $h_\sigma$ = Gaussian kernel with spread $\sigma$; $*$ (also drawn as $\star$) = convolution; $S$ = Gaussian-smoothed image with derivatives $S_x, S_y$. $p_1(z), p_2(z)$ = probability density functions of the gray level $z$ in two regions.
>
> **Axis convention warning:** in the derivative-theory sections $x$ runs **horizontally** and $y$ **vertically**; in tutorial Question 1 (and Question 3) the worked solutions use $x$ = **down the rows** and $y$ = **across the columns**. Always state which convention you use.

---

## 1. Foundations of Image Segmentation

### 1.1 What Segmentation Does

Segmentation **subdivides an image into its constituent regions or objects**: every pixel is given a **segment label** saying which region it belongs to. The goal is to find the groups of pixels that "go together". It is typically the **first step** of an automated computer-vision application, because later steps (measuring, recognising, counting) work on labelled regions instead of raw pixels.

![[Assets/Figures/segmentation-goal-tiger.svg]]

**Worked label example.** Pixels of the same connected object get the same label; the background keeps label 0.

$$\text{Input}=\begin{bmatrix}40&50&60&0&0\\50&50&40&0&0\\0&0&0&0&0\\0&0&0&50&80\\0&0&0&60&40\end{bmatrix}$$

$$\text{Segmented (labels)}=\begin{bmatrix}1&1&1&0&0\\1&1&1&0&0\\0&0&0&0&0\\0&0&0&2&2\\0&0&0&2&2\end{bmatrix}$$

The top-left block becomes object 1 and the bottom-right block becomes object 2.

**Segmentation vs. related outputs**

| Output | What each object gets |
| :--- | :--- |
| Object detection | a bounding box plus a class name (e.g. dog, dog, cat) |
| Instance segmentation | an exact pixel mask per object, each instance colored separately (the two dogs are different instances) |
| Full-scene labelling | every pixel of the scene (e.g. a street) colored by the kind of thing it belongs to |

![[Assets/Figures/segmentation-vs-detection.svg]]

### 1.2 The Two Families of Algorithms

| Family | Principle | Main tool |
| :--- | :--- | :--- |
| **Discontinuity of intensity** (edge-based) | use the **boundaries** between regions, i.e. places where intensity changes abruptly | point / line / edge detection |
| **Similarity of intensity** (region-based) | use **similarity among pixels** to partition the image according to predefined criteria | thresholding |

Discontinuities come in three kinds: **points**, **lines**, and **edges**. They are found with derivatives: the **first derivative** (gradient) or the **second derivative** (Laplacian).

```mermaid
flowchart TD
    SEG["Image segmentation"] --> EDGE["Discontinuity of intensity (edge-based)"]
    SEG --> REG["Similarity of intensity (region-based)"]
    EDGE --> PT["Point detection"]
    EDGE --> LN["Line detection"]
    EDGE --> ED["Edge detection"]
    ED --> D1["First derivative: gradient (Roberts, Prewitt, Sobel)"]
    ED --> D2["Second derivative: Laplacian / LoG"]
    ED --> CAN["Canny: smoothing, gradient, NMS, hysteresis"]
    REG --> TH["Thresholding: global, adaptive, optimal"]
```

---

## 2. Point and Line Detection

### 2.1 Point Detection

An **isolated point** is a pixel whose gray level differs strongly from all its neighbours. It is detected with a $3\times3$ mask whose center coefficient is $8$ and whose eight neighbours are $-1$ (the opposite-sign version, $+1$ around a center of $-8$, behaves the same because the absolute value is used):

$$\begin{bmatrix}-1&-1&-1\\-1&8&-1\\-1&-1&-1\end{bmatrix}$$

With $z_1..z_9$ the gray levels under the mask, the response is $R = 8z_5-\sum_{i\neq5}z_i$, i.e. the sum of differences between the center and each neighbour. The coefficients sum to **zero**, so flat areas give $R=0$. A point is declared at the mask center when $|R|$ reaches a threshold $T$:

$$g(x,y)=\begin{cases}1 & \text{if } |R(x,y)|\ge T\\ 0 & \text{otherwise}\end{cases}$$

For 8-bit images the largest possible response is $8\times255$ (a bright point on a zero background), so $T$ is chosen **between $7\times255$ and $8\times255$** to keep only strongly isolated points.

**Examples.** (1) A gray-scale image with a nearly invisible isolated black point in the dark-gray area of one quadrant: the mask output is almost entirely dark, and the point stands out after thresholding. (2) An X-ray image: the mask response is mostly low-level texture, and thresholding leaves a single detected point.

![[Assets/Figures/point-detection-examples.svg]]

### 2.2 Line Detection

Line detection uses four $3\times3$ masks, one per direction. In each mask the **preferred direction** carries the larger coefficient $2$ and everything else is $-1$. The coefficients of each mask sum to **zero**, so areas of constant intensity respond with $0$.

| Horizontal | $+45^\circ$ | Vertical | $-45^\circ$ |
| :---: | :---: | :---: | :---: |
| $\begin{bmatrix}-1&-1&-1\\2&2&2\\-1&-1&-1\end{bmatrix}$ | $\begin{bmatrix}-1&-1&2\\-1&2&-1\\2&-1&-1\end{bmatrix}$ | $\begin{bmatrix}-1&2&-1\\-1&2&-1\\-1&2&-1\end{bmatrix}$ | $\begin{bmatrix}2&-1&-1\\-1&2&-1\\-1&-1&2\end{bmatrix}$ |

Procedure: apply the mask of the direction of interest, take $|R|$, and keep pixels with $|R|\ge T$. The strongest possible response is $6\times255$ (three coefficients of $2$ covering 255-valued pixels), so $T$ is set **between $5\times255$ and $6\times255$**.

**Example (wire-bond mask).** A binary image of a chip with a central square, thin radiating wires, and border pads is processed with the $-45^\circ$ detector. The absolute response lights up along wires and pad edges oriented at $-45^\circ$; after thresholding only a few diagonal wire segments remain.

![[Assets/Figures/line-detection-wire-bond.svg]]

### 2.3 Tutorial Exercise: Detecting 1-Pixel Breaks in Lines (Question 2)

> [!question] Question 2 — Masks for 1-Pixel Breaks
> A binary image contains straight lines oriented horizontally, vertically, and at $\pm45^\circ$. Give a set of $3\times3$ masks that can detect **1-pixel breaks** in these lines. Assume line intensity $=1$ and background intensity $=0$.
>
> > [!example]- Solution
> > A break is a **$0$ pixel sitting between two $1$ pixels along the line direction**. So each mask puts $+1$ on the two neighbours along its direction, $-2$ on the center, and $0$ elsewhere (coefficients sum to zero):
> >
> > | Horizontal | Vertical | $+45^\circ$ | $-45^\circ$ |
> > | :---: | :---: | :---: | :---: |
> > | $\begin{bmatrix}0&0&0\\1&-2&1\\0&0&0\end{bmatrix}$ | $\begin{bmatrix}0&1&0\\0&-2&0\\0&1&0\end{bmatrix}$ | $\begin{bmatrix}0&0&1\\0&-2&0\\1&0&0\end{bmatrix}$ | $\begin{bmatrix}1&0&0\\0&-2&0\\0&0&1\end{bmatrix}$ |
> >
> > - **Centered on a pixel of an unbroken 3-pixel segment** in the mask's direction: $1-2+1=0$.
> > - **Centered on the 1-pixel gap** of a 3-pixel segment in that direction: center is $0$, neighbours are $1$ and $1$, so the response is $+2$.
> >
> > A response of $+2$ therefore flags a one-pixel break in the direction favored by that mask.
> >
> > ![[Assets/Figures/break-detection-masks.svg]]

#### Interactive Point and Line Mask Playground

Paint the grid, choose a point, line or break mask, then move $T$. Click any pixel to see its response worked out.

```dataviewjs
const p = "Assets/Simulators/segmentation-masks.html";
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

## 3. Edge Detection Fundamentals

### 3.1 Edges and Edge Models

An **edge** corresponds to a **sharp change of intensity**. Two idealised models are used:

| Model | Gray-level profile along a horizontal line | Meaning |
| :--- | :--- | :--- |
| **Ideal digital edge** | instant step from one level to another | perfectly sharp transition |
| **Ramp edge** | gradual rise over several pixels | a blurred edge; the ramp slope reflects how blurred it is |

![[Assets/Figures/edge-models-step-ramp.svg]]

### 3.2 What Derivatives Do at an Edge

Take a vertical edge between a dark and a lighter region whose profile is a ramp. Reading the profile left to right:

| Part of profile | Gray level | First derivative | Second derivative |
| :--- | :--- | :--- | :--- |
| flat before the ramp | constant | $0$ | $0$ |
| start of ramp | begins rising | jumps to a positive plateau | positive spike |
| along the ramp | rises steadily | constant (plateau) | $0$ |
| end of ramp | levels off | returns to $0$ | negative spike |
| flat after the ramp | constant | $0$ | $0$ |

This gives two detection rules:

| Detector | Edge is located at |
| :--- | :--- |
| **First derivative (gradient)** | a **local maximum or local minimum** of the first derivative (peak of its magnitude) |
| **Second derivative (Laplacian)** | a **zero-crossing** of the second derivative (it flips from positive to negative across the edge) |

![[Assets/Figures/ramp-edge-derivatives.svg]]

#### Interactive 1D Edge Profile and Derivatives

Change the ramp width and add noise, then raise the smoothing $\sigma$ and watch the peak and zero-crossing recover.

```dataviewjs
const p = "Assets/Simulators/segmentation-edge-1d.html";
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

## 4. First-Derivative (Gradient) Operators

### 4.1 Partial Derivatives and the Gradient

The change of intensity along $x$ is measured by the difference filter $[-1\ \ 1]$. The matching filter for $y$ is the same pair arranged vertically, as $\begin{bmatrix}-1\\1\end{bmatrix}$ or $\begin{bmatrix}1\\-1\end{bmatrix}$ depending on convention (the sign choice only flips the sign of the result). The $x$-derivative image responds to intensity changes along $x$ (vertical structures), and the $y$-derivative image to changes along $y$ (horizontal structures).

![[Assets/Figures/partial-derivatives-tiger.svg]]

Combining both components gives the **gradient vector**:

$$\nabla f=\begin{bmatrix}G_x\\G_y\end{bmatrix}=\begin{bmatrix}\dfrac{\partial f}{\partial x}\\[2mm]\dfrac{\partial f}{\partial y}\end{bmatrix}$$

| Quantity | Formula | Meaning |
| :--- | :--- | :--- |
| Magnitude (edge strength) | $\|\nabla f\|=\sqrt{\left(\frac{\partial f}{\partial x}\right)^2+\left(\frac{\partial f}{\partial y}\right)^2}$ | how sharp the intensity change is |
| Direction | $\theta=\tan^{-1}\!\left(\dfrac{\partial f/\partial y}{\partial f/\partial x}\right)$ | orientation of the edge **normal** |
| Cheap approximation | $\|G_x\|+\|G_y\|$ | avoids the square root |

The gradient points in the direction of **maximal growth from black to white** (the most rapid increase in intensity). The **edge direction is perpendicular** to the gradient direction: purely horizontal change gives $\nabla f=[\partial f/\partial x,\ 0]$, purely vertical change gives $[0,\ \partial f/\partial y]$, and a diagonal change gives both components nonzero with angle $\theta$.

![[Assets/Figures/gradient-direction-examples.svg]]

### 4.2 Tutorial Exercise: Gradient Magnitude and Edge Orientation (Question 1)

> [!question] Question 1 — Gradient at Pixel [3, 3]
> For the gray-scale image below (pixels indexed as [row, column]), compute the gradient magnitude and orientation at pixel $[3,3]$. Use the filter $[-1,\ 1]$, with its **positive part assigned to the pixel at which the gradient is computed**. If $[3,3]$ lies on an edge, what is the orientation of the edge there?
>
> | | 1 | 2 | 3 | 4 | 5 |
> | :---: | :---: | :---: | :---: | :---: | :---: |
> | **1** | 100 | 111 | 97 | 100 | 105 |
> | **2** | 107 | 111 | 107 | 105 | 115 |
> | **3** | 117 | 100 | **117** | 110 | 128 |
> | **4** | 111 | 105 | 111 | 120 | 122 |
> | **5** | 100 | 110 | 100 | 110 | 100 |
>
> > [!example]- Solution
> > **Convention (from the worked sketch):** $x$ runs **down the rows**, $y$ runs **across the columns**. With the positive filter part on the current pixel, each derivative is "current pixel minus previous pixel" along that axis.
> >
> > 1. $\dfrac{\partial f}{\partial x}=f[3,3]-f[2,3]=117-107=10$
> > 2. $\dfrac{\partial f}{\partial y}=f[3,3]-f[3,2]=117-100=17$
> > 3. Magnitude $=\sqrt{10^2+17^2}=\sqrt{389}\approx 19.72$
> > 4. Gradient direction $\theta=\tan^{-1}\!\left(\dfrac{17}{10}\right)\approx 59.53^\circ$
> > 5. The edge is perpendicular to the gradient, so its orientation is $59.53^\circ+90^\circ=\mathbf{149.53^\circ}$ (same angle convention).
> >
> > ![[Assets/Figures/q1-gradient-edge-directions.svg]]

### 4.3 Roberts, Prewitt, and Sobel Masks

These operators approximate the two derivative components with small masks. The first mask of each pair measures change down the image (it responds to horizontal edges) and the second measures change across the image (it responds to vertical edges); for the diagonal versions, the pair responds to the two diagonal orientations. In a $3\times3$ neighbourhood the masks are centered on $z_5$.

**Roberts ($2\times2$):** the magnitude is the sum of absolute values of the two filter results,
$$\text{mag}=|\text{first filter result}|+|\text{second filter result}|$$

| Roberts mask 1 | Roberts mask 2 |
| :---: | :---: |
| $\begin{bmatrix}-1&0\\0&1\end{bmatrix}$ | $\begin{bmatrix}0&-1\\1&0\end{bmatrix}$ |

**Prewitt ($3\times3$):**

| Direction | Mask 1 | Mask 2 |
| :--- | :---: | :---: |
| Horizontal / vertical edges | $\begin{bmatrix}-1&-1&-1\\0&0&0\\1&1&1\end{bmatrix}$ | $\begin{bmatrix}-1&0&1\\-1&0&1\\-1&0&1\end{bmatrix}$ |
| Diagonal edges | $\begin{bmatrix}0&1&1\\-1&0&1\\-1&-1&0\end{bmatrix}$ | $\begin{bmatrix}-1&-1&0\\-1&0&1\\0&1&1\end{bmatrix}$ |

**Sobel ($3\times3$):**

| Direction | Mask 1 | Mask 2 |
| :--- | :---: | :---: |
| Horizontal / vertical edges | $\begin{bmatrix}-1&-2&-1\\0&0&0\\1&2&1\end{bmatrix}$ | $\begin{bmatrix}-1&0&1\\-2&0&2\\-1&0&1\end{bmatrix}$ |
| Diagonal edges | $\begin{bmatrix}0&1&2\\-1&0&1\\-2&-1&0\end{bmatrix}$ | $\begin{bmatrix}-2&-1&0\\-1&0&1\\0&1&2\end{bmatrix}$ |

Sobel differs from Prewitt only by the extra weight $2$ on the center row/column. That weighting makes Sobel a **combined Gaussian-like smoothing plus differentiation**, so it is **more resistant to noise**. All masks sum to zero (flat regions give $0$).

![[Assets/Figures/gradient-masks-3x3.svg]]

#### Interactive Gradient Operator Explorer

Compare operators on the same image. The *Question 1* preset reproduces the worked values of [[#4.2 Tutorial Exercise: Gradient Magnitude and Edge Orientation (Question 1)|4.2]]. As there, $x$ runs down the rows.

```dataviewjs
const p = "Assets/Simulators/segmentation-gradient.html";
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

### 4.4 Tutorial Exercise: Prewitt Gradient of a Rectangle (Question 3)

> [!question] Question 3 — Gradient Magnitude of a Rectangle
> The rectangle in the binary image below is $m\times n$ pixels. What does the magnitude of the gradient look like using the approximation $\text{Grad}(x,y)=|G_x|+|G_y|$, with $G_x$ and $G_y$ obtained from the Prewitt operators? Show all the relevant different pixel values in the gradient image.
>
> ![[Assets/Figures/q3-white-rectangle-on-black.svg]]
>
> > [!example]- Solution
> > **Setup.** Rectangle intensity $255$, background $0$; rectangle occupies rows $1..n$ and columns $1..m$, and we compute the response on the rectangle plus a 1-pixel margin (rows/columns $0..n+1$ and $0..m+1$). Assume $m,n\ge3$. Convolution instead of correlation would only flip signs, which the absolute value removes.
> >
> > - $G_x$ uses $\begin{bmatrix}-1&-1&-1\\0&0&0\\1&1&1\end{bmatrix}$ (sum of three pixels below minus three pixels above) and responds to the **top and bottom** edges.
> > - $G_y$ uses $\begin{bmatrix}-1&0&1\\-1&0&1\\-1&0&1\end{bmatrix}$ and responds to the **left and right** edges.
> >
> > **$G_x$:** a window straddling the top edge contains 1, 2, or 3 rectangle pixels in the row below, giving the pattern $255\cdot[1,2,3,\dots,3,2,1]$ across the columns. This appears in the **first two rows** (positive), the **last two rows** carry the same pattern with a **negative** sign, and all rows in between are $0$ (rectangle pixels cancel).
> >
> > $$G_x=255\begin{bmatrix}1&2&3&\cdots&3&2&1\\1&2&3&\cdots&3&2&1\\0&0&0&\cdots&0&0&0\\\vdots&&&&&&\vdots\\0&0&0&\cdots&0&0&0\\-1&-2&-3&\cdots&-3&-2&-1\\-1&-2&-3&\cdots&-3&-2&-1\end{bmatrix}$$
> >
> > **$G_y$:** the same idea rotated: the **first two columns** hold $255\cdot[1,2,3,\dots,3,2,1]^T$, the **last two columns** hold its negative, and the columns in between are $0$.
> >
> > **Combining** $\text{Grad}=|G_x|+|G_y|$ (only a 2-pixel-thick frame around the border is nonzero: the outer ring just outside the rectangle and the first ring inside it):
> >
> > | Value | Where it occurs |
> > | :---: | :--- |
> > | $2\times255=510$ | the four outermost corners of the frame |
> > | $3\times255=765$ | along the straight parts of the frame (top, bottom, left, right bands) and at the pixels beside each corner |
> > | $4\times255=1020$ | the four corner pixels of the rectangle itself |
> > | $0$ | the rectangle interior and the far background |
> >
> > Top-left corner of the result: $255\begin{bmatrix}2&3&3&\cdots\\3&4&3&\cdots\\3&3&0&\cdots\\\vdots&\vdots&\vdots&\end{bmatrix}$, mirrored at the other three corners.
> >
> > ![[Assets/Figures/q3-prewitt-grad-matrices.svg]]

---

## 5. Second-Derivative Operator: The Laplacian

The **Laplacian** is the sum of the second derivatives along both axes:

$$\nabla^2 f=\frac{\partial^2 f}{\partial x^2}+\frac{\partial^2 f}{\partial y^2}$$

It is implemented with a single mask. Two versions are used:

| 4-neighbour Laplacian | 8-neighbour Laplacian |
| :---: | :---: |
| $\begin{bmatrix}0&-1&0\\-1&4&-1\\0&-1&0\end{bmatrix}$ | $\begin{bmatrix}-1&-1&-1\\-1&8&-1\\-1&-1&-1\end{bmatrix}$ |

An edge is located at a **zero-crossing** of the Laplacian response (see [[#3.2 What Derivatives Do at an Edge|3.2]]). Note that the 8-neighbour Laplacian mask has exactly the same coefficients as the point-detection mask of [[#2.1 Point Detection|2.1]].

> [!note] Laplacian vs. Laplacian of Gaussian
> The plain Laplacian mask has no smoothing. When it is combined with Gaussian smoothing it becomes the **Laplacian of Gaussian (LoG)** treated in [[#6.3 Derivative Theorem of Convolution and the LoG|6.3]]; this is the version that is robust to noise.

---

## 6. Noise and Gaussian Smoothing

### 6.1 Derivatives Amplify Noise

Derivative-based edge detectors are **extremely sensitive to noise**. For a ramp edge corrupted by Gaussian noise of mean $0$ and standard deviation $\sigma=0,\ 0.1,\ 1.0,\ 10.0$, the first-derivative profile quickly loses its clean plateau and the second-derivative profile degrades even faster, until neither shows the edge clearly.

![[Assets/Figures/ramp-edge-noise.svg]]

**Consequence:** image **smoothing should be considered before using derivatives** whenever noise is likely.

### 6.2 Smoothing with a Gaussian

The Gaussian function used as a smoothing kernel is

$$h_\sigma(u,v)=\frac{1}{2\pi\sigma^2}\,e^{-\frac{u^2+v^2}{2\sigma^2}}$$

where $(u,v)$ are coordinates relative to the kernel center and $\sigma$ is the **spread / scale / width** of the Gaussian. **Larger $\sigma$ = wider kernel = smoother (blurrier) image.**

1D demonstration: a noisy step signal $f$ is convolved with a Gaussian kernel $g$; the result $f*g$ is a smooth, nearly noise-free step, and its derivative $\frac{d}{dx}(f*g)$ is a single clean bump located at the step.

![[Assets/Figures/smoothing-then-differentiating.svg]]

> [!todo] Figure placeholder — Effect of $\sigma$ on blur
> Three versions of the same gray-scale animal photo (original, moderately blurred, strongly blurred), each with a small image of its Gaussian kernel below it (tiny dot, medium blob, large blob), joined by "…" between the last two.

### 6.3 Derivative Theorem of Convolution and the LoG

Smoothing and then differentiating is the same as **convolving once with the derivative of the Gaussian**:

$$\frac{\partial}{\partial x}(h\star f)=\left(\frac{\partial}{\partial x}h\right)\star f\qquad\qquad \frac{\partial^2}{\partial x^2}(h\star f)=\left(\frac{\partial^2}{\partial x^2}h\right)\star f$$

where $h$ is the Gaussian kernel, $f$ the signal, and $\star$ convolution. So the smoothing step and the derivative step merge into one precomputed kernel.

| Kernel | Shape (1D) | Response to a step edge |
| :--- | :--- | :--- |
| **Derivative of Gaussian** $\frac{\partial}{\partial x}h$ | one positive lobe followed by one negative lobe | a single **peak** at the edge (find the maximum) |
| **Laplacian of Gaussian (LoG)** $\frac{\partial^2}{\partial x^2}h$ | negative center flanked by two positive lobes | a positive lobe then a negative lobe, **crossing zero** at the edge |

In 2D the three filters are the Gaussian $h_\sigma(u,v)$, the derivative of Gaussian $\frac{\partial}{\partial x}h_\sigma(u,v)$ (and likewise $\frac{\partial}{\partial y}$: a positive bump next to a negative bump, one for each axis), and the LoG $\nabla^2h_\sigma(u,v)$, a rotationally symmetric filter with a sharp central lobe of one sign surrounded by a ring of the opposite sign. Here $\nabla^2$ is the Laplacian operator $\nabla^2 f=\frac{\partial^2 f}{\partial x^2}+\frac{\partial^2 f}{\partial y^2}$ from [[#5. Second-Derivative Operator: The Laplacian|Section 5]].

> [!todo] Figure placeholder — Derivative of Gaussian and LoG in 1D
> Two groups of three stacked plots. Group 1: noisy step $f$; kernel $\frac{\partial}{\partial x}h$ (antisymmetric positive-then-negative wiggle); result $\left(\frac{\partial}{\partial x}h\right)\star f$ (single peak at the step). Group 2: noisy step $f$; the LoG kernel (negative dip with two positive side lobes, captioned "Laplacian of Gaussian operator"); the result with a positive lobe then a negative lobe crossing zero at the step.

> [!todo] Figure placeholder — 2D derivative-of-Gaussian filters
> Two 3D surface plots side by side labelled $\frac{\partial}{\partial x}G_\sigma$ and $\frac{\partial}{\partial y}G_\sigma$ (a positive bump next to a negative bump, one oriented along $x$, one along $y$), each with its gray-level image of the kernel below (bright and dark halves, left/right for $x$, top/bottom for $y$).

> [!todo] Figure placeholder — 2D edge-detection filter family
> Three 3D surface plots in a row labelled "Gaussian" (a smooth bell), "derivative of Gaussian" (a bump with an adjacent dip), and "Laplacian of Gaussian" (a deep narrow central spike surrounded by a raised ring), each with its formula beneath: $h_\sigma(u,v)$, $\frac{\partial}{\partial x}h_\sigma(u,v)$, $\nabla^2h_\sigma(u,v)$.

### 6.4 Effect of $\sigma$

The apparent structures in the derivative image depend on the Gaussian scale:

| $\sigma$ | Smoothing | What is detected |
| :--- | :--- | :--- |
| small (e.g. 1 pixel) | light | **fine features** (including fine texture) |
| large (e.g. 3 pixels) | heavy | **large-scale edges** only; fine detail is washed out |

> [!todo] Figure placeholder — Derivative images at two scales
> A gray-scale panda photo, followed by two edge-strength images of it: $\sigma=1$ pixel (many fine bright lines, including fur/bamboo texture) and $\sigma=3$ pixels (blurrier, only the major outlines remain bright).

---

## 7. Canny Edge Detector

### 7.1 Criteria for an Optimal Edge Detector

Canny (1986) asked for three properties:

| Criterion | Requirement | Failure it prevents |
| :--- | :--- | :--- |
| **Good detection** | minimize false positives (spurious edges caused by noise) and false negatives (missed real edges) | poor robustness to noise |
| **Good localization** | detected edges lie as close as possible to the true edges | edge pixels displaced from the true edge |
| **Single response** | one detected point per true edge point (few local maxima around the edge) | thick, repeated responses |

> [!todo] Figure placeholder — Four edge-detection outcomes
> Four columns of small squares on a grid, same height: "True edge" (red straight vertical column of 5 squares), "Poor robustness to noise" (blue scattered squares with gaps and strays), "Poor localization" (green squares zig-zagging left/right of the true column), "Too many responses" (black clumped squares, several per row). Caption each column.

### 7.2 The Canny Pipeline

```mermaid
flowchart LR
    I["Input image I"] --> A["1. Gaussian derivative filtering (Sx, Sy)"]
    A --> B["2. Gradient magnitude and orientation"]
    B --> C["3. Non-maximum suppression"]
    C --> D["4. Hysteresis thresholding and linking"]
    D --> E["Thin, connected edge map"]
```

**Step 1: Smooth and differentiate.** Smooth with a Gaussian, $S=G_\sigma * I$, where
$$G_\sigma(x,y)=\frac{1}{2\pi\sigma^2}\,e^{-\frac{x^2+y^2}{2\sigma^2}}$$
then take the derivatives $\nabla S=\begin{bmatrix}\partial S/\partial x\\ \partial S/\partial y\end{bmatrix}=\begin{bmatrix}S_x\\S_y\end{bmatrix}$. By the derivative theorem ([[#6.3 Derivative Theorem of Convolution and the LoG|6.3]]) the two operations combine:
$$\nabla S=\nabla(G_\sigma*I)=(\nabla G_\sigma)*I=\begin{bmatrix}\dfrac{\partial G_\sigma}{\partial x}*I\\[2mm]\dfrac{\partial G_\sigma}{\partial y}*I\end{bmatrix}$$
so $I$ is simply convolved with the $x$- and $y$-derivative-of-Gaussian kernels.

**Step 2: Magnitude and orientation.**
$$|\nabla S|=\sqrt{S_x^2+S_y^2}\qquad\theta=\tan^{-1}\!\left(\frac{S_y}{S_x}\right)$$

> [!todo] Figure placeholder — Canny derivative images
> A black-and-white synthetic image $I$ (outlined rounded rectangle, solid polygon, thin lines, filled ellipse with a tiny white hole, small dots, a filled diamond) on the left. On the right, two stacked gray images: $S_x$ (vertical edges highlighted as bright/dark pairs on gray) and $S_y$ (horizontal edges highlighted likewise).

**Step 3: Non-maximum suppression (NMS).** The magnitude image has wide ridges along edges. To thin them to single-pixel width, look at each pixel $q$ along the gradient direction (across the edge) and keep it only if its magnitude is **larger than the magnitudes at both neighbouring points $p$ and $r$** on either side along that direction. Since $p$ and $r$ usually do not fall exactly on pixel centers, their values are obtained by **interpolation**.

> [!todo] Figure placeholder — NMS geometry and example
> Left: a grid of black dots with a pixel $q$ marked, a black arrow labelled "Gradient" pointing from $q$ toward a gray dot $r$, and the opposite-side gray dot $p$ placed along the same line (off the grid). Right: two copies of a bright curved arc (blurry thick white band on black), the second with a thin line drawn across the arc along the gradient direction. Below, a building photo in three panels: original, gradient magnitude, non-maxima suppressed (thin edges).

**Step 4: Hysteresis thresholding and linking.** A single threshold is a trade-off: a **high** threshold keeps only strong edges (clean but broken); a **low** threshold keeps weak edges too (more complete but cluttered with noise). Hysteresis uses **two thresholds**: the **high** threshold **starts** edge curves and the **low** threshold **continues** them.

| Gradient magnitude | Class |
| :--- | :--- |
| above the high threshold | edge pixel |
| between low and high | possible edge pixel (kept only as continuation of an edge curve) |
| below the low threshold | non-edge pixel |

**Linking:** starting from a known edge point, build the **tangent** of the edge curve (it is **normal to the gradient** there) and use it to predict the next candidate edge points (e.g. $r$ or $s$ in the figure), continuing while the low threshold is satisfied.

> [!todo] Figure placeholder — Edge linking and hysteresis
> (a) A grid of black dots with a marked edge point and two arrows from it: "Gradient" and the tangent perpendicular to it; two gray candidate dots $r$ and $s$ on the next column. (b) A wavy curve drawn partly thick (above the high threshold) and partly thin (between thresholds), beside a vertical axis showing "Edge pixel" above the High Threshold, "Possible edge pixel" between the thresholds, and "Non-edge pixel" below the Low Threshold. (c) A building photo shown with a high-threshold edge map (clean, broken), a low-threshold edge map (cluttered), and the hysteresis result (complete and clean).

In MATLAB the whole detector is `edge(image, 'canny')`.

### 7.3 Choosing $\sigma$ in Canny

The choice of $\sigma$ depends on the desired behaviour: **large $\sigma$ detects large-scale edges, small $\sigma$ detects fine features**. In a test image, $\sigma=1$ keeps fine repetitive texture and detail, while $\sigma=2$ suppresses the fine texture and leaves the larger contours.

> [!todo] Figure placeholder — Canny at two scales
> A gray-scale photo of a person at a mirror with vertical stripes on the wall, then two Canny edge maps of it: $\sigma=1$ (many fine stripe edges and facial detail) and $\sigma=2$ (fewer, smoother contours; the stripe texture mostly gone).

#### Interactive Canny Pipeline Stepper

Step through the four stages and compare hysteresis with a single threshold. Here $S_x$ is the change across the image, so it highlights vertical edges.

```dataviewjs
const p = "Assets/Simulators/segmentation-canny.html";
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

### 7.4 Low-Level Edges vs. Perceived Contours

Detected edges are **low-level intensity discontinuities**, not necessarily the object boundaries a person would draw. Comparing a photo, a human-drawn segmentation (from a public human-segmentation benchmark database), and the gradient magnitude shows that the gradient contains many edges that people do not mark as boundaries. **What counts as a boundary is subjective, and humans do not usually agree**, so edge detection alone does not give a unique "correct" segmentation.

> [!todo] Figure placeholder — Human segmentation vs. gradient magnitude
> Two rows with three columns labelled "image", "human segmentation", "gradient magnitude". Row 1: a herd of bison on grass; Row 2: two boys standing in front of a wooden shelter. The middle column shows a clean line drawing of object boundaries; the right column shows a dense, cluttered gradient-magnitude map.

---

## 8. Region-Based Segmentation: Thresholding

### 8.1 Thresholding from the Histogram

Thresholding groups pixels by **gray-level range**. It works well when the gray-level **histogram** (count of pixels per gray level) has separated **modes** (peaks, each typically produced by one region):

- **Single threshold $T$:** two modes (e.g. object and background); pixels on one side of $T$ form one class and the rest form the other.
- **Multiple thresholds $T_1,T_2,\dots$:** three or more modes; the gray-level axis is cut into several ranges, one class per range.

> [!todo] Figure placeholder — Single and multiple thresholds
> Two histogram bar plots. Left: two separated humps (a tall one on the left, a shorter one on the right) with a single marker $T$ on the axis in the gap. Right: three humps with two markers $T_1$ and $T_2$ in the gaps between them.

### 8.2 Global Thresholding

**Global thresholding** applies **one threshold $T$ to the whole image.**

- **Dark objects on a light background:** the histogram has a small cluster at low gray levels and a large tall peak near 255; choosing $T$ midway between the maximum and minimum gray levels yields a clean silhouette of the objects.
- **Fingerprint:** the histogram has two main peaks (dark ridges, lighter background); the threshold is **estimated by iteration**, i.e. an initial guess is refined repeatedly until it stops changing, and the result clearly separates ridges from background.

> [!todo] Figure placeholder — Global thresholding examples
> Example 1 (three panels): a light-gray photo of two dark curved wrench-like objects on a light background; its histogram (small hump at low gray levels, tall spike near 255, axis ticks 0, 63, 127, 191, 255); the thresholded result with $T$ midway between the min and max gray levels. Example 2 (three panels): a noisy gray fingerprint image; its histogram with two peaks (about 63 and 191) and a valley near 127; the binary result using the iteratively estimated threshold.

### 8.3 Why Global Thresholding Fails: Illumination

An image is the **product of reflectance and illumination**. Take a computer-generated reflectance image (a lighter polygon on a darker background) whose histogram has two clean modes. Multiply it by a smooth illumination function that goes from dark on the left to bright on the right: the **product image's histogram no longer has two separable modes**, so no single global threshold can separate object from background.

> [!todo] Figure placeholder — Role of illumination
> Five panels: (a) reflectance image: a light-gray polygon on a darker noisy background; (b) its histogram with two clear humps; (c) an illumination image: smooth horizontal ramp from black (left) to light (right); (d) the product of (a) and (c): the polygon fading into the dark left side; (e) the histogram of the product (one broad low hump with a long tail, modes no longer separated).

### 8.4 Adaptive Thresholding

When illumination is uneven, a global $T$ leaves part of the object lost on the dark side and noisy specks elsewhere. **Adaptive thresholding** divides the image into **subimages** (a grid) and chooses a **separate threshold for each**, so each subimage sees nearly uniform illumination and a usable histogram.

Some subimages still fail: one whose histogram has two clear modes (it contains both object and background) segments properly, but one whose histogram is essentially a single mode (almost only one class) segments badly. The remedy is to **subdivide the failing subimage further** into smaller subimages; in a small piece containing both classes the histogram becomes bimodal and its own threshold gives a good result.

> [!todo] Figure placeholder — Global vs. adaptive thresholding
> Four panels (2$\times$2): (a) the unevenly lit polygon image; (b) global-threshold result (object lost on the dark left side, white speckle noise near the boundary); (c) the image with a visible $4\times4$ grid of subimages; (d) adaptive result (polygon recovered, a small defect remains in one subimage).

> [!todo] Figure placeholder — Fixing an improperly segmented subimage
> (a) Two stacked subimages from the previous figure: the top one containing the diagonal object/background boundary, the bottom one almost uniformly object. (b)-(c) Their histograms: the first with a tall low-level hump and a small second hump (usable), the second with one broad hump (unusable). (d) The failing subimage subdivided into a fine grid; (e) the histogram of the top-left small subimage showing two distinct humps; (f) the final adaptive result with the correct small black corner region.

#### Interactive Thresholding Explorer

Add an illumination ramp and watch one global $T$ fail, then change the adaptive grid size. Drag on the histogram to move $T$.

```dataviewjs
const p = "Assets/Simulators/segmentation-thresholding.html";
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

### 8.5 Optimal Thresholding from Region Densities

Model the histogram as the combination of the gray-level **probability density functions** of the two regions, $p_1(z)$ and $p_2(z)$ (with $z$ the gray level). The two densities overlap, and the threshold $T$ is placed **in the overlap region where the two curves cross**. Pixels in the overlapping tails are the ones that will be misclassified wherever $T$ is placed, so the optimal choice aims to make this misclassification as small as possible.

> [!todo] Figure placeholder — Two overlapping region densities
> A plot with gray level $z$ on the horizontal axis and $p(z)$ on the vertical axis: a smaller, narrower bump $p_1(z)$ on the left and a taller bump $p_2(z)$ on the right, overlapping in a shaded region, with the threshold $T$ marked on the axis where the curves cross (dashed continuation of each curve into the overlap).

---

## 9. Quick Reference and Pitfalls

### 9.1 Operator Summary

| Tool | Key formula / mask | Finds |
| :--- | :--- | :--- |
| Point detector | center $8$, neighbours $-1$; keep $\|R\|\ge T$, $T\in[7,8]\times255$ | isolated points |
| Line detectors | $2$ along the preferred direction, $-1$ elsewhere; $T\in[5,6]\times255$ | thin lines in 4 directions |
| Break detectors | $1,-2,1$ along the direction; response $+2$ at a gap | 1-pixel breaks in lines |
| Gradient | $\nabla f=[G_x,G_y]^T$; $\sqrt{G_x^2+G_y^2}$ or $\|G_x\|+\|G_y\|$; $\theta=\tan^{-1}(G_y/G_x)$ | edges as magnitude peaks |
| Roberts / Prewitt / Sobel | $2\times2$ diagonal pair; $3\times3$ equal weights; $3\times3$ with weight $2$ | gradient components (Sobel most noise-resistant) |
| Laplacian | $\nabla^2f=\partial^2f/\partial x^2+\partial^2f/\partial y^2$ | edges as zero-crossings |
| Derivative of Gaussian / LoG | $\partial_x h_\sigma\star f$, $\nabla^2h_\sigma\star f$ | smoothed first / second derivative |
| Canny | smooth+differentiate, magnitude/orientation, NMS, hysteresis | thin, connected, single-response edges |
| Global threshold | one $T$ for the whole image | regions with separable histogram modes |
| Adaptive threshold | one $T$ per subimage | regions under uneven illumination |
| Optimal threshold | $T$ in the overlap of $p_1(z),p_2(z)$ | regions with overlapping gray-level densities |

### 9.2 Pitfalls

> [!warning] Avoid
> - **Gradient vs. edge direction:** the gradient is the edge **normal**; the edge orientation is the gradient angle $+90^\circ$ (Question 1: $59.53^\circ\to149.53^\circ$).
> - **Axis convention:** derivative theory uses $x$ horizontal; tutorial Questions 1 and 3 use $x$ down the rows. State it before computing angles or naming $G_x/G_y$.
> - **Detection rule per derivative:** first derivative $\to$ local max/min of the magnitude; second derivative $\to$ zero-crossing.
> - **Noise:** raw derivatives (especially the second) amplify noise. Smooth first, or use Sobel / derivative of Gaussian / LoG / Canny.
> - **Laplacian $\neq$ LoG:** the plain Laplacian mask has no smoothing.
> - **Scale:** small $\sigma$ finds fine detail and noise; large $\sigma$ finds only large-scale edges and blurs location.
> - **Thresholds for masks:** they are expressed against the maximum possible response ($8\times255$ for points, $6\times255$ for lines on 8-bit data); all these masks sum to zero so flat regions respond with $0$.
> - **Break masks:** $0$ on an intact line, $+2$ at a one-pixel gap.
> - **Single vs. hysteresis threshold:** one high threshold breaks edges, one low threshold adds clutter; use both, high to start and low to continue.
> - **NMS needs interpolation** because the neighbours along the gradient direction rarely sit on pixel centers.
> - **Global thresholding** assumes separable histogram modes; uneven illumination destroys them. Use adaptive thresholding and subdivide further where a subimage's histogram has only one mode.
> - **Edges $\neq$ object boundaries:** boundaries are subjective and humans do not usually agree.

### 9.3 Tool Selection

```mermaid
flowchart TD
    Q["What do you need?"] --> P["Isolated points"]
    Q --> L["Lines or line breaks"]
    Q --> E["Object edges"]
    Q --> R["Regions by gray level"]

    P --> PM["Point mask, threshold |R|"]
    L --> LM["Directional line masks / 1,-2,1 break masks"]
    E -->|clean image, quick| GR["Roberts / Prewitt / Sobel gradient"]
    E -->|zero-crossing approach| LP["Laplacian / LoG"]
    E -->|noisy image, thin connected edges| CN["Canny (choose sigma, two thresholds)"]
    R -->|even illumination, separated modes| GT["Global threshold"]
    R -->|uneven illumination| AT["Adaptive threshold (subimages)"]
    R -->|overlapping densities| OT["Optimal threshold in the overlap"]
```
