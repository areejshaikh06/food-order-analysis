#  What Factors Drive Food Order Value?

**An analysis of 50,000 Indian food delivery orders to understand what makes people spend more.**

> Built as part of my BSc Economics (with Data Science focus) at Northeastern University London.

---

## 📊 Dataset

| **Property** | **Details** |
|--------------|-------------|
| **Source** | Kaggle - Food Ordering Behavior (India, 50K Orders) |
| **Link** | [View on Kaggle](https://www.kaggle.com/datasets/rhythmghai/food-ordering-behavior-india-50k-orders) |
| **Size** | 50,000 rows, 19 columns |
| **Target Variable** | `order_value` |
| **Type** | Synthetic dataset generated to mimic real-world food ordering behavior |

**Key Variables Analyzed:**
- `order_value` (target variable)
- `mood` (Celebrating, Happy, Lazy, Stressed)
- `hunger_level` (High, Medium, Low)
- `company` (Partner, Friends, Alone, Family)
- `rainy_weather` (Yes/No)
- `order_time` (Morning, Afternoon, Evening, Night)

##  Key Questions

1. **Does hunger level affect how much people spend?**
2. **Which single factor (mood, hunger, company, weather, time) matters most?**
3. **What combinations of factors drive the highest order values?**

##  Tools Used

| **Tool** | **Purpose** |
|----------|-------------|
| Python (pandas) | Data loading, cleaning, preprocessing, and aggregation |
| Python (matplotlib) | Data visualization (bar charts) |
| Jupyter Notebook | Interactive analysis environment |

##  Key Findings

### 1. Company Type Matters Most
- **Partner orders:** ₹551 (highest)
- **Family orders:** ₹542 (lowest)
- **Difference:** ₹9 — the largest gap among single factors

### 2. Other Factors Have Minimal Impact Alone
- **Mood, hunger, weather, and time of day** showed only ₹2-5 differences between highest and lowest groups
- **Surprising finding:** Hunger level had almost no effect on order value (less than ₹3 difference)

### 3. The Best Combination
- **Top combination:** Partner + Happy + High hunger = **₹570** average order value
- **Second highest:** Alone + Stressed + High hunger = **₹567**
- **Pattern:** Partner appears in 3 of the top 4 company + mood combinations

### 4. Challenging Assumptions
- A Kaggle discussion suggested "Celebrating" mood would drive the highest spending
- **My analysis found "Happy" outperformed "Celebrating" by ₹10** — highlighting the importance of checking assumptions with data

##  Limitations

### Data Limitations
- **Synthetic dataset** — not collected from real customers; results may not reflect actual behavior
- **Small effect sizes** — most differences were only ₹2-15, which may not be practically significant

### Analysis Limitations
- **Only analyzed average order value** — didn't consider profit margins, delivery fees, discount effectiveness, or customer lifetime value
- **No statistical testing** — didn't perform significance tests (t-tests, ANOVA) to confirm if differences are meaningful
- **No demographic analysis** — didn't include age, city, or income level in the main analysis

### Recommendations for Future Work
- Validate findings with real transaction data
- Include profit margins instead of just order value
- Test if differences are statistically significant
- Add demographic variables to see if they interact with contextual factors

---

## Business Implications

Food delivery apps could build better recommendation systems by:

- **Using company type** as a primary signal (suggest premium items for partner orders)
- **Considering mood and hunger** as secondary signals, not primary drivers
- **Acknowledging that small effect sizes** suggest price and restaurant choice may be more important to study next

## 🛠 Setup Notes

This notebook was built using **pandas 2.0**. If you see `FutureWarning` messages, they are due to the `observed` parameter changing default behavior in pandas 3.0. The code runs without errors. To silence the warnings, add `observed=False` to each `.groupby()` call.

## 📁 Files

| **File** | **Description** |
|----------|-----------------|
| `food_order_analysis.ipynb` | Jupyter notebook with full analysis and visualizations |
| `food_ordering_behavior_dataset.csv` | The dataset used for this analysis (50K rows) |
| `README.md` | This file |

##  References

- [Kaggle Dataset](https://www.kaggle.com/datasets/rhythmghai/food-ordering-behavior-india-50k-orders)
- [Kaggle Discussion](https://www.kaggle.com/datasets/rhythmghai/food-ordering-behavior-india-50k-orders/discussion/684461) — referenced when comparing "Celebrating" vs. "Happy" mood findings

---

## 📬 Contact

**Areej Shaikh**  
BSc Economics (with Data Science focus)  
Northeastern University London  
[GitHub](https://github.com/areejshaikh06) • [LinkedIn](https://www.linkedin.com/in/areej-shaikh/)

*Built in 2025 as part of my first-year data science project.*
