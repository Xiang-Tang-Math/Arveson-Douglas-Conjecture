# The Arveson–Douglas conjecture for polynomial ideals

When we impose polynomial relations on the coordinate multipliers of a Hilbert space of holomorphic functions, we obtain a quotient with compressed coordinates $S_1,\ldots,S_d$. The quotient is **essentially normal** if every commutator $[S_i^*,S_j]$ is compact. The papers here bound the singular values of these commutators in terms of the dimension of the algebraic support.

## Manuscripts

| Paper | Reading guide | Files |
| --- | --- | --- |
| **Arveson-Douglas Theorem for General Polynomial Ideals** | The 42-page manuscript on arbitrary polynomial ideals and finite-multiplicity submodules, revised December 3, 2026. Theorems 1.1 and 1.2 state the Drury–Arveson and Bergman results. | [PDF](./arveson-douglas-theorem-for-general-polynomial-ideals-GitHub.pdf) · [LaTeX](./arveson-douglas-theorem-for-general-polynomial-ideals-GitHub.tex) |
| **The homogeneous Arveson–Douglas theorem** | The full graded proof by Lijia Ding, Xiang Fang, and Xiang Tang. See Theorem A in §1.1 and the proof outline in §1.3. | [PDF](./homogeneous_arveson_douglas_2026_11_30.pdf) · [LaTeX](./homogeneous_arveson_douglas_2026_11_30.tex) · [arXiv](https://arxiv.org/abs/2611.41335) |
| **The homogeneous Arveson–Douglas conjecture: a research announcement** | A 12-page introduction to the homogeneous problem and the projective division argument. | [PDF](./Announcement_arveson_douglas.pdf) · [LaTeX](./Announcement_arveson_douglas.tex) |
| **Projective division and the homogeneous Arveson–Douglas conjecture** | An earlier exposition of the division and holomorphic lifting estimates. | [PDF](./homogeneous_arveson_douglas_GitHub.pdf) · [LaTeX](./homogeneous_arveson_douglas_GitHub.tex) |

## General polynomial ideals

Let $A=\mathbb C[z_1,\ldots,z_d]$ and let $M\subseteq A^r$ be a polynomial submodule with $1\le r<\infty$. Write $X$ for the affine support of $A^r/M$. For a scalar ideal $I$, this is its zero set $V(I)$.

**Drury–Arveson space (Theorem 1.1).** If $\kappa=\dim_{\mathbb C}X>0$, the coordinate commutators on the quotient by $\overline M$ satisfy

$$
s_n([S_i^*,S_j])=O(n^{-1/\kappa}).
$$

This is the weak Schatten estimate $\mathcal S_{\kappa,\infty}$, which gives membership in $\mathcal S_p$ for every $p>\kappa$. Zero-dimensional affine support gives a finite-dimensional quotient. The estimate holds at each fixed radius, including radii where the support meets the sphere tangentially.

**Douglas’s Bergman space conjecture (Theorem 1.2).** Take the closure of a scalar ideal $I\subseteq A$ in unweighted Bergman space on the unit ball. If $V(I)\cap\mathbb B_d$ has complex dimension $\delta>0$, then $[S_f^*,S_g]\in\mathcal S_{\delta,\infty}$ for all symbols $f,g$ holomorphic near the closed ball, where $S_f$ denotes compressed multiplication by $f$. This gives Douglas’s conjectured strong Schatten range $p>\delta$. [Douglas, Conjecture 9](https://arxiv.org/abs/math/0507542).

**Weighted Bergman and sphere Hardy spaces (Corollary 10.2).** On the open ball $B_R$ of radius $R>0$, the same estimate holds for finite-multiplicity quotients and scalar symbols holomorphic near $\overline{B_R}$. The exponent is the complex dimension of $X\cap B_R$ whenever that dimension is positive. This applies to every Bergman weight $\beta>-1$ and to the sphere Hardy norm. Empty interior support gives the zero quotient. For finite interior support, the quotient dimension equals the sum of the local module lengths.

For homogeneous relations, Theorem A of the graded paper bounds the commutator norm on degree $m$ by $O((m+1)^{-1})$. The Hilbert function counts $O((m+1)^\kappa)$ independent quotient classes through that degree. For general polynomial relations the quotient projection can mix degrees. Sections 2–7 of the general paper use rescaling near the sphere and Gaussian division to estimate the projected backward shift.

## Two examples from the general paper

- **Sharpness (§9.5).** For the ideal $(w^2)$ in $\mathbb C[z_1,\ldots,z_\delta,w]$, the ordinary Bergman quotient has $s_n([S_w^*,S_w])\sim (2/\delta!)^{1/\delta}n^{-1/\delta}$. Thus a single coordinate commutator can fail to belong to $\mathcal S_\delta$ in every positive interior dimension.
- **Boundary zeros (Proposition 10.4).** The polynomial $p=1-\sum_{j=1}^d z_j^2$ has no zeros in the open unit ball. In Drury–Arveson space the squared distance from $1$ to $\overline{pA}$ is zero for $d\le3$ and $(d-3)/(d-2)$ for $d\ge4$. The cyclicity threshold also follows from [Sampat, Corollary 1.2 and Example 5.4](https://arxiv.org/html/2611.37886v1).

## Build the papers

With TeX Live and `latexmk` installed, run either command from the repository root. The PDF is written to `build/`.

```sh
latexmk -pdf -outdir=build arveson-douglas-theorem-for-general-polynomial-ideals-GitHub.tex
latexmk -pdf -outdir=build homogeneous_arveson_douglas_2026_11_30.tex
