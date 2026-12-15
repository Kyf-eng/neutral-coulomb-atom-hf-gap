# The leading Hartree–Fock gap in the neutral Coulomb atom

[Read the candidate proof (DG-J1 R3, 15 December 2026)](Atomic-Correlation-DG-J1-R3.pdf)

This is an AI-generated research preprint. The PDF preserves the frozen R3 text, including its “Private candidate” footer from internal review. It has not been externally peer reviewed.

## Statement under review

Consider a three-dimensional atom with a point nucleus of charge $Z$ and $Z$ electrons with two spin components. The nonrelativistic Hamiltonian is

$$
H_{Z,Z}=\sum_{i=1}^{Z}\left(-\Delta_i-\frac{Z}{|x_i|}\right)
+\sum_{1\le i<j\le Z}\frac{1}{|x_i-x_j|}.
$$

Let $E(Z,Z)$ be its quadratic-form infimum over normalized antisymmetric states and let $E_{\mathrm{HF}}(Z,Z)$ be the infimum restricted to unrestricted single Slater determinants. As $Z\to\infty$ through positive integers, the proposed asymptotic is

$$
E_{\mathrm{HF}}(Z,Z)-E(Z,Z)
=\frac{1-\log 2}{3\pi^2}\,Z\log Z+o(Z\log Z).
$$

With kinetic energy $-\Delta$ the coefficient is about $0.01036356$. In the usual $-\tfrac12\Delta$ convention it is about $0.02072713$. This is the unrestricted Hartree–Fock gap, not the exact-density Kohn–Sham correlation energy.

## Prior work and verification

The coefficient was predicted in the physics literature; see [Perdew et al. (2006), Eq. (5)](https://dft.uci.edu/pubs/PCSB06.pdf#page=2) and [Burke et al. (2016)](https://arxiv.org/abs/1602.08546). [Kunz and Rueedi (2010), §VIII](https://arxiv.org/abs/0912.4463) distinguish their Hartree–exchange reference from the Hartree–Fock infimum. For an earlier rigorous bound on the Hartree–Fock error, see [Graf and Solovej, Theorem 1](https://web.ma.utexas.edu/mp_arc-bin/mpa?yn=93-60). No priority claim is made.

AI systems derived, drafted, and internally reviewed the proof. R3 clarifies two steps identified in a separate internal review without changing the statement or coefficient. Lean checks apply to selected finite-mode algebra and scalar identities, not the continuum proof or the end-to-end theorem.
