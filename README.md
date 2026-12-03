 The Arveson–Douglas conjecture for polynomial ideals

Imposing polynomial relations on the coordinate shifts gives a quotient Hilbert module. Its compressed coordinates still commute. Essential normality asks whether they commute with one another’s adjoints modulo compact operators. The papers below estimate how fast the singular values of these commutators decay. Start with the general manuscript for nonhomogeneous ideals, or with the research announcement for a short introduction to the homogeneous case.

## Manuscripts

| Manuscript | Reading guide | Files |
| --- | --- | --- |
| *Arveson-Douglas Theorem for General Polynomial Ideals* | Theorem 1.1 gives the affine estimate. Corollary 10.2 sharpens it for scalar Bergman quotients. | [PDF](./arveson-douglas-theorem-for-general-polynomial-ideals.pdf) · [LaTeX](./arveson-douglas-theorem-for-general-polynomial-ideals.tex) |
| *The homogeneous Arveson–Douglas conjecture: a research announcement* | A 12-page account of the problem and the three steps of the graded proof. | [PDF](./Announcement_arveson_douglas.pdf) · [LaTeX](./Announcement_arveson_douglas.tex) |
| *The homogeneous Arveson–Douglas theorem* | The expanded proof by Lijia Ding, Xiang Fang, and Xiang Tang. Theorem A is in §1.1 and the proof outline is in §1.3. | [PDF](./homogeneous_arveson_douglas_2026_11_30.pdf) · [LaTeX](./homogeneous_arveson_douglas_2026_11_30.tex) |
| *Projective division and the homogeneous Arveson–Douglas conjecture* | The earlier version of the projective division proof. | [PDF](./homogeneous_arveson_douglas_GitHub.pdf) · [LaTeX](./homogeneous_arveson_douglas_GitHub.tex) |

## Main estimates

Let $A=\mathbb{C}[z_1,\ldots,z_d]$ and let $M\subseteq A^r$ be a polynomial submodule with $1\le r<\infty$. In $H_d^2\otimes\mathbb{C}^r$, write $Q=(\overline M)^\perp$ and let $S_j$ be multiplication by $z_j$ compressed to $Q$. If the support of $A^r/M$ has complex dimension $\kappa>0$, Theorem 1.1 gives

$$
s_n\bigl([S_i^*,S_j]\bigr)=O(n^{-1/\kappa}).
$$

Thus each commutator belongs to the weak Schatten class $\mathcal S_{\kappa,\infty}$ and to every $\mathcal S_p$ with $p>\kappa$. For scalar $M=I$, the support is the affine zero set $V(I)$. Zero-dimensional support gives a finite-dimensional quotient, and empty support gives $Q=0$. The theorem also covers the kernels $(1-\langle z,w\rangle/R^2)^{-\sigma}$ on every fixed ball $B_R$ for $\sigma\ge1$.

**Which dimension counts in Bergman space?** For a scalar ideal in $A^2_\beta(B_R)$ with $\beta>-1$, Corollary 10.2 uses $\delta_R=\dim_{\mathbb C}(V(I)\cap B_R)$ whenever the intersection is nonempty. The singular-value bound uses $\delta_R$ in place of $\kappa$ when $\delta_R>0$. A zero-dimensional intersection gives a finite-dimensional quotient. If $V(I)$ misses the open ball, the quotient is zero even when the variety touches the sphere. Remark 10.3 explains why this last conclusion can fail in Drury–Arveson space.

**Why the weak endpoint matters.** In §9.1 of the general manuscript, take $I=(u^2,uv,v^2-(1+x)u)$ in $\mathbb C[x,y,u,v]$. Its support is the plane $u=v=0$. The singular values of $[S_x^*,S_x]$ are comparable to $n^{-1/2}$, giving a commutator in $\mathcal S_{2,\infty}$ whose Hilbert–Schmidt norm is infinite.

## How the proofs work

The homogeneous proof uses division on projective space to estimate the compression defect on each degree. For a general ideal the quotient can mix degrees. Sections 2–7 of the general manuscript pass to a Bergman model and remove the Taylor terms below degree $L$ from both the input and its image under the off-diagonal coordinate block. These two conditions cost $O(L^\kappa)$ dimensions. Boundary rescaling and Gaussian division give an $O(L^{-1/2})$ norm bound on the remaining subspace.

## Build the papers

With TeX Live and `latexmk` installed, run either command from the repository root. The output goes to `build/`.

```sh
latexmk -pdf -outdir=build arveson-douglas-theorem-for-general-polynomial-ideals.tex
latexmk -pdf -outdir=build homogeneous_arveson_douglas_2026_11_30.tex
```

## Citations

- *Arveson-Douglas Theorem for General Polynomial Ideals*. Manuscript dated December 2, 2026. [Repository PDF](./arveson-douglas-theorem-for-general-polynomial-ideals.pdf).
- Lijia Ding, Xiang Fang, and Xiang Tang. *The homogeneous Arveson–Douglas theorem* (2026). [arXiv:2611.41335](https://arxiv.org/abs/2611.41335).

