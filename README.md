# Why do some Kickstarter campaigns reach their goals? (Python)

## Business question
What should a creator consider before launching a crowdfunding campaign?

## Dataset
[Kickstarter Projects (Kaggle)](https://www.kaggle.com/datasets/kemical/kickstarter-projects): 378,661 projects, 2009 to early 2018. The analysis uses 331,675 finished (successful or failed) campaigns. The data is not included here.

## Tools
Python in Google Colab: pandas, NumPy, Matplotlib, SciPy (chi-square, Cramér's V) and statsmodels (logistic regression). Built with AI assistance.

## Key findings
- 40.4% of finished campaigns succeeded.
- Success falls as the goal rises: 53.8% up to $1k, against 7.5% over $100k.
- Dance (65.4%), Theater (63.8%) and Comics (59.1%) succeed most; Technology (23.8%) least.
- Category (Cramér's V 0.22) and goal size (0.22) are much more strongly linked to success than launch weekday (0.03).
- In a logistic regression on a 50,000-campaign sample, a goal ten times larger is associated with about 45% lower odds of success, holding category and duration fixed.

![Success by category](category_success.png)
![Success by goal](goal_success.png)
![Category and goal](category_goal_heatmap.png)

## Recommendations
- Set the smallest goal that still covers the project.
- Compare your plan with past campaigns in the same category and goal range.
- Avoid an unnecessarily long campaign, and do not rely on choosing a particular weekday.

## Limitations
These are associations, not proof of cause. Cancelled campaigns are excluded, marketing and audience size are not in the data, and the data ends in early 2018.
