# Coprime Integers and Cramér's Random Model of the Primes

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-SciPy-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

Probabilistic number theory, from proofs to simulations.
Authors: **Frank Dzikouk**, Saipeng Zhou.

📓 **Notebook (proofs and code, in French):** [`Coprime-Prime-Gap-simulation.ipynb`](Coprime-Prime-Gap-simulation.ipynb)

---

## TL;DR

Two classical questions where randomness sheds light on arithmetic:

1. **How likely are two random integers to be coprime?** We prove that the probability tends to $`6/\pi^2 \approx 0.608`$, with an explicit error rate, and check it by Monte Carlo with exact and asymptotic confidence intervals.
2. **How large can gaps between primes be?** In **Cramér's random model**, each integer $`k`$ is "prime" with probability $`1/\log k`$, independently. We prove the model's law of large numbers, central limit theorem, law of the iterated logarithm, and the statement behind **Cramér's conjecture** on maximal gaps, then illustrate each result by simulation.

---

## Part 1: Probability that two integers are coprime

Draw $`a`$ and $`b`$ uniformly and independently in $`\{1, \dots, n\}`$, and let $`\mathcal{P}_n`$ be the probability that $`\gcd(a, b) = 1`$.

**Theorem.**

```math
\mathcal{P}_n = \frac{6}{\pi^2} + O\!\left(\frac{\ln n}{n}\right).
```

**Proof idea.** A pair is *not* coprime iff some prime $`p \le n`$ divides both. Inclusion-exclusion over sets of primes, rewritten with the Möbius function $`\mu`$, gives the exact count

```math
\#\{(a, b) : \gcd(a, b) = 1\} = \sum_{\ell = 1}^{n} \mu(\ell) \left\lfloor \frac{n}{\ell} \right\rfloor^2,
```

and $`\sum_{\ell \ge 1} \mu(\ell)/\ell^2 = 1/\zeta(2) = 6/\pi^2`$ yields the limit, the floor functions producing the $`O(\ln n / n)`$ error.

**Monte Carlo check.** The empirical frequency $`\mathcal{P}_n^M`$ over $`M`$ draws converges to $`\mathcal{P}_n`$ (law of large numbers). We build two 95% confidence intervals: an asymptotic one from the CLT, and a non-asymptotic one from an exponential concentration inequality. We then choose $`M(n)`$ so that the Monte Carlo error is negligible compared with the $`O(\ln n / n)`$ term.

![Estimator of the coprime probability](figures/coprime_estimator.png)

![Confidence intervals](figures/coprime_confidence_intervals.png)

## Part 2: Cramér's random model of the primes

The prime number theorem says that an integer near $`k`$ is prime with "probability" about $`1/\log k`$. Cramér (1936) turned this heuristic into a model: let $`(\mathcal{B}_k)_{k \ge 3}`$ be **independent** Bernoulli variables with

```math
\mathbb{P}(\mathcal{B}_k = 1) = \frac{1}{\log k},
```

and call the $`k`$ with $`\mathcal{B}_k = 1`$ the *pseudo-primes* $`\mathfrak{p}_1 < \mathfrak{p}_2 < \dots`$. Their counting function is $`\Pi(n) = \sum_{k \le n} \mathcal{B}_k`$, with mean $`m(n) = \sum_{k \le n} 1/\log k \sim \mathrm{Li}(n)`$.

We prove, almost surely or in law:

| Result | Statement | Tool |
|---|---|---|
| Fluctuations | $`\lvert \Pi(n) - m(n) \rvert \le C\, n^{3/4}`$ for all large $`n`$, a.s. | Chebyshev + Borel-Cantelli |
| Central limit theorem | $`\dfrac{\Pi(n) - m(n)}{\sqrt{\mathbb{V}(\Pi(n))}} \to \mathcal{N}(0, 1)`$ | Lyapunov CLT |
| Law of the iterated logarithm | $`\displaystyle\limsup_{n \to \infty} \frac{\Pi(n) - \mathrm{Li}(n)}{\sqrt{2\, \frac{n}{\log n} \log\log n}} = 1`$ a.s. | Kolmogorov's LIL |
| Maximal gaps | $`\displaystyle\limsup_{n \to \infty} \frac{\mathfrak{p}_{n+1} - \mathfrak{p}_n}{(\log \mathfrak{p}_n)^2} = 1`$ a.s. | Borel-Cantelli (both directions) |

The last line is the random-model statement behind **Cramér's conjecture**, which predicts the same behaviour for the true primes: gaps of size $`\eta (\log p)^2`$ occur infinitely often if $`\eta < 1`$, and only finitely often if $`\eta > 1`$.

### Simulations

**Central limit theorem:** the normalized prime count approaches the standard Gaussian as $`n`$ grows.

![CLT for the prime count](figures/clt_prime_count.png)

**Law of the iterated logarithm:** across 15 independent runs, the normalized deviation of $`\Pi(n)`$ from $`\mathrm{Li}(n)`$ mostly stays within $`[-1, 1]`$.

![Law of the iterated logarithm](figures/lil_prime_count.png)

**Normalized gaps** $`(\mathfrak{p}_{n+1} - \mathfrak{p}_n)/(\log \mathfrak{p}_n)^2`$ over 500 runs up to $`N = 10\,000`$: apart from small $`n`$, they stay below the level 1 predicted by Cramér.

![Normalized prime gaps](figures/normalized_gaps.png)

---

## Repository structure

```
.
├── Coprime-Prime-Gap-simulation.ipynb   # proofs (Markdown) and simulations (Python)
├── figures/                             # figures used in this README
└── requirements.text                    # numpy, scipy, matplotlib
```

## Getting started

```bash
git clone https://github.com/FrankDZIKOUK/Coprime-Prime-Gap-Simulation.git
cd Coprime-Prime-Gap-Simulation
pip install numpy scipy matplotlib jupyter
jupyter notebook Coprime-Prime-Gap-simulation.ipynb
```

## References

1. H. Cramér. *On the order of magnitude of the difference between consecutive prime numbers.* Acta Arithmetica, 1936.
2. P. Billingsley. *Probability and Measure*, 3rd ed. Wiley, 1995.
3. K. L. Chung. *A Course in Probability Theory.* Academic Press.
