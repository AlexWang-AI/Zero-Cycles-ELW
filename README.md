# Zero-cycles, Euler characteristics and hypersurface indices over $\overline{\mathbf F}_p(C)$

[**Ziqian Wang**](https://orcid.org/0009-0008-0082-2502) · Xiamen University

**Research preprint · 20 December 2026 · 14 pages**

[Read the PDF](Zero-Cycles-ELW.pdf) · [Standalone LaTeX source](Zero-Cycles-ELW.tex)

For a variety over a field, its index is the greatest common divisor of its closed point degrees. This paper studies how to recover the index over the function field of a curve over the algebraic closure of a finite field.

## Results

| Location | Statement |
| --- | --- |
| [Theorem 1.1](Zero-Cycles-ELW.pdf#page=1) | With the first and second coherent cohomology of the structure sheaf zero, all Esnault–Levine–Wittenberg indices agree after inverting the characteristic. An explicit power bounds the remaining quotient. |
| [Theorem 2.1](Zero-Cycles-ELW.pdf#page=3) | Under the Frobenius hypothesis in Section 2, divisibility of the fibre class on any smooth projective alteration of degree prime to the chosen prime computes the corresponding part of the index. |
| [Theorem 6.1 and Corollaries 6.2–6.3](Zero-Cycles-ELW.pdf#page=8) | For each prime away from the characteristic, one Kummer class detects the degree obstruction. The Picard group bounds the gap between the global index and the least common multiple of the local indices. |
| [Theorem 1.2](Zero-Cycles-ELW.pdf#page=2) and [Theorem 7.1](Zero-Cycles-ELW.pdf#page=10) | Classification of the prime-to-characteristic parts of the indices of smooth hypersurfaces in projective space of dimension at least four. The construction prescribes finitely many local indices and provides a separable closed point of minimal degree. |
| [Proposition 8.1](Zero-Cycles-ELW.pdf#page=12) | A quaternion twist of a genus-two curve shows that vanishing of the second coherent cohomology alone is insufficient. |

For example, in characteristic at least five, smooth hypersurfaces of degree 72 in projective four-space have exactly the possible indices **1, 2, 3 and 6**, assuming the surface input below. A zero-cycle of degree one may involve negative coefficients.

## Arithmetic input and scope

The main results use **(T)** as stated on page 1, the rational divisor assertion for smooth projective surfaces over finite fields in [OpenAI’s preprint](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Tate-conjecture-for-divisors-in-positive-characteristic-December-19-2026/build/main.tex#L188-L195). The [repository’s formalization notes](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/docs/386.md) describe their scope. Theorem 7.1 and Proposition 8.1 are independent of (T). We give no complete classification of the characteristic-primary part when the characteristic divides the degree and is at most the ambient dimension.

The proof uses [Schoen’s theorem](https://doi.org/10.1007/s002080050197), building on [Colliot-Thélène–Szamuely](https://arxiv.org/abs/0902.1666), [Ottem–Suzuki with Wittenberg’s appendix](https://arxiv.org/abs/2010.06079) and [Esnault–Levine–Wittenberg](https://arxiv.org/abs/1207.1883). The references and precise dependencies appear in the paper.

## Rebuild and verification

Run the following command three times to resolve cross-references.

```sh
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error Zero-Cycles-ELW.tex
```

The manuscript was generated primarily by AI. The author selected the direction. OpenAI Codex was used to search the literature, develop and check arguments, draft the text and compile the PDF. The new arguments have not been formally verified. No Lean run was performed for this manuscript.

Submitted to Hexagon on 20 December 2026 as **hexagon:2612.04861**. The receipt confirms successful compilation and a pending moderation review at the time of submission.

The paper and source are distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
