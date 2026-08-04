# Applied Machine Learning Portfolio

Four notebook-based case studies covering classification, regression, time-series forecasting, and unsupervised learning. The work emphasizes problem framing, exploratory analysis, feature engineering, leakage-aware preprocessing, baseline comparison, model selection, tuning, diagnostics, and decision-oriented interpretation.

## Project index

| # | Study | Approach | Reported outcome | Notebook |
| --- | --- | --- | --- | --- |
| 01 | Predictive maintenance classification | Feature engineering, SMOTE, pipelines, tree ensembles, randomized search, recall-oriented evaluation | Tuned Random Forest selected; 99% overall test accuracy reported on 4,000 observations | [Open notebook](notebooks/01-predictive-maintenance-classification.ipynb) |
| 02 | Housing price regression | Robust preprocessing, outlier analysis, linear and ensemble regressors, stacking, permutation importance | Best model reported R² of 0.573 | [Open notebook](notebooks/02-housing-price-regression.ipynb) |
| 03 | Energy-demand forecasting | Stationarity tests, SARIMAX, automated and manual search, residual diagnostics, GARCH volatility bands | Forecasts produced for gas, electricity, and water consumption; best search RMSE of 67.82 recorded | [Open notebook](notebooks/03-energy-demand-forecasting.ipynb) |
| 04 | Customer segmentation | Hierarchical clustering, K-Means, Gaussian mixtures, PCA/LDA, explainable cluster profiling | Six-cluster K-Means solution selected with silhouette score 0.427 | [Open notebook](notebooks/04-customer-segmentation.ipynb) |

The figures above are results recorded in the notebooks. They should be interpreted in the context of each notebook's dataset, split strategy, assumptions, and evaluation design rather than as external benchmark claims.

## Skills demonstrated

- Reproducible preprocessing with scikit-learn and imbalanced-learn pipelines
- Feature engineering informed by domain context and exploratory analysis
- Baseline-first comparison across linear, tree-based, kernel, and ensemble models
- Hyperparameter optimization with grid and randomized search
- Evaluation beyond a single score: confusion matrices, ROC curves, residuals, learning curves, and feature importance
- Classical forecasting with stationarity checks, seasonal structure, diagnostics, and uncertainty modelling
- Translating clusters and model outputs into operational or business insights

## Repository layout

```text
notebooks/          Executed analyses and recorded results
README.md           Portfolio guide and result summary
requirements.txt    Shared Python dependencies
```

## Running the notebooks

Create an isolated environment and launch JupyterLab:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1`.

### Data notes

The source datasets are not redistributed in this repository. To reproduce an analysis, obtain the relevant dataset through its original course or public source and update the corresponding `read_csv` path. Executed outputs are retained so the methodology and recorded findings can still be reviewed without the original data.

## Academic context

These case studies were completed as assessed artificial-intelligence and machine-learning coursework at Singapore Polytechnic. The repository has been reorganized for portfolio use while preserving the original notebook analyses.

## Author

[Law Wei Tin](https://github.com/LawWeiTin)
