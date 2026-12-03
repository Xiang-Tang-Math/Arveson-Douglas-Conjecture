# The Arveson–Douglas conjecture for polynomial ideals

The Arveson–Douglas problem asks how imposing polynomial relations affects the coordinate multipliers on a Hilbert space of holomorphic functions. Write $S_j$ for multiplication by $z_j$ compressed to the quotient. The quotient is **essentially normal** if every commutator $[S_i^*,S_j]$ is compact. A Schatten estimate says how quickly its singular values tend to zero.

## Papers in this repository

| Manuscript | Reading guide | Files |
| --- | --- | --- |
| *The homogeneous Arveson–Douglas theorem* | Full proof by Lijia Ding, Xiang Fang, and Xiang Tang. Theorem A is in §1.1. Section 1.3 outlines the proof. | [PDF](./homogeneous_arveson_douglas_2026_11_30.pdf) · [LaTeX](./homogeneous_arveson_douglas_2026_11_30.tex) · [arXiv](https://arxiv.org/abs/2611.41335) |
| *The homogeneous Arveson–Douglas conjecture: a research announcement* | A 12-page introduction to the conjecture and the projective division argument. | [PDF](./Announcement_arveson_douglas.pdf) · [LaTeX](./Announcement_arveson_douglas.tex) |
| *Projective division and the homogeneous Arveson–Douglas conjecture* | Earlier exposition of the proof, including the division and lifting estimates. | [PDF](./homogeneous_arveson_douglas_GitHub.pdf) · [LaTeX](./homogeneous_arveson_douglas_GitHub.tex) |

## The homogeneous theorem

Let $A=\mathbb C[z_1,\ldots,z_d]$ and let $M\subseteq A^r$ be a homogeneous polynomial submodule with $1\le r<\infty$. Let $X$ be the affine support of $A^r/M$. For a scalar ideal $I$, this is its zero set $V(I)$. On the quotient of Drury–Arveson space $H_d^2\otimes\mathbb C^r$ by $\overline M$, Theorem A gives, for $\kappa=\dim_{\mathbb C}X>0$,

$$
s_n([S_i^*,S_j])=O(n^{-1/\kappa}).
$$

Thus the commutators belong to the weak Schatten class $\mathcal S_{\kappa,\infty}$ and to every $\mathcal S_p$ with $p>\kappa$. A zero-dimensional support gives a finite-dimensional quotient. The proof combines two estimates. Projective division gives a commutator norm bound of order $(m+1)^{-1}$ in degree $m$, and the quotient through degree $m$ has dimension $O((m+1)^\kappa)$.

## General polynomial ideals

The working manuscript *Arveson-Douglas Theorem for General Polynomial Ideals* (revised December 3, 2026) treats nonhomogeneous relations as well. The numbers below refer to that manuscript.

- **Drury–Arveson space (Theorem 1.1).** For every polynomial submodule of finite coefficient multiplicity, the coordinate commutators satisfy the estimate above with the dimension of the full affine support. The estimate holds at each fixed ball radius, including radii of singular contact.
- **Douglas’s Bergman space conjecture (Theorem 1.2).** Let $I\subseteq A$ be a scalar ideal and take its closure in unweighted Bergman space on the unit ball. Put $\delta=\dim_{\mathbb C}(V(I)\cap\mathbb B_d)$ when the intersection is nonempty. If $\delta>0$ and $f,g$ are holomorphic near the closed ball, the compressed multipliers satisfy $[S_f^*,S_g]\in\mathcal S_{\delta,\infty}$. This gives Douglas’s conjectured range $p>\delta$. [Douglas, Conjecture 9](https://arxiv.org/abs/math/0507542).
- **Weighted Bergman and sphere Hardy spaces (Corollary 10.2).** On each ball $B_R$, take the Bergman weight parameter $\beta>-1$ or the sphere Hardy norm. For finite-multiplicity quotients and scalar symbols holomorphic near $\overline{B_R}$, the exponent is $\dim_{\mathbb C}(X\cap B_R)$ when this dimension is positive. Empty interior support gives the zero quotient. For finite interior support, the quotient dimension is the sum of the local module lengths.

**Sharpness (§9.5).** In ordinary Bergman space on $\mathbb B_{\delta+1}$, the doubled hyperplane $(w^2)$ has $s_n([S_w^*,S_w])\sim(2/\delta!)^{1/\delta}n^{-1/\delta}$. Strong $\mathcal S_\delta$ membership therefore fails in every positive interior dimension.

**Boundary zeros (Proposition 10.4).** In Drury–Arveson space, $p=1-\sum_{j=1}^d z_j^2$ has no interior zeros. The squared distance from $1$ to $\overline{pA}$ is $0$ for $d\le3$ and $(d-3)/(d-2)$ for $d\ge4$. The cyclicity threshold also follows from [Sampat, Corollary 1.2 and Example 5.4](https://arxiv.org/html/2611.37886v1).

## Build the full homogeneous paper

From the repository root, use TeX Live and `latexmk` to build the PDF in `build/`.

```sh
latexmk -pdf -outdir=build homogeneous_arveson_douglas_2026_11_30.tex
```
