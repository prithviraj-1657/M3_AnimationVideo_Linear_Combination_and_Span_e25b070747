# Mathematical Review & Viva Q&A Notes
**Course:** Linear Algebra and Calculus (M3) • Internal Assessment  
**Student Name:** Prithviraj Ghorpade  
**Student ID:** e25b070747  
**Topic:** Linear Combination and Span  

---

## 1. Mathematical Verification of All Equations, Vectors, and Calculations

Every mathematical formula, vector operation, and numerical example appearing in `Prithvi.html` and the final animation video `e25b070747_Video.mp4` has been independently verified by substitution:

| # | Mathematical Item / Statement | Exact Calculation / Proof | Status |
| :--- | :--- | :--- | :--- |
| **1** | **Definition of Linear Combination**<br>$\vec{w} = a\vec{u} + b\vec{v}$ | For $\vec{u}, \vec{v} \in \mathbb{R}^n$ and scalars $a, b \in \mathbb{R}$, scaling each vector and taking their vector sum produces a new vector $\vec{w}$. General form: $\vec{w} = \sum_{i=1}^k c_i \vec{v}_i$. | **Verified (100% Correct)** |
| **2** | **Scalar Multiplication Step**<br>$\vec{u} = (2, 3) \implies 2\vec{u} = (4, 6)$<br>$\vec{v} = (1, 4) \implies 3\vec{v} = (3, 12)$ | $2 \begin{pmatrix} 2 \\ 3 \end{pmatrix} = \begin{pmatrix} 2 \times 2 \\ 2 \times 3 \end{pmatrix} = \begin{pmatrix} 4 \\ 6 \end{pmatrix}$<br>$3 \begin{pmatrix} 1 \\ 4 \end{pmatrix} = \begin{pmatrix} 3 \times 1 \\ 3 \times 4 \end{pmatrix} = \begin{pmatrix} 3 \\ 12 \end{pmatrix}$ | **Verified (100% Correct)** |
| **3** | **Vector Addition Step**<br>$\vec{w} = 2\vec{u} + 3\vec{v} = (7, 18)$ | $\vec{w} = \begin{pmatrix} 4 \\ 6 \end{pmatrix} + \begin{pmatrix} 3 \\ 12 \end{pmatrix} = \begin{pmatrix} 4+3 \\ 6+12 \end{pmatrix} = \begin{pmatrix} 7 \\ 18 \end{pmatrix}$<br>Tip-to-tail triangle and parallelogram rules match algebraic coordinates. | **Verified (100% Correct)** |
| **4** | **Negative Scalar Example**<br>$\vec{w} = -\vec{u} + 2\vec{v} = (0, 5)$ | $-\begin{pmatrix} 2 \\ 3 \end{pmatrix} + 2\begin{pmatrix} 1 \\ 4 \end{pmatrix} = \begin{pmatrix} -2 \\ -3 \end{pmatrix} + \begin{pmatrix} 2 \\ 8 \end{pmatrix} = \begin{pmatrix} -2+2 \\ -3+8 \end{pmatrix} = \begin{pmatrix} 0 \\ 5 \end{pmatrix}$<br>Demonstrates scalar coefficients can be negative and reverse orientation. | **Verified (100% Correct)** |
| **5** | **Zero Scalar Combination**<br>$0\vec{u} + 0\vec{v} = \vec{0} = (0, 0)$ | $0(2, 3) + 0(1, 4) = (0, 0)$. Confirms the origin $\vec{0}$ is an element of every linear combination and span. | **Verified (100% Correct)** |
| **6** | **Definition of Span**<br>$\text{Span}(\vec{u}, \vec{v}) = \{ a\vec{u} + b\vec{v} \mid a, b \in \mathbb{R} \}$ | Set of all linear combinations generated as scalar multipliers vary freely across all real numbers $\mathbb{R}$. | **Verified (100% Correct)** |
| **7** | **Span of a Single Vector**<br>$\text{Span}(\vec{u}) = \text{Line through } (0, 0)$ | For $\vec{u} = (2, 3) \neq \vec{0}$, $\{ c(2, 3) \mid c \in \mathbb{R} \}$ defines parametric line $x=2c, y=3c \implies y = \frac{3}{2}x$. | **Verified (100% Correct)** |
| **8** | **Linear Independence & Full Plane**<br>$\text{Span}((2, 3), (1, 4)) = \mathbb{R}^2$ | Determinant $\det \begin{pmatrix} 2 & 1 \\ 3 & 4 \end{pmatrix} = (2)(4) - (1)(3) = 8 - 3 = 5 \neq 0$. Columns are linearly independent, so their span is all of $\mathbb{R}^2$. | **Verified (100% Correct)** |
| **9** | **Parallel Vectors Span Collapse**<br>$\text{Span}((2, 3), (4, 6)) = \text{Line}$ | Since $(4, 6) = 2(2, 3)$, $a(2, 3) + b(4, 6) = (a+2b)(2, 3) = k(2, 3)$. Span is 1-dimensional line $y = \frac{3}{2}x$. | **Verified (100% Correct)** |
| **10** | **Standard Basis & Membership**<br>$\text{Span}((1, 0), (0, 1)) = \mathbb{R}^2$ | $a(1, 0) + b(0, 1) = (a, b)$. For target $(3, 5)$, $a=3, b=5$. Arbitrary target $(x, y)$ is achieved via $x\vec{e}_1 + y\vec{e}_2$. Points $(1,2), (7,9), (5,3)$ verified. | **Verified (100% Correct)** |

### Potential Conceptual Mistakes / Gaps to Be Aware Of:
- **No arithmetic or algebraic errors exist in the video or code.** All arithmetic ($2\times 2=4$, $4+3=7$, $-2+2=0$, etc.) is accurate.
- **Pedagogical Note for Viva:** In Scene 8, the video demonstrates $\text{Span}((1, 0), (0, 1)) = \mathbb{R}^2$ as a numerical example. If your examiner asks *"What about the earlier non-orthogonal pair $(2, 3)$ and $(1, 4)$? Does it also span $\mathbb{R}^2$?"*, answer with:
  > *"Yes, because their determinant is $(2)(4) - (3)(1) = 5 \neq 0$, meaning they are linearly independent and form a basis for $\mathbb{R}^2$ as well. Any vector $(x, y)$ can be written as $a(2, 3) + b(1, 4)$ by solving the linear system $2a + b = x$ and $3a + 4b = y$."*

---

## 2. Eight Likely Viva (Q&A) Questions with Model Answers

### Q1: What is a linear combination of vectors?
**Answer:**  
A linear combination of a set of vectors $\vec{v}_1, \vec{v}_2, \dots, \vec{v}_k$ is an expression obtained by multiplying each vector by a scalar constant and then adding the results together:
$$\vec{w} = c_1\vec{v}_1 + c_2\vec{v}_2 + \dots + c_k\vec{v}_k, \quad \text{where } c_i \in \mathbb{R}$$

---

### Q2: What is the span of a set of vectors?
**Answer:**  
The span of a set of vectors $S = \{\vec{v}_1, \vec{v}_2, \dots, \vec{v}_k\}$, denoted $\text{Span}(S)$, is the collection of **all possible** linear combinations of those vectors:
$$\text{Span}(S) = \left\{ \sum_{i=1}^k c_i \vec{v}_i \;\middle|\; c_i \in \mathbb{R} \right\}$$
Geometrically, it represents the entire subspace of points that can be reached using only those vectors.

---

### Q3: What is the key conceptual difference between a "linear combination" and a "span"?
**Answer:**  
- **Linear combination** is a **single operation or process**: choosing specific scalar values and computing one resulting vector.
- **Span** is the **entire collection (set)**: the geometric object (point, line, plane, or whole space) formed by taking every conceivable linear combination.

---

### Q4: Why is the span of a single non-zero vector in $\mathbb{R}^2$ always a line through the origin?
**Answer:**  
For a single vector $\vec{u} = (u_1, u_2) \neq \vec{0}$, its linear combinations are simply its scalar multiples $c\vec{u} = (c u_1, c u_2)$. As the scalar $c$ varies continuously from $-\infty$ to $+\infty$, the vector scales along a single fixed direction passing through $(0, 0)$ (when $c=0$). This traces out an infinite 1-dimensional straight line.

---

### Q5: When do two vectors in $\mathbb{R}^2$ span the entire plane $\mathbb{R}^2$, and when do they span only a line?
**Answer:**  
- **Entire plane ($\mathbb{R}^2$):** When the two vectors are **non-parallel** (linearly independent). In matrix form, $\det [\vec{u} \;\; \vec{v}] \neq 0$.
- **Only a line:** When the two vectors are **parallel / collinear** (linearly dependent), meaning one is a scalar multiple of the other ($\vec{v} = k\vec{u}$). Their combinations cannot escape that single line.
- *(Note: If both vectors are the zero vector $\vec{0}$, their span is just the single point origin $\{ \vec{0} \}$.)*

---

### Q6: How do you mathematically test whether a given vector $\vec{b}$ lies in $\text{Span}(\vec{v}_1, \vec{v}_2)$?
**Answer:**  
We set up the vector equation:
$$x_1\vec{v}_1 + x_2\vec{v}_2 = \vec{b}$$
This corresponds to a system of linear equations $A\vec{x} = \vec{b}$, where matrix $A = [\vec{v}_1 \;\; \vec{v}_2]$.  
We perform Gaussian elimination on the augmented matrix $[A \mid \vec{b}]$. If the system is **consistent** (has at least one solution), $\vec{b}$ lies in the span. If the system has a row like $[0 \;\; 0 \mid k]$ with $k \neq 0$ (inconsistent), $\vec{b}$ does not lie in the span.

---

### Q7: What is the relationship between span and linear independence?
**Answer:**  
- Linear independence tells us whether every vector in the set contributes a **new dimension** to the span.
- If a set of vectors is **linearly independent**, removing any vector strictly shrinks the span (no vector is redundant).
- If a set is **linearly dependent**, at least one vector is already in the span of the others and can be removed without changing the overall span.
- A linearly independent spanning set for a subspace is called a **basis**.

---

### Q8: Does the zero vector $\vec{0}$ always belong to the span of any set of vectors?
**Answer:**  
**Yes, always.** By setting all scalar coefficients to zero ($c_1 = 0, c_2 = 0, \dots, c_k = 0$):
$$\vec{w} = 0\vec{v}_1 + 0\vec{v}_2 + \dots + 0\vec{v}_k = \vec{0}$$
Since 0 is a valid real number, the origin $\vec{0}$ is always contained in any span. This is why every span is a linear subspace.

---

## 3. Plain-English Code Walkthrough of `Prithvi.html`

During your viva, your examiner may ask you to explain your animation code. Here is a clear, section-by-section breakdown:

### 1. Canvas Setup & Coordinate Transformations (Lines 38–44)
- **HTML Canvas:** Creates a standard $960 \times 540$ pixel resolution canvas with a dark theme `#17122b`.
- **Viewport State (`V`):** Stores the origin position `ox, oy` and a scale factor `s` (pixels per mathematical grid unit).
- **Coordinate Transformation Functions:**
  - `X(x) = V.ox + x * V.s`: Maps mathematical Cartesian $x$ coordinates to screen pixel $x$.
  - `Y(y) = V.oy - y * V.s`: Inverts and maps mathematical Cartesian $y$ coordinates to screen pixel $y$ (because browser canvas $y=0$ is at the top).
- **Easing Function (`ez` & `seg`):** Implements smooth cubic Hermite interpolation ($3t^2 - 2t^3$) so vector arrows and labels glide naturally rather than jumping abruptly.

### 2. Graphic Drawing Primitives (Lines 45–70)
- `grid()`: Iterates across the viewport to draw background grid lines and bold primary $x$ and $y$ coordinate axes.
- `arrow(x0, y0, x1, y1, col, label, k, lw)`: Draws a directed line segment with an arrowhead using trigonometry (`Math.atan2`) and renders font labels near the vector tip.
- `dot(x, y, r, col)`: Draws filled circular points at coordinates $(x, y)$.
- `L(x, y, k)`: Draws an infinite line passing through the origin along vector $(x, y)$.
- `slider(l, val, mn, mx, y, col)`: Visualizes real-time scalar coefficients $a$ and $b$ as interactive sliders in the top-right corner.
- `para(ax, ay, bx, by, col)`: Renders dashed lines completing the parallelogram law of vector addition.

### 3. Scene Timeline & Content Structure (`S` array, Lines 71–181)
- The array `S` contains 11 modular scenes. Each scene object contains:
  - `eq`: Mathematical equation displayed prominently in the top header.
  - `sub`: Pedagogical subtitle explaining the current phase.
  - `cap`: Array of narration sentences delivered sequentially.
  - `draw(p)`: Render function where progress parameter $p \in [0, 1]$ controls the animations for that specific scene.
- Scene 0 to 4 demonstrate linear combination definitions, scalar multiplications, component-wise additions, and negative scalars.
- Scene 5 to 8 demonstrate span definitions, line span of single vectors, the whole plane $\mathbb{R}^2$, and parallel vector collapse.
- Scene 9 & 10 present the side-by-side comparison ("Process vs. Collection") and summary takeaways.

### 4. Audio Synchronization & Speech Synthesis (Lines 182–205)
- Calculates time slices based on spoken word counts (`WPS = 2.35` words per second) to keep narration and visual animations strictly synchronized.
- Uses the browser's native `window.speechSynthesis` API via `SpeechSynthesisUtterance` to read subtitles aloud clearly when the narration checkbox is active.

### 5. Main Animation Loop & Interactive Player (Lines 206–234)
- `frame(now)`: Driven by `requestAnimationFrame(frame)` for smooth 60 FPS playback. It calculates elapsed time `dt`, updates progress bars, clears the canvas, and executes `S[idx].draw(sp)`.
- Interactive UI buttons (`Play/Pause`, `Prev`, `Next`, `Restart`) allow user inspection of any individual pedagogical step.
