<div align="center">

# 🌳 Decision Tree vs. 📊 Naïve Bayes
### A Classifier Showdown

*Two classifiers. Two very different real-world problems. One question: which one calls it better?*

</div>


---

## 🎯 The Big Question

Given the same data, do a **Decision Tree** 🌳 and a **Naïve Bayes** 📊 classifier agree on what matters?

Spoiler: not really — and the disagreements are the interesting part. 👀

---

## 🏦 Task 1 — Will They Subscribe?

> *Bank Marketing Classification*

A Portuguese bank ran thousands of phone-call marketing campaigns. Using the [UCI Bank Marketing dataset](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing) 🔗, we predict whether a client will subscribe to a term deposit 💰.

| Model | 🎯 Accuracy | 📈 AUC-ROC | 🔍 Precision | 🕸️ Recall |
|---|:---:|:---:|:---:|:---:|
| 🌳 Decision Tree | **91.50%** ✅ | **0.9291** ✅ | **0.66** | — |
| 📊 Naïve Bayes | 75.69% | — | — | **0.82** ✅ |

💡 **Takeaway:** The Decision Tree is the disciplined, budget-conscious closer — it avoids wasting the bank's calling hours on unlikely leads. Naïve Bayes is the wide-net caster — great if the bank would rather over-call than miss a single prospect.

---

## 🎬 Task 2 — Hit or Flop?

> *Bollywood Box-Office Prediction*

1,698 Hindi movies 🎞️ (2005–2017) from the [Bollywood Movies dataset](https://www.kaggle.com/datasets/rishidamarla/bollywood-movies-dataset) 🔗, classified as **Hit** 🚀 (Revenue > Budget) or **Flop** 📉.

| Model | 🎯 Accuracy | 📈 AUC-ROC | 📉 Flop Recall |
|---|:---:|:---:|:---:|
| 🌳 Decision Tree | 78.53% | **0.8354** ✅ | **0.66** ✅ |
| 📊 Naïve Bayes | **79.12%** ✅ | 0.8287 | 0.44 |

💡 **Takeaway:** Naïve Bayes wins on the scoreboard but is a relentless optimist 🌈 — it predicts "Hit" so often that it misses over half the actual flops. For a producer trying to dodge the next box-office disaster 💥, the Decision Tree's sharper flop-detection makes it the safer bet.

---

## 🗂️ Repository Structure
```
.
├── Decision_tree_and_naive_bayes.ipynb   🧪 Both tasks, end to end
└── README.md                             📄 You are here
```

---

## 🔬 Under the Hood

1. 🧹 **Preprocessing** — label/one-hot encoding, stratified train/test split, `StandardScaler` for Naïve Bayes
2. 🤖 **Models** — `DecisionTreeClassifier(max_depth=5)` and `GaussianNB`
3. 📋 **Scorecard** — accuracy, AUC-ROC, precision, recall, F1, full classification reports, plus ⏱️ training-time and 💾 memory-footprint benchmarks

---

## ⚙️ Requirements

```bash
pip install pandas numpy scikit-learn
```

## ▶️ Running It

1. 📥 Grab the two datasets from the links above
2. 📁 Point the `file_path` variables in the notebook to your local copies
3. ▶️ Run `Decision_tree_and_naive_bayes.ipynb` start to finish

---

## 🏁 Verdict

Across both tasks, the **🌳 Decision Tree** is the more trustworthy all-rounder — better AUC-ROC, better balance between catching the misses and avoiding false alarms. **📊 Naïve Bayes** is fast and simple ⚡ but its independence assumption keeps tripping it up whenever features are correlated (exactly the situation in both of these datasets).

Both models are essentially free to train — even the ~30 MB bank marketing dataset finishes in well under a second ⏱️ — so the real deciding factor here is *which mistakes you can afford to make*. 🤔

<div align="center">

---
🌳 **Reliable & Balanced** &nbsp;|&nbsp; 📊 **Fast & Recall-Hungry** &nbsp;|&nbsp; 🏆 **Decision Tree takes it overall**

</div>
