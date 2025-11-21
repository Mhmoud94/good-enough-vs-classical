# Quick Start Guide

Get up and running with the Good Enough vs Classical Strategy simulation in 5 minutes.

## Prerequisites

- R version 4.0 or higher
- RStudio (recommended) or any R environment

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/good-enough-vs-classical.git
cd good-enough-vs-classical
```

### 2. Install Dependencies

Open R or RStudio and run:

```r
install.packages("tidyverse")
```

That's it! The tidyverse package includes all necessary dependencies (ggplot2, dplyr, tidyr, etc.).

## Running the Simulation

### Basic Run (Default Parameters)

```r
# In R console or RStudio
source("method2__updated.R")
```

This will:
- Run 97,500 simulations (500 per scenario)
- Test 3 pool sizes × 5 distributions × 6+1 strategies
- Take approximately 30-60 seconds
- Generate the plot automatically
- Save results to `plot_comprehensive_tradeoff.png`

### Expected Output

```
Starting simulation study...

Total scenarios: 195
Simulations per scenario: 500
Total simulations: 97500

Progress: 10/195 scenarios (5.1%) | Elapsed: 3.5s | ETA: 65.0s
Progress: 20/195 scenarios (10.3%) | Elapsed: 7.2s | ETA: 63.8s
...
Progress: 190/195 scenarios (97.4%) | Elapsed: 56.3s | ETA: 1.5s

Simulation complete. Total time: 58.45 seconds
Total runs: 97500

Creating visualization...
Plot saved: plot_comprehensive_tradeoff.png

======================================================================
SUMMARY STATISTICS
======================================================================
...
```

## Customizing the Simulation

### Modify Pool Sizes

```r
# Edit line 163 in method2__updated.R
pool_sizes <- c(50, 100, 1000)  # Change to your desired sizes
# Example: pool_sizes <- c(25, 75, 200, 500)
```

### Adjust Exploration Rates

```r
# Edit line 164 in method2__updated.R
goodenough_exploration_rates <- c(0.10, 0.15, 0.20, 0.25, 0.30, 0.37)
# Example: goodenough_exploration_rates <- c(0.15, 0.20, 0.25, 0.30)
```

### Change Number of Simulations

```r
# Edit line 167 in method2__updated.R
n_simulations <- 500  # Reduce for faster testing
# Example for quick test: n_simulations <- 100
```

### Test Different Distributions

```r
# Edit line 166 in method2__updated.R
distributions <- c("normal", "lognormal", "gamma", "exponential", "poisson")
# Example: distributions <- c("normal", "gamma")  # Test fewer distributions
```

### Modify Target Percentile

```r
# Edit line 165 in method2__updated.R
target_percentiles <- c(0.95)
# Example: target_percentiles <- c(0.90, 0.95, 0.99)  # Test multiple targets
```

## Quick Tests

### Fast Test Run (1-2 minutes)

```r
# Modify these lines for quick testing:
pool_sizes <- c(100)  # Single pool size
goodenough_exploration_rates <- c(0.20, 0.25)  # Two rates
distributions <- c("normal")  # Single distribution
n_simulations <- 100  # Fewer simulations

# This reduces runtime to ~2-5 seconds
```

### Comprehensive Run (5-10 minutes)

```r
# For more thorough analysis:
pool_sizes <- c(25, 50, 100, 500, 1000)
n_simulations <- 1000
# This increases runtime to ~5-10 minutes but gives more precise estimates
```

## Understanding the Output

### Console Output

The script prints:
1. **Progress updates** every 10 scenarios
2. **Summary statistics** comparing strategies
3. **Key metrics**: Success rates, search times, exploration rates

### Plot File

- **File name**: `plot_comprehensive_tradeoff.png`
- **Size**: 14" × 11" at 300 DPI
- **Format**: High-quality PNG suitable for papers/presentations

### Reading the Plot

**Axes**:
- X: Mean stopping time (lower = faster decisions)
- Y: Success rate (higher = better outcomes)

**Panels**:
- Columns: Different pool sizes (N)
- Rows: Different distributions

**Visual Elements**:
- Circles: Classical strategy
- Triangles: Good Enough strategy
- Colors: Exploration rates (red = 10%, dark blue = 37%)
- Size: Mean percentile difference

**Interpretation**:
- Good Enough (triangles) appear lower (faster) and higher (better) than Classical (circles)
- Optimal Good Enough uses 20-25% exploration (lighter blue)

## Troubleshooting

### Error: Package not found

```r
# Solution: Install tidyverse
install.packages("tidyverse")
```

### Error: Cannot write to file

```r
# Solution: Check write permissions in working directory
getwd()  # Check current directory
setwd("path/to/writable/directory")  # Change if needed
```

### Warning: Long runtime

```r
# Solution: Reduce simulation parameters for testing
n_simulations <- 100  # Instead of 500
pool_sizes <- c(100)  # Test with one size first
```

### Plot looks different

The plot appearance may vary slightly depending on:
- R version
- ggplot2 version
- System fonts
- Display resolution

This is normal and doesn't affect the results.

## Next Steps

After running the basic simulation:

1. **Read METHODOLOGY.md** to understand the mathematics
2. **Read RESULTS.md** for detailed findings
3. **Experiment** with different parameters
4. **Adapt** the code for your specific use case
5. **Contribute** improvements back to the project

## Getting Help

If you encounter issues:

1. Check the [Issues](https://github.com/YOUR_USERNAME/good-enough-vs-classical/issues) page
2. Search for similar problems
3. Create a new issue with:
   - Error message
   - R version (`R.version.string`)
   - Operating system
   - Code that reproduces the error

## Performance Tips

### For Faster Runs
- Reduce `n_simulations` to 100-200 for testing
- Test with fewer pool sizes and distributions first
- Use parallel processing (requires modification of code)

### For More Accurate Results
- Increase `n_simulations` to 1000 or more
- Test more exploration rates
- Add more pool sizes
- Compute bootstrap confidence intervals

### Memory Management

For very large simulations:
```r
# Clear intermediate results periodically
rm(list = setdiff(ls(), c("all_results", "summary_results")))
gc()  # Force garbage collection
```

## Reproducibility

The script uses `set.seed(123)` for reproducibility. To get identical results:
1. Use the same R version
2. Use the same package versions
3. Don't modify the seed

To get different random samples:
```r
# Change line 3 in method2__updated.R
set.seed(456)  # Use any integer
```

## Additional Resources

- [README.md](README.md) - Overview and main documentation
- [METHODOLOGY.md](METHODOLOGY.md) - Mathematical details
- [RESULTS.md](RESULTS.md) - Detailed findings and analysis
- [Original Secretary Problem Paper](https://projecteuclid.org/journals/statistical-science/volume-4/issue-3/Who-Solved-the-Secretary-Problem/10.1214/ss/1177012493.full) - Ferguson (1989)
