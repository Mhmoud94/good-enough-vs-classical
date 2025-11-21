# Methodology and Mathematical Framework

## Problem Formulation

### Sequential Selection Problem
Given a sequence of $n$ candidates arriving in random order:
- Candidates must be evaluated one at a time
- Each candidate must be accepted or rejected immediately
- No recall of previously rejected candidates
- Objective: Select a candidate meeting quality criteria

### Success Criteria
- **Classical**: Select the single best candidate (rank = 1)
- **Good Enough**: Select a candidate in the top 5% (percentile ≥ 0.95)

## Classical Secretary Problem

### Optimal Strategy
The classical solution uses the **37% rule** (more precisely, 1/e):

1. **Exploration Phase**: Observe and reject first $r$ candidates where $r = \lfloor n/e \rfloor$
2. **Selection Phase**: Choose the first candidate better than all observed in exploration
3. **Default**: If no such candidate exists, select the last candidate

### Mathematical Proof (Sketch)
Let $P(r)$ be the probability of selecting the best candidate when exploration ends at position $r$:

$$P(r) = \sum_{i=r+1}^{n} P(\text{best is at position } i) \times P(\text{select at } i | \text{best at } i)$$

$$P(r) = \sum_{i=r+1}^{n} \frac{1}{n} \times \frac{r}{i-1} = \frac{r}{n} \sum_{i=r+1}^{n} \frac{1}{i-1}$$

As $n \to \infty$, this sum approximates:

$$P(r) \approx \frac{r}{n} \ln\left(\frac{n}{r}\right)$$

Taking the derivative and setting to zero:
$$\frac{d}{dr}\left[\frac{r}{n} \ln\left(\frac{n}{r}\right)\right] = 0$$

This yields $r^* = n/e \approx 0.368n$, giving maximum success probability:
$$P(r^*) = 1/e \approx 0.368$$

### Implementation Details

```r
classical_secretary <- function(pool_size, distribution) {
  # Generate candidate scores
  candidates <- generate_candidates(pool_size, distribution)
  
  # Exploration phase: 37% of pool
  n_explore <- floor(pool_size * 0.37)
  explored <- candidates[1:n_explore]
  best_explored <- max(explored)
  
  # Selection phase: first better than all explored
  for (i in (n_explore + 1):pool_size) {
    if (candidates[i] > best_explored) {
      return(select(i))
    }
  }
  
  # Default: last candidate
  return(select(pool_size))
}
```

## Good Enough Strategy

### Strategy Formulation
The Good Enough approach modifies the classical strategy:

1. **Variable Exploration**: Explore fraction $f \in [0.10, 0.37]$ of candidates
2. **Threshold Estimation**: Compute $\hat{q}_{0.95}$ = 95th percentile of explored
3. **Satisficing Selection**: Choose first candidate where $x_i \geq \hat{q}_{0.95}$
4. **Default**: If no candidate meets threshold, select the last one

### Theoretical Justification

**Simon's Satisficing Principle**: When optimization is costly or uncertain, satisficing (selecting "good enough" options) can be more efficient than optimizing.

**Key Insight**: By relaxing the objective from "best" (rank = 1) to "very good" (top 5%), we:
- Increase the target set size from 1 to $0.05n$ candidates
- Reduce required exploration to estimate quality distribution
- Improve success probability at the cost of absolute optimality

### Threshold Estimation
The estimated threshold $\hat{q}_p$ from sample of size $m = fn$ is:

$$\hat{q}_p = X_{(\lceil pm \rceil)}$$

where $X_{(k)}$ is the $k$-th order statistic.

For large samples, by the Central Limit Theorem:
$$\hat{q}_p \sim N(q_p, \frac{p(1-p)}{mf(q_p)^2})$$

where $f(q_p)$ is the probability density at the true $p$-th percentile.

### Implementation Details

```r
good_enough_simple <- function(pool_size, exploration_rate, 
                               target_percentile, distribution) {
  # Generate candidate scores
  candidates <- generate_candidates(pool_size, distribution)
  
  # Exploration phase: variable fraction
  n_explore <- floor(pool_size * exploration_rate)
  explored <- candidates[1:n_explore]
  
  # Estimate threshold
  estimated_threshold <- quantile(explored, target_percentile)
  
  # Selection phase: first meeting threshold
  for (i in (n_explore + 1):pool_size) {
    if (candidates[i] >= estimated_threshold) {
      return(select(i))
    }
  }
  
  # Default: last candidate
  return(select(pool_size))
}
```

## Performance Metrics

### Success Rate
Proportion of simulations achieving target percentile:

$$\text{Success Rate} = \frac{1}{N}\sum_{i=1}^{N} \mathbb{1}(\text{percentile}_i \geq p_{\text{target}})$$

### Search Time  
Average stopping position as fraction of pool:

$$\text{Search Time} = \frac{1}{N}\sum_{i=1}^{N} \frac{\text{stopping position}_i}{n}$$

### Percentile Difference
Mean absolute deviation from target:

$$\text{Percentile Diff} = \frac{1}{N}\sum_{i=1}^{N} |\text{percentile}_i - p_{\text{target}}|$$

### Regret Measures

**Proportional Regret**:
$$R_{\text{prop}} = \frac{x_{\text{best}} - x_{\text{selected}}}{x_{\text{best}}}$$

**Range Regret**:
$$R_{\text{range}} = \frac{x_{\text{best}} - x_{\text{selected}}}{x_{\text{best}} - x_{\text{worst}}}$$

## Simulation Design

### Monte Carlo Framework
For each scenario $(n, f, p, D)$:
- $n$ = pool size $\in \{50, 100, 1000\}$
- $f$ = exploration rate $\in \{0.10, 0.15, 0.20, 0.25, 0.30, 0.37\}$
- $p$ = target percentile $= 0.95$
- $D$ = distribution $\in \{\text{Normal, Gamma, Lognormal, Exponential, Poisson}\}$

Run $N = 500$ independent simulations and compute performance metrics.

### Candidate Score Distributions

**Normal**: $X \sim N(50, 15)$

**Lognormal**: $X \sim \text{Lognormal}(3.5, 0.5)$

**Gamma**: $X \sim \text{Gamma}(\alpha=2, \beta=10)$

**Exponential**: $X \sim \text{Exp}(\lambda=0.05)$

**Poisson**: $X \sim \text{Poisson}(\lambda=50)$

All scores normalized to $[0, 100]$ scale:
$$X_{\text{norm}} = \frac{X - X_{\min}}{X_{\max} - X_{\min}} \times 100$$

### Statistical Analysis
For each metric, compute:
- Mean: $\bar{x} = \frac{1}{N}\sum_{i=1}^N x_i$
- Standard error: $SE = \frac{s}{\sqrt{N}}$ where $s$ is sample standard deviation
- 95% Confidence interval: $[\bar{x} - 1.96 \cdot SE, \bar{x} + 1.96 \cdot SE]$

## Comparative Analysis

### Why Good Enough Outperforms

1. **Target Relaxation**: Top 5% vs top 1% increases achievable success probability
2. **Optimal Exploration**: 20-25% balances learning vs opportunity cost better than fixed 37%
3. **Threshold Adaptation**: Percentile-based threshold adjusts to distribution shape
4. **Larger Selection Window**: More candidates available after shorter exploration

### Trade-off Space

The performance space is characterized by two dimensions:
- **Quality**: Success rate (how often target is achieved)
- **Speed**: Search time (proportion of pool examined)

Good Enough dominates Classical on both dimensions:
- Higher quality (~80% vs ~70%)  
- Lower search time (~50% vs ~66%)

This is a **Pareto improvement** - better on both criteria.

## Robustness Analysis

### Across Pool Sizes
Performance pattern holds for $n \in \{50, 100, 1000\}$, suggesting:
- Results are not artifacts of small-sample behavior
- Strategy scales to realistic decision problems

### Across Distributions
Consistent performance across all tested distributions:
- Symmetric (Normal)
- Right-skewed (Lognormal, Gamma, Exponential)
- Discrete (Poisson)

This indicates the Good Enough strategy is **distribution-agnostic** and robust to assumption violations.

## Limitations and Extensions

### Current Limitations
1. **No recall**: Cannot return to rejected candidates
2. **No costs**: Search time not monetized
3. **Known distribution**: Threshold estimation assumes i.i.d. sampling
4. **Single objective**: Only considers percentile rank

### Potential Extensions
1. **Recall mechanism**: Allow return to previous candidates (at a cost)
2. **Cost functions**: Incorporate search costs and time discounting
3. **Online learning**: Update threshold as more candidates observed
4. **Multi-attribute**: Extend to multi-dimensional candidate evaluation
5. **Strategic candidates**: Model candidates who may decline offers

## References

### Foundational Papers
- Ferguson, T. S. (1989). "Who Solved the Secretary Problem?" *Statistical Science*
- Gilbert, J. P., & Mosteller, F. (1966). "Recognizing the maximum of a sequence" *Journal of the American Statistical Association*

### Behavioral Economics
- Simon, H. A. (1956). "Rational choice and the structure of the environment" *Psychological Review*
- Schwartz, B. (2004). *The Paradox of Choice*

### Recent Applications  
- Todd, P. M., & Miller, G. F. (1999). "From Pride and Prejudice to Persuasion: Satisficing in mate search" *Simple Heuristics That Make Us Smart*
