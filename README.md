# Effective Mordell

Four worked examples on rational points and descent. The results apply to the stated families, covers and local tests. They provide explicit inputs for checking arithmetic arguments.

- [Seven rational points in a family of growing genus](seven-point-family.pdf) · [TeX](seven-point-family.tex)
- [A two-prime nonabelian descent calculation](descent-125.pdf) · [TeX](descent-125.tex)
- [An obstruction for abelian étale covers of a genus-two curve](abelian-cover-obstruction.pdf) · [TeX](abelian-cover-obstruction.tex)
- [Two limits of local arithmetic stopping tests](stopping-examples.pdf) · [TeX](stopping-examples.tex)

[Arithmetic checks and expected outputs](arithmetic-checks.zip). The archive contains the Python checker and the author’s recorded output for each note. Run `python check.py` from its subject directory with Python 3 and SymPy 1.14.0. The programs check the finite arithmetic. The manuscripts state where the arguments use published theorems or geometric hypotheses.

The seven-point family uses the published Mordell–Weil group and integral coordinates of [LMFDB curve 92.a1](https://www.lmfdb.org/EllipticCurve/Q/92/a/1). The genus-17 example separates the computation at the two primes from the global descent argument. The abelian-cover obstruction concerns a single connected geometrically abelian Galois cover.

Correspondence: admin@cosmosgeek.org · b321014@iiit-bh.ac.in. The four preprints disclose substantial AI assistance and make no claim of priority.
