# 🚢 Titanic Survival Analysis & Prediction

Analyzed 891 Titanic passenger records to identify the factors that drove survival and to predict survival outcomes, framed as an insurance risk-assessment case. The data was cleaned and enriched in Python, machine learning models were built and compared, and the findings were presented in an interactive Power BI dashboard.

**Tools:** Python (Pandas, NumPy, Matplotlib, Scikit-learn) · Power BI · Excel

---

## 🧹 Data Cleaning
- Imputed 177 missing ages using the average age for each gender and class
- Filled missing embarkation ports with the most common value
- Removed fare outliers and dropped low-quality columns (Cabin, Ticket)

## 🔧 Feature Engineering
- Created age groups, family size, travel-companion type and fare bands
- Built a custom survival-scoring model that labels each passenger as Low, Mid or High survival

## 📊 Key Insights
| Factor | Survival rate |
|---|---|
| Women vs men | 74% vs 19% |
| 1st vs 3rd class | 62% vs 24% |
| Children aged 0-4 | 68% |
| With family vs alone | 50% vs 30% |

## 🤖 Machine Learning
| Model | Accuracy |
|---|---|
| **Naive Bayes** | **80%** |
| KNN | 78% |
| Decision Tree | 77% |

K-Means clustering segmented passengers into 3 groups by age, fare and class.

## 📈 Dashboard
![Dashboard](dashboard.png)

## 📁 Files
| File | Description |
|---|---|
| `train.xlsx` | Original dataset ([Kaggle](https://www.kaggle.com/c/titanic)) |
| `Titanic_Cleaned.xlsx` | Cleaned dataset with survival scores |
| `DataMining_Titanic (1).ipynb` | Python notebook: cleaning, analysis and models |
| `DataMining.pbix` | Power BI dashboard |
| `Titanic Analysis.pdf` | Full project report |

---

*Team project, Data Mining course, Alexandria University.*
**Team:** Menna Metwally, Muaz Sulaiman, Kareem Amr, Ziad Mohamed Ahmed, Ramy Ahmed, Mohamed Youssef

📫 **Menna Metwally** – [LinkedIn link] – [Email]
