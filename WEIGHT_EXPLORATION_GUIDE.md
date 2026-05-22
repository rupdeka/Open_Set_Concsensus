# Weight Exploration & Consensus Analysis - Enhancement Guide

## Overview
Added **25 new cells** to the original 47-cell notebook, creating a comprehensive framework for exploring weighted combinations of M1, M2, M3, M4 methods and analyzing consensus strategies.

---

## 📊 New Sections Added

### **Section A: Score Normalization for Fair Weighting**
- Normalizes all method scores (M1, M2, M3, M4) to [0, 1] range
- Ensures fair weighting by using min-max normalization
- Prepares scores for weighted combination

### **Section B: Weight Combination Functions**
Defines core functions:
- `compute_weighted_score()` - Combine M1-M4 with specified weights
- `apply_threshold()` - Apply decision threshold
- `compute_metrics()` - Calculate KAE, URE, and F1 scores

**Key Metrics:**
- **KAE (Known Acceptance Efficiency)**: Proportion of known class samples ACCEPTED
- **URE (Unknown Rejection Efficiency)**: Proportion of unknown class samples REJECTED
- **F1 Score**: Harmonic mean of KAE and URE

### **Section C: Consensus Strategies**
Implements 4 consensus voting methods:

1. **Majority Voting**: Accept if ≥2 out of 4 methods accept
2. **Weighted Majority**: Weighted voting using method weights (threshold: 0.5)
3. **Unanimous**: All 4 methods must accept
4. **Strict (≥3)**: At least 3 out of 4 methods must accept

### **Section D: Weight Space Exploration**
- **Weight Range**: [0.1, 0.2, 0.3, 0.4, 0.5]
- **Total Combinations**: 5^4 = 625 weight configurations
- **For Each Configuration**: Evaluates all 5 strategies
- **Total Evaluations**: 625 × 5 = 3,125 configurations

**Process:**
```
For each (w1, w2, w3, w4) combination:
  1. Compute normalized weighted score
  2. Apply adaptive threshold (10th percentile of known classes)
  3. Get individual method decisions
  4. Apply all 4 consensus strategies
  5. Calculate KAE, URE, F1 for each strategy
  6. Store results
```

### **Section E: Results Summary & Best Configurations**
- Lists top 5 configurations for each strategy
- Shows best F1 scores
- Displays average F1 scores

### **Section F: Detailed Comparison Table**
- Creates comprehensive 15-row comparison table
- Shows all strategies side-by-side
- Includes weights and performance metrics

### **Section G: Visualization - KAE vs URE Trade-off**
**Creates:** 5 scatter plots (one per strategy)
- X-axis: Known Acceptance Efficiency (KAE)
- Y-axis: Unknown Rejection Efficiency (URE)
- Color: F1 Score (viridis colormap)
- Star marker: Best configuration

**File:** `kae_ure_tradeoff_consensus.png`

### **Section H: Visualization - Metrics Distribution**
**Creates:** 3 box plots comparing strategies
- KAE distribution across strategies
- URE distribution across strategies
- F1 distribution across strategies

**File:** `metrics_distribution_consensus.png`

### **Section I: Visualization - Weight Sensitivity Heatmap**
**Creates:** 5 heatmaps (one per strategy)
- X-axis: M2 Weight (w2)
- Y-axis: M1 Weight (w1)
- Values: F1 scores averaged over M3 & M4 weights
- Helps identify optimal weight ranges

**File:** `weight_sensitivity_heatmap.png`

### **Section J: Consensus Impact Analysis**
- Creates comparison DataFrame across all strategies
- Shows average KAE, URE, F1 for each strategy
- Displays variability (StdDev)
- Identifies:
  - Best average performance
  - Best maximum F1
  - Most stable KAE
  - Most stable URE

### **Section K: Export Results to CSV**
Saves 4 CSV files:
1. `weight_exploration_detailed.csv` - All 625 configurations with all metrics
2. `consensus_strategy_comparison.csv` - Strategy comparison summary
3. `top_15_configurations.csv` - Top 15 best configurations
4. `summary_statistics.csv` - Statistical summary

### **Section L: Final Summary & Recommendations**
- Displays final analysis summary
- Highlights best strategy
- Shows overall best configuration across all strategies
- Provides actionable insights

---

## 🔍 Key Features

### Weight Exploration
- **Comprehensive**: Tests 625 different weight combinations
- **Fair**: Normalizes scores before weighting
- **Adaptive**: Uses percentile-based thresholds

### Consensus Strategies
- **Multiple Options**: 5 different voting approaches
- **Flexible**: Can adapt voting rules based on application needs
- **Comparative**: Easy to compare performance across strategies

### Evaluation Metrics
- **KAE Focus**: How well known classes are accepted
- **URE Focus**: How well unknown classes are rejected
- **F1 Balance**: Harmonic mean for overall performance

### Visualizations
- **Trade-off Analysis**: See KAE vs URE relationships
- **Distribution Comparison**: Compare strategies statistically
- **Sensitivity Analysis**: Identify optimal weight ranges
- **Publication-ready**: High-resolution (300 dpi) outputs

---

## 📈 Usage Guide

### Running the Notebook
1. Run all original cells (1-47) first to train models and establish baseline
2. Run new cells (48-72) to explore weights and consensus strategies
3. Visualizations are auto-generated and saved to working directory

### Interpreting Results
- **Higher F1** = Better balance between KAE and URE
- **Pareto frontier** = Trade-off between accepting knowns and rejecting unknowns
- **Weight patterns** = Which methods are most important for your data

### Customizing Parameters
You can modify:
- `weight_ranges` - Change from [0.1, 0.2, 0.3, 0.4, 0.5] to other values
- `consensus_threshold` - Adjust voting thresholds
- `threshold_percentile` - Change from 10th to different percentile

---

## 📋 Output Summary

### Visualizations Generated
1. `kae_ure_tradeoff_consensus.png` - KAE vs URE scatter plots (5 strategies)
2. `metrics_distribution_consensus.png` - Box plots of metric distributions
3. `weight_sensitivity_heatmap.png` - F1 sensitivity to w1 vs w2

### CSV Files Generated
1. `weight_exploration_detailed.csv` - Complete results (625 rows)
2. `consensus_strategy_comparison.csv` - Strategy summary
3. `top_15_configurations.csv` - Best configurations
4. `summary_statistics.csv` - Statistical analysis

### Console Output
- Top configurations for each strategy
- Detailed comparison table (15 best configs)
- Consensus impact analysis
- Final recommendations

---

## 💡 Key Insights to Expect

### Trade-offs
- **Weighted Combination**: Best overall flexibility
- **Majority Voting**: Balanced, moderate acceptance/rejection
- **Weighted Majority**: Honors individual method importance
- **Unanimous**: Most conservative (lowest false positives)
- **Strict**: Medium-conservative approach

### Weight Patterns
- Different methods likely have different importance
- Sensitivity heatmaps show which weights matter most
- Some combinations may dominate others

### Consensus Benefits
- Multiple strategies provide robustness
- Consensus voting typically improves generalization
- Can reduce variance in performance

---

## 🎯 Next Steps

1. **Run the notebook** to explore weight combinations
2. **Analyze visualizations** to understand trade-offs
3. **Select best strategy** based on your application needs
4. **Refine weight ranges** if needed based on patterns observed
5. **Deploy optimal configuration** for production use

---

## 📝 Notes

- Total computation: Should complete in reasonable time (~minutes)
- Memory efficient: Processes all 625 combinations sequentially
- No external dependencies beyond original notebook requirements
- All visualizations saved at 300 DPI for publication quality

---

## Version Info
- Enhanced Notebook Version: 1.0
- Date Created: May 2026
- Total Cells: 72 (47 original + 25 new)
- New Code Lines: ~500 lines of analysis code
