# Rock vs Mine Prediction

Tells rocks from mines using sonar returns.

## How it works

- Data: `Data/sonar data.csv` (208 samples, 60 frequency readings each)
- Model: logistic regression

## Result

76% accuracy on the held-out test split.

## Run it

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook "Copy_of_Rock_vs_Mine_Prediction.ipynb"
```
