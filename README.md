# The homogeneous Arveson–Douglas theorem

Lijia Ding, Xiang Fang, and Xiang Tang study what happens to the coordinate shifts on Drury–Arveson space when one imposes homogeneous polynomial relations. Their theorem gives a bound on the singular values of the quotient commutators in terms of the dimension of the algebraic support.

## Manuscripts

| Document | Reading guide | Files |
| --- | --- | --- |
| *The homogeneous Arveson–Douglas conjecture: a research announcement* | A 12-page introduction to the problem and the three steps of the proof. | [PDF](./Announcement_arveson_douglas.pdf) · [LaTeX](./Announcement_arveson_douglas.tex) |
| *The homogeneous Arveson–Douglas theorem* | The expanded, 59-page manuscript. Start with Theorem A in §1.1 and the proof outline in §1.3. | [PDF](./homogeneous_arveson_douglas_2026_11_30.pdf) · [LaTeX](./homogeneous_arveson_douglas_2026_11_30.tex) |
| *Projective division and the homogeneous Arveson–Douglas conjecture* | The earlier, 47-page version of the full proof. | [PDF](./homogeneous_arveson_douglas_GitHub.pdf) · [LaTeX](./homogeneous_arveson_douglas_GitHub.tex) |

## Theorem A

Let $R=\mathbb C[z_1,\ldots,z_m]$ have its standard total-degree grading, and let $M\subset R^r$ be a homogeneous submodule, with $1\le r<\infty$. Write $S_j$ for multiplication by $z_j$ compressed to the orthogonal complement of $\overline M$ in $H_m^2\otimes\mathbb C^r$. If the algebraic quotient $R^r/M$ has support of complex dimension $\delta>0$, then for every $i,j$ the singular values satisfy

$$
s_k\bigl([S_i^*,S_j]\bigr)=O(k^{-1/\delta}).
$$

Thus the quotient commutators are compact and belong to the weak Schatten class $\mathcal S_{\delta,\infty}$ and to every $\mathcal S_p$ with $p>\delta$. For a scalar ideal $I$, the exponent is $\delta=\dim_{\mathbb C}V(I)$. A finite-dimensional quotient has finite-rank commutators.

The proof uses holomorphic division on projective space and $L^2$ estimates for $\bar\partial$ to bound the commutator on degree $n$ by $C_M/(n+1)$. The Hilbert polynomial bounds the dimension of that degree space by $O(n^{\delta-1})$. Counting singular values across degrees gives the exponent $1/\delta$.

Section 10.3 illustrates the endpoint for $I=(x^2)\subset\mathbb C[x,y]$. Each $1/k$, $k\ge1$, occurs twice among the singular values of $[S_x^*,S_x]$, so its trace norm diverges.

## Building the expanded manuscript

With TeX Live and `latexmk` installed, run the following command from the repository root. It writes the PDF and auxiliary files to `build/`.

```sh
latexmk -pdf -outdir=build homogeneous_arveson_douglas_2026_11_30.tex
```

## Citation

Lijia Ding, Xiang Fang, and Xiang Tang. *The homogeneous Arveson–Douglas theorem*. 2026. [arXiv:2611.41335](https://arxiv.org/abs/2611.41335).
