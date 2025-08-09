
## 🍽 Project 2 – Zomato Restaurant Data Analysis

### 🎯 Objective
Analyze Zomato restaurant data to understand customer preferences, online ordering behavior, and restaurant performance metrics for business insights.

### 📂 Project Work
1. **Data Understanding & Cleaning**
   - Converted ratings from `4.2/5` strings into float values.
   - Removed invalid rating entries (`NEW`, `-`).
   - Standardized `online_order` values to Yes/No.
   - Cleansed `approx_cost_for_two` by removing commas & converting to numeric.
   - Removed duplicate entries for unique restaurant records.

2. **Analytical Insights**
   - Determined the most common restaurant types via frequency distribution.
   - Calculated & visualized total votes per restaurant type.
   - Compared ratings for **online vs. offline** orders using box plots.
   - Explored **cost vs. rating** correlations.
   - Generated pivot tables & heatmaps for `order_type` vs. `restaurant_type`.

### 💡 Key Findings
- Online orders generally received **slightly higher ratings** than offline.
- Certain categories dominated offline orders, indicating opportunities for **digital adoption**.

### 🛠 Tools & Technologies
`Python`, `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`, `Jupyter Notebook`

---


