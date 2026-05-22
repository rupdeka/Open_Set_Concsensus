# SVM Open-Set Rejection with Weight Exploration & Consensus Analysis

## Files Included

### Main Notebook
- **SVM_OpenSet_Rejection_Covertype_WITH_WEIGHT_EXPLORATION.ipynb**
  - Enhanced version with weight exploration and consensus analysis
  - 72 total cells (47 original + 25 new)
  - Ready to run in Google Colab or Jupyter

### Documentation
- **WEIGHT_EXPLORATION_GUIDE.md** - Detailed guide to all new sections and features

## Quick Start

1. **Open the notebook** in Google Colab or Jupyter
2. **Run all cells** - Takes ~10-15 minutes for full exploration
3. **Check outputs**:
   - Console summaries
   - Generated visualizations
   - CSV result files

## New Sections Overview

### Core Analysis (Sections A-D)
- ✅ Score normalization for fair weighting
- ✅ Weight combination functions
- ✅ 5 consensus strategies (Majority, Weighted, Unanimous, Strict, Weighted Majority)
- ✅ 625 weight combinations × 5 strategies = 3,125 configurations evaluated

### Results & Visualization (Sections E-I)
- ✅ Top configurations by strategy
- ✅ KAE vs URE trade-off scatter plots
- ✅ Metrics distribution box plots
- ✅ Weight sensitivity heatmaps

### Analysis (Sections J-L)
- ✅ Consensus impact comparison
- ✅ CSV export functionality
- ✅ Final summary and recommendations

## Key Metrics

- **KAE** (Known Acceptance Efficiency): % of known class samples accepted
- **URE** (Unknown Rejection Efficiency): % of unknown class samples rejected
- **F1 Score**: Harmonic mean balancing KAE and URE

## Weight Exploration

### Configuration Space
- **Weight Range**: M1, M2, M3, M4 ∈ {0.1, 0.2, 0.3, 0.4, 0.5}
- **Total Combinations**: 5^4 = 625
- **Methods Evaluated**: 5 consensus strategies
- **Total Evaluations**: 3,125

### Consensus Strategies
1. **Weighted Combination** - Adaptive threshold on weighted score
2. **Majority Voting** - Accept if ≥2 methods accept
3. **Weighted Majority** - Weighted voting with method weights
4. **Unanimous** - All 4 methods must accept
5. **Strict** - At least 3 methods must accept

## Output Files

### Visualizations
- `kae_ure_tradeoff_consensus.png` - Trade-off analysis (5 strategies)
- `metrics_distribution_consensus.png` - Box plots of KAE/URE/F1
- `weight_sensitivity_heatmap.png` - F1 sensitivity to M1 & M2 weights

### CSV Results
- `weight_exploration_detailed.csv` - All 625 configurations
- `consensus_strategy_comparison.csv` - Strategy comparison
- `top_15_configurations.csv` - Best configurations
- `summary_statistics.csv` - Statistical summary

## Expected Results

You'll discover:
- ✨ Optimal weight combinations for your data
- 📊 Trade-offs between known acceptance and unknown rejection
- 🎯 Best-performing consensus strategy
- 📈 Sensitivity of performance to weight changes
- 🔍 Stability and robustness of different strategies

## System Requirements

- Python 3.6+
- Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn, scipy
- 2GB+ RAM
- ~15 minutes execution time

## Next Steps

1. Upload notebook to Google Colab or run locally
2. Execute all cells to generate results
3. Analyze visualizations and CSVs
4. Select optimal configuration for deployment
5. Fine-tune weight ranges if needed

---

**Enhanced Notebook Version**: 1.0  
**Created**: May 2026  
**Total Cells**: 72 (47 original + 25 new)
