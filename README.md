# Instacart: Market Basket Analysis and Next Basket Recommendation

This project uses 3.4 million Instacart orders to answer two questions:
which products are bought together, and which products a customer will buy in their next order.

- **Market basket analysis:** Apriori finds product pairs and association rules (support, confidence, lift).
- **Next basket recommender:** a scikit-learn pipeline (feature creation, imputing, Gradient Boosting) predicts which previously bought products a customer will buy again. "You may also like" items come from the rules.
- **Evaluation:** ROC-AUC, PR-AUC and Precision/Recall/F1 at K, compared with two baselines (popular items and personal favourites).

**Main result:** the tuned pipeline reaches ROC-AUC ≈ 0.82 and F1@10 ≈ 0.32, against ≈ 0.30 for personal favourites and ≈ 0.07 for popular items. It beats both baselines, but the gain over personal favourites is small.

**Data:** [Instacart Market Basket Analysis on Kaggle](https://www.kaggle.com/competitions/instacart-market-basket-analysis/data). The CSV files are not included in this repository.
