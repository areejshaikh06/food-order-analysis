What Factors Drive Food Order Value?

I built this project in my first year of university (2026) to understand what makes people spend more on food delivery. I used a Kaggle dataset with 50,000 orders from India to look at how mood, hunger, company, weather, and time of day affect order value.

The Dataset

The data came from Kaggle and had 50,000 rows and 19 columns. It is synthetic, so it was generated to mimic real ordering behaviour rather than being collected from actual customers. The main variable I focused on was order_value.

Dataset Information

| Property | Details |
|----------|---------|
| Source | Kaggle |
| Dataset Name | Food Ordering Behavior (India, 50K Orders) |
| Link | https://www.kaggle.com/datasets/rhythmghai/food-ordering-behavior-india-50k-orders |
| Size | 50,000 rows, 19 columns |
| Target Variable | order_value |
| Type | Synthetic |

Key variables I used:

| Variable | Description |
|----------|-------------|
| order_value | The amount spent on the order (target variable) |
| mood | Celebrating, Happy, Lazy, Stressed |
| hunger_level | High, Medium, Low |
| company | Partner, Friends, Alone, Family |
| rainy_weather | Yes or No |
| order_time | Morning, Afternoon, Evening, Night |

Tools Used

I used Python with pandas for data cleaning and analysis, and matplotlib for creating the charts. The analysis was done in a Jupyter notebook.

| Tool | Purpose |
|------|---------|
| Python (pandas) | Data loading, cleaning, and analysis |
| Python (matplotlib) | Data visualisation |
| Jupyter Notebook | Interactive analysis environment |

Key Findings

Company type had the biggest effect on order value. Orders with a partner averaged 551 rupees while orders with family averaged 542 rupees. That was a difference of about 9 rupees, which was larger than any other single factor I looked at.

| Factor | Highest | Lowest | Difference |
|--------|---------|--------|------------|
| Company | Partner (551) | Family (542) | 9 |
| Mood | Lazy (550) | Happy (545) | 5 |
| Hunger | High (550) | Medium (547) | 3 |
| Weather | No Rain (550) | Rain (546) | 4 |
| Time | Evening (550) | Morning (546) | 4 |

Mood, hunger, weather, and time of day all had smaller effects, with differences of only 2 to 5 rupees between the highest and lowest groups. This surprised me because I expected hunger to matter more.

When I combined factors, the highest value combination was Partner, Happy, and High hunger at 570 rupees. Interestingly, I found that Happy mood performed better than Celebrating mood by about 10 rupees. I had read a Kaggle discussion that suggested Celebrating would be highest, so it was interesting to see a different result in my analysis.

Top Combinations

| Combination | Average Order Value |
|-------------|---------------------|
| Partner + Happy + High hunger | 570 |
| Alone + Stressed + High hunger | 567 |
| Friends + Celebrating + Medium hunger | 567 |
| Alone + Lazy + Medium hunger | 565 |
| Friends + Stressed + Medium hunger | 563 |

What I Learned

One thing this project taught me is that even with a large dataset, the differences between groups were quite small, ranging from 2 to 15 rupees. That suggests that other factors like price sensitivity or restaurant choice might matter more than the contextual factors I analysed.

The dataset being synthetic is also a limitation, so the results might not reflect real customer behaviour. If I continued this project, I would want to test the findings with real transaction data and include profit margins or customer lifetime value rather than just order value.

Limitations

| Limitation | Description |
|------------|-------------|
| Synthetic data | The data was generated, not collected from real customers |
| Small effect sizes | Differences of only 2-15 rupees may not be meaningful for business decisions |
| No statistical testing | I did not run significance tests to confirm if differences are real or random |
| Limited scope | I only analysed order value, not profit margins or customer lifetime value |

Files in this Repository

| File | Description |
|------|-------------|
| food_ordering_analysis.ipynb | Jupyter notebook with full analysis |
| food_ordering_behavior_dataset.csv | The dataset used for the analysis |
| README.md | This file |

How to Run This

You can open the Jupyter notebook and run the cells in order. You will need pandas, numpy, and matplotlib installed. The dataset is included in the repository.

About the Author

I am a BSc Economics student at Northeastern University London with an interest in data science and quantitative analysis. This was my first data project and I enjoyed the process of asking a question, working with the data, and figuring out what it meant.

Find me on GitHub: https://github.com/areej-shaikh
