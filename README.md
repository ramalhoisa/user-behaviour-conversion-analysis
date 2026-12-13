# User Behaviour and Conversion Funnel Analysis

**Product Analytics | A/A/B Testing | Statistical Analysis**

![Python](https://img.shields.io/badge/Python-0B2948?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-0B2948?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-0B2948?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-0B2948?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-0B2948?style=flat-square)
![SciPy](https://img.shields.io/badge/SciPy-0B2948?style=flat-square)
![Statsmodels](https://img.shields.io/badge/Statsmodels-0B2948?style=flat-square)
![Product Analytics](https://img.shields.io/badge/Product_Analytics-CB942F?style=flat-square)

---

## ✦ Project Overview

This project analyses user behaviour in a mobile application that sells food products.

The main goal is to understand the customer journey, identify possible conversion problems and evaluate whether changing the application's fonts affects user behaviour.

The project includes data preprocessing, exploratory data analysis, conversion funnel analysis and A/A/B testing.

## ✦ Business Objectives

- Understand user behaviour within the application.
- Analyse conversion rates between purchase stages.
- Identify the main drop-off points.
- Evaluate the impact of font changes using A/A/B testing.
- Develop recommendations to improve the customer experience.

## ✦ Dataset

The dataset used in this project is `logs_exp_us.csv`, provided during the TripleTen Data Analytics Bootcamp.

| Indicator | Result |
|---|---:|
| Original event records | 244,126 |
| Duplicate records removed | 413 |
| Events analysed | 240,887 |
| Unique users analysed | 7,534 |
| Experimental groups | 3 |
| Analysis period | 1–7 August 2019 |

The original dataset is not included in this repository.

## ✦ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| SciPy | Statistical testing |
| Statsmodels | Proportion tests |
| Jupyter Notebook | Analysis and documentation |

## ✦ Analysis Process

1. Data loading and initial inspection.
2. Data cleaning and preprocessing.
3. Exploratory data analysis.
4. Conversion funnel analysis.
5. A/A/B testing and hypothesis testing.
6. Business recommendations.

## ✦ Conversion Funnel Analysis

| Event | Unique users | Relative conversion |
|---|---:|---:|
| Main Screen | 7,419 | 100% |
| Offers Screen | 4,593 | 61.91% |
| Cart Screen | 3,734 | 50.33% |
| Successful Payment | 3,539 | 47.70% |

The largest reduction occurred between the main screen and the offers screen, with 2,826 fewer users (38.09%).

The conversion rate between the cart and payment screens was 94.78%.

A total of 3,429 users performed all four funnel events.

These results compare unique user counts by event. They do not confirm the chronological order of individual user journeys.

## ✦ A/A/B Testing

The experiment compares three groups:

| Group | Application version |
|---|---|
| 246 — Control A1 | Original fonts |
| 247 — Control A2 | Original fonts |
| 248 — Experimental B | New fonts |

The statistical analysis includes:

- Chi-square goodness-of-fit test.
- Two-proportion Z-tests.
- Statistical hypothesis testing.
- Bonferroni correction for multiple comparisons.

A total of 21 statistical tests were performed, including 20 proportion tests and one chi-square test.

No statistically significant differences were found at the 5% significance level.

The Bonferroni correction was applied to the 20 proportion tests to reduce the risk of false positives.

## ✦ Key Findings

- The largest reduction in user participation occurred between the main screen and the offers screen.
- The cart-to-payment conversion rate was 94.78%.
- The payment-to-main-screen user ratio was 47.70%.
- No statistically significant differences were found between the two control groups.
- No statistically significant effect of the new fonts was detected at the 5% significance level.

## ✦ Business Recommendations

- Investigate navigation between the main screen and the offers screen.
- Test improvements to product visibility and customer engagement.
- Continue monitoring the checkout and payment experience.
- Consider a controlled rollout of the new fonts, as the experiment did not detect significant harm to user behaviour.
- Use further experiments to evaluate possible improvements.

The absence of statistically significant differences does not prove that the two font versions are equivalent.

## ✦ Skills Developed

- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Product analytics
- Conversion funnel analysis
- Statistical hypothesis testing
- A/A/B testing
- Data-driven decision-making

## ✦ Future Improvements

- Analyse the chronological order of user events.
- Investigate individual customer journeys.
- Calculate the statistical power of future experiments.
- Improve the visual presentation of statistical results.

## ✦ Project Files

- [Jupyter Notebook — Complete Analysis](user-behaviour-analysis.ipynb)

## ✦ How to Run the Project

1. Download the Jupyter Notebook from this repository.
2. Obtain `logs_exp_us.csv` from an authorised source.
3. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scipy statsmodels
   ```

4. Update the dataset path in the notebook.
5. Open the notebook in Jupyter Notebook or VS Code.
6. Run all cells in order.

## ✦ About the Author

**Isabella Ramalho Daniel | Junior Data Analyst**

This academic project was developed during the TripleTen Data Analytics Bootcamp, with a focus on product analytics, statistical testing and user behaviour.

[![GitHub](https://img.shields.io/badge/GitHub-0B2948?style=flat-square&logo=github&logoColor=white)](https://github.com/ramalhoisa)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0B2948?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/ramalhoisa)

---

<p align="center">
  ⭐ <i>Keep moving forward.</i>
</p>
