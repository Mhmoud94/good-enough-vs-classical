# Good Enough vs Classical Strategy: Sequential Selection Analysis

A Monte Carlo simulation study comparing the classical secretary problem strategy (37% rule) with a "Good Enough" satisficing approach across multiple probability distributions and pool sizes.

## Overview

This project explores two fundamental approaches to sequential decision-making:

- **Classical Strategy**: The optimal solution to the secretary problem, which explores exactly 37% of candidates and then selects the first candidate better than all previously seen
- **Good Enough Strategy**: A satisficing approach that explores a variable fraction of candidates and selects the first one meeting a predefined quality threshold (95th percentile)

## Key Findings

### Performance Comparison
- **Success Rate**: Good Enough achieves ~80% success rate vs ~70% for Classical
- **Search Time**: Good Enough stops at ~50% of pool vs ~66% for Classical  
- **Exploration Rate**: Good Enough optimal at 20-25% vs fixed 37% for Classical
- **Efficiency Gain**: ~15-20% faster decision time with ~10% higher success rate

### Robustness
The Good Enough strategy maintains superior performance across:
- Different pool sizes (N = 50, 100, 1000)
- Multiple distributions (Normal, Gamma, Lognormal, Exponential, Poisson)
- Various exploration rates (10% to 37%)

## Visualization

![Performance Comparison](plot_comprehensive_tradeoff.png)

The plot shows:
- **X-axis**: Mean stopping time (% of candidate pool)
- **Y-axis**: Success rate (% achieving top 5%)
- **Rows**: Different probability distributions
- **Columns**: Different pool sizes
- **Colors**: Exploration fractions (red = 10% to dark blue = 37%)
- **Shapes**: Circles = Classical, Triangles = Good Enough
- **Size**: Mean percentile difference from target

## Installation & Requirements

```r
# Required packages
install.packages("tidyverse")
```

## Usage

```r
# Run the complete simulation
source("method2__updated.R")

# The script will:
# 1. Run 500 simulations per scenario
# 2. Test 3 pool sizes × 5 distributions × 6 exploration rates
# 3. Generate performance metrics and visualization
# 4. Save results to plot_comprehensive_tradeoff.png
```

### Simulation Parameters

```r
pool_sizes <- c(50, 100, 1000)
exploration_rates <- c(0.10, 0.15, 0.20, 0.25, 0.30, 0.37)
distributions <- c("normal", "lognormal", "gamma", "exponential", "poisson")
n_simulations <- 500  # per scenario
```

## Methodology

### Classical Secretary Problem
The classical approach follows the optimal stopping rule:
1. Explore first 37% of candidates (reject all)
2. Select the first candidate after exploration phase that exceeds all previously observed
3. If no such candidate exists, select the last one

### Good Enough Strategy  
The satisficing approach uses a threshold-based rule:
1. Explore a variable fraction of candidates (10%-37%)
2. Estimate the 95th percentile from explored candidates
3. Select the first candidate meeting or exceeding this threshold
4. If no candidate meets threshold, select the last one

### Performance Metrics
- **Success Rate**: Percentage achieving target percentile (top 5%)
- **Search Time**: Proportion of pool examined before selection
- **Percentile Difference**: Distance from target quality level
- **Regret Measures**: Proportional and range-based regret

## Mathematical Background

### Classical 37% Rule (1/e)
The classical secretary problem proves that exploring 37% (≈1/e) and then selecting optimally maximizes the probability of choosing the best candidate (~37% success for absolute best).

### Good Enough Modification
Rather than seeking the absolute best, the Good Enough strategy:
- Accepts "good enough" candidates (95th percentile)
- Reduces exploration requirements (20-25% optimal)
- Achieves higher success rates for the relaxed criterion
- Stops earlier, increasing efficiency

## Results Interpretation

### Why Good Enough Outperforms

1. **Relaxed Objective**: Aiming for top 5% rather than absolute best increases achievable success rate
2. **Reduced Exploration**: Less exploration leaves more candidates to choose from
3. **Threshold Adaptation**: Percentile-based threshold adapts to sample distribution
4. **Robustness**: Performance maintains across diverse distributions

### Trade-offs

- Classical: Maximizes P(selecting best) but requires more search time
- Good Enough: Maximizes P(selecting top 5%) with faster decisions

## File Structure

```
.
├── README.md                          # This file
├── method2__updated.R                 # Main simulation script
└── plot_comprehensive_tradeoff.png    # Results visualization
```

## Simulation Details

**Total Scenarios**: 195  
**Simulations per Scenario**: 500  
**Total Simulations**: 97,500  
**Typical Runtime**: ~30-60 seconds (depends on hardware)

## Applications

This analysis is relevant to:
- **Hiring decisions**: When to stop interviewing and make an offer
- **Real estate**: When to stop viewing properties and make a purchase
- **Partner selection**: Dating and relationship decisions
- **Resource allocation**: Project selection and investment timing
- **Online shopping**: Product comparison and purchase decisions

## Future Work

Potential extensions:
- [ ] Test with recall (ability to return to previous candidates)
- [ ] Analyze with cost functions (time/search costs)
- [ ] Compare with machine learning approaches
- [ ] Test with non-independent candidate arrival
- [ ] Analyze with multiple decision makers

## References

1. Ferguson, T. S. (1989). "Who Solved the Secretary Problem?" *Statistical Science*, 4(3), 282-289.
2. Simon, H. A. (1956). "Rational choice and the structure of the environment." *Psychological Review*, 63(2), 129-138.
3. Schwartz, B. (2004). *The Paradox of Choice*. HarperCollins.

## License

MIT License - Feel free to use and modify for your research or applications.

## Author

Created as part of coursework in Risk Analysis and Statistical Learning.

## Contact

For questions or collaboration:
- Create an issue in this repository
- Submit a pull request with improvements

---

*Keywords: Secretary Problem, Optimal Stopping, Sequential Decision Making, Monte Carlo Simulation, Satisficing, Search Theory*
