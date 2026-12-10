# Asymptotic Bounds on Sign Matrix Condition Numbers

**Author:** Yuhui Zhang (Tsinghua University)

This repository contains two research manuscripts concerning the asymptotic behavior of the minimum spectral condition number among real sign matrices.

For each positive integer $n$, define

$$
\kappa(n)=\min_{A\in\{\pm1\}^{n\times n}}\kappa_2(A),
$$

where $\kappa_2(A)$ denotes the spectral condition number of $A$.

The main question is how fast $\kappa(n)$ approaches $1$ as $n\to\infty$ through all positive integers.

## Manuscripts

### 1. Asymptotic bound via structured Hadamard matrices

**December 3, 2026** · [Manuscript](Draft.pdf)

This manuscript establishes the unconditional asymptotic bound

$$
\kappa(n)-1=\mathcal{O}(n^{-1/4}\log n).
$$

The proof combines binary Golay pairs, structured Hadamard matrices, Walsh conjugation, and probabilistic rounding. A decomposition into aligned dyadic blocks yields a uniform bound on the row and column variance sums arising in the rounding procedure.

### 2. A logarithm-free bound via a bordering construction

**December 10, 2026** · [Manuscript](Logarithm-Free-Asymptotics.pdf)

This manuscript establishes the stronger unconditional bound

$$
\kappa(n)-1=\mathcal{O}(n^{-1/4}),
$$

and, more precisely,

$$
\limsup_{n\to\infty}n^{1/4}(\kappa(n)-1)
\leqslant 8\sqrt{3}.
$$

The proof uses a bordering construction based on two Hadamard orders, rectangular sign matrices with approximately orthogonal columns, and an operator norm estimate derived from the interlacing theorem of Marcus, Spielman and Srivastava.

The optimal decay exponent remains open.

## Relationship between the two manuscripts

The two manuscripts address the same asymptotic problem through different constructions. Although the second manuscript strengthens the result of the first, it develops a substantially different proof and can be read independently.

Both arguments use binary Golay pairs to construct Hadamard matrices and independent randomized rounding to obtain sign matrices of the prescribed order.

The December 3 manuscript starts with a structured Hadamard matrix of order slightly larger than the target order. After deleting rows and columns, the retained submatrix is corrected to obtain an orthogonal matrix. The additional structure of the Hadamard matrix allows the rounding variance to be controlled through Walsh conjugation and dyadic decompositions.

The December 10 manuscript instead starts with two Hadamard orders $p$ and $q$ satisfying $p(q-1)\leqslant n$. The leading block is constructed from the Kronecker product of a Hadamard matrix of order $p$ and the core of a Hadamard matrix of order $q$. The remaining rows and columns are supplied by a rectangular sign matrix with approximately orthonormal columns after normalization.

The construction simultaneously controls the deviation from orthogonality and the row and column variance sums. Together with the interlacing argument, this removes the logarithmic loss.

Both manuscripts are retained in this repository to document the different approaches to the problem.

## Relation to the uniform condition number bound

The bordering construction in the December 10 manuscript grew out of my earlier work on the sharp uniform bound

$$
\sup_{n\geqslant1}\kappa(n)=2.
$$

The corresponding manuscript, computational certificates, and verification programs are available in a separate repository:

[Improved Asymptotics and Explicit Thresholds for Sign Matrix Condition Numbers](https://github.com/Sun-setSilhouette/sign-matrix-condition-number-two)

In that work, the bordering construction was originally developed to facilitate the enumeration and verification of explicit sign matrices. The leading block involved a Kronecker product of a circulant matrix of prime-power order and a Hadamard matrix.

The circulant structure was particularly convenient for computational purposes, since a circulant matrix is determined by its first row and its singular values can be computed efficiently using the discrete Fourier transform. However, the arithmetic restrictions on the available orders limited the applicability of this construction.

The December 10 manuscript extends this idea by replacing the circulant factor with a Hadamard core and relaxing the exact orthogonality requirements on the rectangular border. These modifications provide sufficient flexibility to treat every sufficiently large order.

The resulting asymptotic proof is entirely theoretical and does not depend on the computational certificates used in the uniform-bound manuscript.

## Related open problem

- [IS-05 — The optimal decay exponent for the conditioning of sign matrices](https://github.com/ajt60gaibb/OpenProblemsInNLA/blob/main/eigenvalues-and-inverse-problems/IS-05/README.md)

## AI assistance

AI tools were used in exploring mathematical arguments, identifying relevant results, working through intermediate estimates, and improving the exposition. Further details concerning their contributions are provided in the manuscripts.

The author takes full responsibility for the mathematical arguments and claims presented in these manuscripts.

## Manuscript status and feedback

Both manuscripts are preliminary research drafts made publicly available for the purpose of sharing results and facilitating academic discussion.

The manuscripts remain subject to further revision. In particular, I intend to improve the exposition, organization, and readability of the proofs in subsequent versions.

Independent verification, questions, corrections, and suggestions for improvement are sincerely appreciated. If you encounter any mathematical errors, gaps in the arguments, or unclear passages, please feel free to open an issue or contact me directly.

I would be grateful for any feedback that helps improve the correctness and clarity of these manuscripts.
