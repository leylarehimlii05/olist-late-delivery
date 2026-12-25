# Olist late delivery prediction

This project predicts whether an online order will arrive late, using only what is known when the customer buys. The data is the Olist e-commerce dataset from Kaggle (about 96,000 delivered orders from Brazil).

I picked this topic because late deliveries clearly hurt reviews: late orders average 2.27 stars, on-time orders 4.29.

## Results

I compared logistic regression with a very simple rule: the shorter the promised delivery time, the higher the risk. I tested both on 11 different months, and the model was better in 10 of them.

![Model and simple rule by month](images/model_vs_rule.png)

The exception was August 2018. Promised delivery times became much shorter that month, and the model had hardly seen such orders before. Because of this, the simple rule also won on my final test period.

| | Average of 11 months | Final test (Jun-Aug 2018) |
|---|---|---|
| Random guess | 0.077 | 0.036 |
| Simple rule | 0.085 | 0.121 |
| Logistic regression | 0.160 | 0.079 |

The scores are PR-AUC, higher is better.

I also tried a random forest, but it overfitted, so I kept logistic regression.

## Notes on the approach

- Only 6.8% of orders are late, so I used PR-AUC instead of accuracy.
- I split the data by date, not randomly, because the model has to work on future orders.
- I did not use the delivery date or the review as features, since they are not known at purchase.
- The model can rank orders by risk, but it is not accurate enough to say for sure which ones will be late.

## Files

| File | What it is |
|---|---|
| `01_late_delivery.ipynb` | The full analysis and models |
| `images` | Charts from the notebook |
| `requirements.txt` | Python packages |

## Running it

Download the [dataset from Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). In Google Colab, put the CSV files in a Drive folder called `olist-ml` and run `01_late_delivery.ipynb`. On your own computer, put them in a `data` folder next to the notebook and install the packages with `pip install -r requirements.txt`.
