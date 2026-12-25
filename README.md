# 📦 Predicting Late Deliveries (Olist)

![Python](https://img.shields.io/badge/Python-3-3776AB)
![scikit-learn](https://img.shields.io/badge/scikit--learn-classification-F7931E)
![Data](https://img.shields.io/badge/data-Olist%20on%20Kaggle-20BEFF)

A machine learning project that estimates, at the moment of purchase, how likely an online order is to arrive late. It uses about 96,000 delivered orders from Olist, a Brazilian e-commerce company.

**Why it matters:** late orders get **2.27** stars on average, on-time orders get **4.29**.

## 📊 Main results

The model beat a simple rule (shortest promised time = highest risk) in **10 of 11 months**.

![Model compared with a simple rule by month](images/model_vs_rule.png)

| | Validation (Apr-May 2018) | Test (Jun-Aug 2018) | Average of 11 months |
|---|---:|---:|---:|
| Random guess | 0.055 | 0.036 | 0.077 |
| Simple rule | 0.061 | **0.121** | 0.085 |
| Logistic regression | **0.160** | 0.079 | **0.160** |
| Random forest | 0.141 | - | - |

*The score is PR-AUC. Higher is better, and a random guess scores the same as the late rate. The random forest was dropped after validation.*

**The model lost to the rule on the final test, and I looked into why.** In August 2018 the median promised delivery time fell to 13 days, from 19 to 27 days in the earlier months. The model had seen very few orders with such short promises. This is an example of data drift, and it shows why a model needs monitoring and retraining.

## 🔍 What the data shows

- Only **6.8%** of orders are late, so accuracy is a misleading metric.
- Late deliveries peaked in March 2018, at 19.0% of orders.
- Alagoas has the highest late rate (21.4%) and Paraná the lowest (4.0%), among states with at least 300 orders.

![Late deliveries by month](images/late_by_month.png)

## 🧠 Method

1. **Target:** an order is late if it arrives after the estimated date.
2. **Features:** promised days, weekday, price, freight, weight, volume, number of items and sellers, customer and seller state. All are known at purchase, which avoids data leakage.
3. **Split:** by time. The model learns from the past and is tested on later orders.
4. **Models:** logistic regression and random forest, compared with a random guess and a simple rule.
5. **Check:** the experiment is repeated for 11 months, not only one test period.

## 📁 Files

| File | Content |
|---|---|
| [01_late_delivery.ipynb](01_late_delivery.ipynb) | Full analysis with results |
| [requirements.txt](requirements.txt) | Python packages |
| [images](images) | Charts from the notebook |

## ▶️ How to run

1. Download the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle.
2. **Google Colab:** put the CSV files in a Google Drive folder named `olist-ml`, open the notebook and choose *Runtime > Run all*.
3. **Your computer:** put the CSV files in a folder named `data` next to the notebook, then run:

```bash
pip install -r requirements.txt
jupyter notebook 01_late_delivery.ipynb
```

The dataset is not included in this repository.

## ⚠️ Limitations

- The model ranks orders by risk. It cannot say for certain which orders will be late.
- Only delivered orders are used, so cancelled and lost orders are not covered.

## 👩‍💻 Author

**Leyla Rahimli**, Computer Engineering graduate and Master's student in Artificial Intelligence, Baku
[GitHub](https://github.com/leylarehimlii05)
