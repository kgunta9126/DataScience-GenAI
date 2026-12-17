# Data Science & Generative AI Project Portfolio

A collection of data analysis and machine-learning projects. The repository currently contains exported HTML notebooks and one PDF report; the source datasets are not included. Each project summary below links to its full report and highlights the question, analysis or models, and the main takeaways.

Colab-ready Jupyter notebooks are available in the [`notebooks/`](notebooks/) folder. The original HTML reports are kept alongside them at the repository root.

## Project index

| Project | Focus | Main methods |
| --- | --- | --- |
| [E-News Express](#e-news-express--landing-page-ab-test) | Landing-page engagement and subscriptions | Exploratory analysis, hypothesis tests |
| [EasyVisa](#easyvisa--visa-certification-prediction) | Visa application certification | Classification, imbalance handling, model comparison |
| [FoodHub](#foodhub--food-ordering-analysis) | Food-ordering business analysis | Exploratory analysis and business recommendations |
| [INN Hotels](#inn-hotels--booking-cancellation-prediction) | Booking cancellation risk | Logistic regression, decision trees |
| [ReCell](#recell--used-device-price-modeling) | Used-device resale prices | Exploratory analysis, linear regression |
| [Trade&Ahead](#tradeahead--stock-segmentation) | Stock segmentation for investment research | K-Means, hierarchical clustering |

## E-News Express — landing-page A/B test

**Question.** Does the new landing page improve reader engagement and subscription conversion compared with the existing page?

**Approach.** Exploratory data analysis and statistical hypothesis tests compare time spent and conversion between control and treatment groups, using a two-sample t-test and a two-proportion z-test. One-way ANOVA and a chi-square test are used to examine differences by preferred language.

**Findings and outcome.** In the analyzed sample, readers spent an average of 6.22 minutes on the new page versus 4.53 minutes on the old page, and the report finds the new page's conversion rate to be significantly higher. It does not find a significant difference in time spent across the English, Spanish, and French language groups. The report recommends adopting the new page and prioritizing further checks of French-language copy rather than building separate page designs based on language.

**Keywords:** A/B testing, hypothesis testing, conversion rate, engagement, two-sample t-test, chi-square test, landing page.

**Notebooks:** [Open in Colab](https://colab.research.google.com/github/kgunta9126/DataScience-GenAI/blob/main/notebooks/ENews_Express_Learner_Notebook_Full_Code_Kiranmai_Gunta.ipynb) · [.ipynb file](notebooks/ENews_Express_Learner_Notebook_Full_Code_Kiranmai_Gunta.ipynb) · [HTML report](ENews_Express_Learner_Notebook_Full_Code_Kiranmai_Gunta.html)

## EasyVisa — visa certification prediction

**Question.** Can application information help identify factors associated with employment visa certification and support earlier application review?

**Approach.** The notebook builds a classification workflow with data cleaning, feature engineering (including converting wages to yearly equivalents), class-imbalance experiments, and model comparison. It evaluates decision tree, K-nearest neighbors, random forest, gradient-boosting, and XGBoost classifiers. Recall is emphasized because the project prioritizes identifying certifiable applications.

**Findings and outcome.** Education, prior job experience, wage unit, and prevailing wage are highlighted as important predictors. The report compares models using original, oversampled, and undersampled training data, then tunes leading candidates; it reports choosing a final model to maximize recall on held-out data. Its suggested use is a pre-screening aid, not an automated decision. Any real-world use would require legal review, strong fairness and bias testing, privacy safeguards, and meaningful human oversight.

**Keywords:** classification, visa certification, class imbalance, SMOTE, recall, feature importance, model evaluation, fairness.

**Notebooks:** [Open in Colab](https://colab.research.google.com/github/kgunta9126/DataScience-GenAI/blob/main/notebooks/EasyVisa_FullCode_Solution_KiranmaiGunta05102026.ipynb) · [.ipynb file](notebooks/EasyVisa_FullCode_Solution_KiranmaiGunta05102026.ipynb) · [HTML report](EasyVisa_FullCode_Solution_KiranmaiGunta05102026.html)

## FoodHub — food-ordering analysis

**Question.** The repository contains a FoodHub project report focused on analysis of a food-ordering business.

**Approach and findings.** The 53-page PDF is the source artifact for this project. Its detailed methods, metrics, and recommendations should be read directly in the report; this README does not infer specific numerical findings from the filename alone.

**Keywords:** FoodHub, food ordering, business analysis, project report.

**Report:** [FoodHub project report (PDF)](FoodHUBProject-KiranmaiGunta01012026.pdf)

## INN Hotels — booking cancellation prediction

**Question.** Can hotel bookings at risk of cancellation be identified early enough to support revenue and reservation planning?

**Approach.** The analysis explores booking patterns, prepares and encodes data, and compares logistic regression with decision-tree models. It checks multicollinearity, tunes and post-prunes a decision tree, and evaluates classification performance, including precision, recall, F1-score, and ROC-AUC.

**Findings and outcome.** The report selects a tuned, post-pruned decision tree as its primary model for its interpretability and cancellation recall. On the reported test set, it achieves 87% accuracy; for canceled bookings, precision is 0.82 and recall is 0.77. Longer lead time, higher average room price, fewer special requests, and online booking are among the factors associated with cancellation in the analysis. The notebook recommends using predictions to prioritize follow-up, not as a guarantee that a booking will cancel.

**Keywords:** cancellation prediction, classification, decision tree, logistic regression, feature importance, recall, hotel revenue.

**Notebooks:** [Open in Colab](https://colab.research.google.com/github/kgunta9126/DataScience-GenAI/blob/main/notebooks/INN_Hotels_DecisionTree_Analysis_FullCode_Kiranmai.ipynb) · [.ipynb file](notebooks/INN_Hotels_DecisionTree_Analysis_FullCode_Kiranmai.ipynb) · [HTML report](INN_Hotels_DecisionTree_Analysis_FullCode_Kiranmai.html)

## ReCell — used-device price modeling

**Question.** Which device and market attributes are associated with the resale price of used phones and tablets?

**Approach.** The notebook performs exploratory and bivariate analysis, prepares device attributes, and fits a linear regression model. It checks regression assumptions and interprets model coefficients.

**Findings and outcome.** In the analyzed data and fitted model, RAM and original normalized price are strong positive price signals, while device age is associated with a lower resale price. Camera specifications also contribute positively. The report translates these associations into inventory and pricing considerations, including prioritizing desirable specifications and managing device age. These are sample-specific model associations, not causal effects or guaranteed resale values.

**Keywords:** regression, used-device pricing, resale value, feature analysis, model assumptions, inventory strategy.

**Notebooks:** [Open in Colab](https://colab.research.google.com/github/kgunta9126/DataScience-GenAI/blob/main/notebooks/ReCell_Final_Report_Kiranmai_Gunta.ipynb) · [.ipynb file](notebooks/ReCell_Final_Report_Kiranmai_Gunta.ipynb) · [HTML report](ReCell_Final_Report_Kiranmai_Gunta.html)

## Trade&Ahead — stock segmentation

**Question.** Can listed stocks be grouped into interpretable profiles to support risk-aware portfolio research?

**Approach.** The project analyzes 340 NYSE-listed stocks, caps extreme values (winsorization), scales features, and compares K-Means clustering with hierarchical clustering using Ward linkage. The number of K-Means clusters is assessed with elbow and silhouette analysis.

**Findings and outcome.** The analysis reports two K-Means clusters and broadly similar groupings from hierarchical clustering. It characterizes one group as relatively stable/value-oriented and the other as more volatile, then discusses how segmentation could inform diversified portfolio research. These clusters are exploratory and should not be treated as personalized investment advice or as a substitute for fundamental analysis.

**Keywords:** unsupervised learning, K-Means, hierarchical clustering, Ward linkage, silhouette analysis, stock segmentation, risk profiles.

**Notebooks:** [Trade&Ahead in Colab](https://colab.research.google.com/github/kgunta9126/DataScience-GenAI/blob/main/notebooks/Trade%20Ahead-USL_Project_LearnerNotebook_FullCode_Kiranmai.ipynb) · [.ipynb file](notebooks/Trade%20Ahead-USL_Project_LearnerNotebook_FullCode_Kiranmai.ipynb) · [Duplicate copy in Colab](https://colab.research.google.com/github/kgunta9126/DataScience-GenAI/blob/main/notebooks/USL_Project_LearnerNotebook_FullCode_Kiranmai.ipynb) · [.ipynb file](notebooks/USL_Project_LearnerNotebook_FullCode_Kiranmai.ipynb)

**HTML reports:** [Trade&Ahead notebook](Trade%20Ahead-USL_Project_LearnerNotebook_FullCode_Kiranmai.html) · [Duplicate copy](USL_Project_LearnerNotebook_FullCode_Kiranmai.html)

## Notes

- Findings and performance metrics are specific to the datasets and methods in the linked reports; they are not claims of production readiness.
- The two Trade&Ahead HTML files are identical copies of the same notebook.
- Data files are not included, so reproducing the analyses may require obtaining the original datasets and recreating the notebook environments.
