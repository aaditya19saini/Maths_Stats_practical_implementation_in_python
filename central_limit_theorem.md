# Central Limit Theorem (CLT)

## The Problem

You collect data from the real world — waiting times, incomes, test scores, reaction times — and the underlying distribution is almost never a perfect bell curve. It might be heavily skewed, flat, bimodal, or something else entirely.

So how can so much of statistics rely on the **normal distribution**?

The answer is the **Central Limit Theorem**: no matter what the original distribution looks like, the distribution of **sample means** will approximate a normal distribution as the sample size grows.

---

## The Statement

Let $X_1, X_2, \ldots, X_n$ be i.i.d. random variables drawn from **any** distribution with mean $\mu$ and finite variance $\sigma^2$.

The sample mean is:

$$\bar{X}_n = \frac{1}{n}\sum_{i=1}^{n} X_i$$

The CLT says that as $n \to \infty$:

$$\frac{\bar{X}_n - \mu}{\sigma / \sqrt{n}} \xrightarrow{d} \mathcal{N}(0, 1)$$

Or equivalently:

$$\bar{X}_n \xrightarrow{d} \mathcal{N}\left(\mu,\; \frac{\sigma^2}{n}\right)$$

The quantity $\sigma / \sqrt{n}$ is called the **standard error** — it measures how much the sample mean fluctuates from sample to sample.

---

## The Experiment

We deliberately pick a **non-normal** population: the Exponential distribution with $\lambda = 1.5$.

$$f(x) = \lambda e^{-\lambda x}, \quad x \ge 0$$

This distribution is sharply right-skewed — about as far from a bell curve as you can get.

![Population distribution](images/clt_population.png)

---

## Watching the CLT in Action

We draw **10,000 samples** of size $n$ from the exponential population, compute the mean of each sample, and plot the resulting distribution of sample means.

We repeat for $n \in \{2, 5, 30, 100\}$:

![Sampling distributions](images/clt_sample_means.png)

**Key observations:**
- At $n = 2$, the distribution of sample means is still visibly skewed — far from normal.
- By $n = 5$, the skewness is already diminishing.
- At $n = 30$, the distribution is nearly indistinguishable from the normal curve predicted by the CLT.
- At $n = 100$, the match is almost perfect.

The red curve is the **predicted** $\mathcal{N}(\mu, \sigma^2/n)$ — it's not fitted to the data; it's the CLT's theoretical prediction.

---

## Standard Error Convergence

The CLT predicts that the standard deviation of the sample mean decreases as:

$$\text{SE} = \frac{\sigma}{\sqrt{n}}$$

We verify this empirically by computing the observed standard deviation of sample means across a range of sample sizes:

![SE convergence](images/clt_se_convergence.png)

The observed values (blue dots) track the theoretical curve (red line) almost exactly. This confirms that to **halve** the standard error, you need to **quadruple** the sample size.

---

## It Works for Any Distribution

The CLT's power lies in its universality. Below, we demonstrate it with four very different source distributions — all producing nearly perfect normal distributions of sample means at $n = 50$:

| Distribution | Shape |
|---|---|
| Uniform(0, 1) | Completely flat |
| Exponential(λ=1.5) | Heavily right-skewed |
| Binomial(n=10, p=0.3) | Discrete, asymmetric |
| Beta(α=2, β=5) | Left-skewed, bounded |

![Different distributions](images/clt_different_distributions.png)

Despite wildly different starting shapes, all four produce sample mean distributions that closely match the normal curve predicted by the CLT.

---

## Implementation

```python
def simulate_clt(sample_fn, pop_mean, pop_std, n=50, n_experiments=10000):
    """
    sample_fn: function that takes n and returns an array of n samples
    pop_mean:  true mean of the population
    pop_std:   true std of the population
    """
    sample_means = np.array([
        np.mean(sample_fn(n)) for _ in range(n_experiments)
    ])

    se = pop_std / np.sqrt(n)

    print(f"Predicted SE (σ/√n): {se:.4f}")
    print(f"Observed SE:          {np.std(sample_means, ddof=1):.4f}")
    print(f"Predicted mean:       {pop_mean:.4f}")
    print(f"Observed mean:        {np.mean(sample_means):.4f}")

    return sample_means
```

**How it works:**
1. Draw `n_experiments` samples, each of size `n`, from the population
2. Compute the mean of each sample → this gives us the **sampling distribution**
3. Compare the observed mean and standard error against the CLT's predictions

---

## Relationship to the Law of Large Numbers

The **LLN** and the **CLT** are complementary:

| | Law of Large Numbers | Central Limit Theorem |
|---|---|---|
| **What it says** | $\bar{X}_n \to \mu$ as $n \to \infty$ | $\bar{X}_n \sim \mathcal{N}(\mu, \sigma^2/n)$ for large $n$ |
| **What it tells us** | The sample mean converges to the true mean | *How* it converges — via a normal distribution |
| **Type of result** | Convergence in probability | Convergence in distribution |
| **Practical use** | Justifies using sample means as estimates | Justifies confidence intervals, hypothesis tests, p-values |

The LLN guarantees the sample mean gets close to the true mean. The CLT tells us the **shape of the uncertainty** around that convergence.

---

## Key Takeaways

| Aspect | Detail |
|---|---|
| **Core idea** | Sample means become normally distributed as sample size grows, regardless of the population distribution |
| **Standard error** | $\sigma / \sqrt{n}$ — decreases with more data, but with diminishing returns |
| **Requirements** | Finite mean and finite variance (rules out heavy-tailed distributions like Cauchy) |
| **Speed of convergence** | Symmetric distributions: n ≈ 5–10 is often enough; heavily skewed: n ≈ 30–100+ |
| **Why it matters** | It's the foundation for hypothesis testing, confidence intervals, and most of classical inference |
| **Real-world impact** | Quality control, polling, A/B testing, medical trials — all rely on the CLT |

The Central Limit Theorem is arguably the most important result in all of statistics. It explains why the normal distribution appears so frequently in nature and provides the theoretical backbone for making inferences from data.
