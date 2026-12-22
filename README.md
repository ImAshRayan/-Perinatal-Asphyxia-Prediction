# Perinatal Asphyxia Prediction — Code

Code for the revised manuscript *"Perinatal Asphyxia Prediction Using Perinatal Features and an Ensemble Learning Framework with Transformer-Based Attention"*.

## Data
`Neonatal_Asphyxia_Dataset_full.xlsx` (Mendeley Data; see the Data availability section). 20,520 rows; the 20 rows without an outcome label are removed, leaving 20,500 records (8,696 asphyxia, 11,804 non-asphyxia). `Patient id` is never used as a model input.

## Notebooks
| Notebook | Contents | Manuscript item |
|---|---|---|
| `Data_Exploration_KDE_Correlation.ipynb` | KDE distributions, correlation matrix, missing-value and age checks | Figures 3–4 |
| `Perinatal_Asphyxia_Final_Model.ipynb` | Stratified 80:20 development/holdout split; mini LSTM, mini GRU, Ensemble (Table 5) and the proposed model with LSTM/GRU attention branches and a Transformer encoder branch (Table 6); five-fold stratified CV on the development set with fold-wise standardisation and early stopping; mean ± SD; corrected resampled paired t-test; holdout evaluation; training curves; SHAP | Tables 5–9, Figures 6, 8–11, statistical test |

Settings (Table 7): Adam, learning rate 0.001, batch size 32, up to 100 epochs, early stopping on validation loss (patience 3), dropout 0.5 in the recurrent branches, Transformer encoder with 2 heads, head size 32, feed-forward 32 and dropout 0.1, binary cross-entropy, threshold 0.5, random seed 42.

## Environment
Python 3.10+, packages in `requirements.txt`. All outputs are written to `results/`.
