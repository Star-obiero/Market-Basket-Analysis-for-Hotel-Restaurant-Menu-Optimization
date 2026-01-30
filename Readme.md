# Market Basket Analysis for Hotel Restaurant Menu Optimization

## 📊 Project Overview

This project implements **Association Rule Learning** using the **Apriori algorithm** to analyze customer purchasing patterns at a major hotel restaurant in France. The goal is to identify which meal combinations are frequently purchased together, enabling the hotel manager to create strategic product bundling offers (e.g., "Customers who bought X also bought Y").

The analysis was conducted on 7,501 customer transactions to uncover meaningful associations between different menu items.

## 🎯 Business Objective

The hotel manager wants to:
- Understand which meals are frequently purchased together
- Create attractive bundling offers to increase sales
- Optimize menu recommendations
- Improve customer satisfaction through personalized suggestions

## 🛠️ Technologies Used

- **Python 3.x**
- **Libraries:**
  - `pandas` - Data manipulation and analysis
  - `numpy` - Numerical computations
  - `matplotlib` - Data visualization
  - `apyori` - Apriori algorithm implementation

## 📁 Dataset

**File:** `Market_Basket_Optimisation.csv`

- **Records:** 7,501 transactions
- **Format:** Each row represents a customer transaction with items purchased
- **Items per transaction:** Variable (up to 20 items per transaction)
- **Sample items:** chicken, light cream, pasta, escalope, olive oil, ground beef, shrimp, etc.

## 🔍 Methodology

### Algorithm Selection

Both **Apriori** and **Eclat** algorithms were tested for this analysis. **Apriori was selected** as it provided the best results for identifying actionable association rules.

### Apriori Parameters

The model was configured with the following parameters:

- **Minimum Support:** 0.003 (0.3%) - Items must appear in at least 0.3% of transactions
- **Minimum Confidence:** 0.2 (20%) - Rules must be correct at least 20% of the time
- **Minimum Lift:** 3 - Association must be at least 3 times more likely than random
- **Rule Length:** 2 items (antecedent → consequent)

### Key Metrics Explained

1. **Support:** Frequency of items appearing together in transactions
   - Formula: Support(A → B) = (Transactions containing both A and B) / (Total transactions)

2. **Confidence:** Likelihood that item B is purchased when item A is purchased
   - Formula: Confidence(A → B) = Support(A, B) / Support(A)

3. **Lift:** Strength of association between items
   - Formula: Lift(A → B) = Confidence(A → B) / Support(B)
   - Lift > 1: Positive correlation (items bought together more often than random)
   - Lift = 1: No correlation
   - Lift < 1: Negative correlation

## 📈 Key Findings

### Top 9 Association Rules (Sorted by Lift)

| Rank | If Customer Buys | Recommend | Support | Confidence | Lift |
|------|------------------|-----------|---------|------------|------|
| 1 | Fromage Blanc | Honey | 0.33% | 24.51% | 5.16 |
| 2 | Light Cream | Chicken | 0.45% | 29.06% | 4.84 |
| 3 | Pasta | Escalope | 0.59% | 37.29% | 4.70 |
| 4 | Pasta | Shrimp | 0.51% | 32.20% | 4.51 |
| 5 | Whole Wheat Pasta | Olive Oil | 0.80% | 27.15% | 4.12 |
| 6 | Tomato Sauce | Ground Beef | 0.53% | 37.74% | 3.84 |
| 7 | Mushroom Cream Sauce | Escalope | 0.57% | 30.07% | 3.79 |
| 8 | Herb & Pepper | Ground Beef | 1.60% | 32.35% | 3.29 |
| 9 | Light Cream | Olive Oil | 0.32% | 20.51% | 3.11 |

### Actionable Insights

1. **Strongest Association:** Customers buying **fromage blanc** are 5.16 times more likely to buy **honey** - perfect for a cheese & honey pairing promotion

2. **High-Value Combinations:**
   - Light Cream + Chicken (4.84x lift)
   - Pasta + Escalope (4.70x lift)
   - Pasta + Shrimp (4.51x lift)

3. **Most Frequent Rule:** Herb & Pepper → Ground Beef appears in 1.6% of all transactions with strong lift (3.29x)

## 💡 Business Recommendations

### 1. Bundle Offers
- Create "Fromage Blanc & Honey" combo pack
- Offer "Light Cream with Chicken" meal deal
- Bundle "Pasta with Choice of Escalope or Shrimp"

### 2. Menu Placement
- Place escalope near pasta dishes on menu
- Position olive oil near whole wheat pasta
- Suggest ground beef when customers order tomato sauce or herb & pepper

### 3. Cross-Selling Strategy
- Train staff to recommend honey to customers ordering fromage blanc
- Automated recommendation system: "Customers who bought X also enjoyed Y"

### 4. Promotional Campaigns
- "Perfect Pairing" promotions for top 5 combinations
- Discounts on bundle purchases to increase average transaction value

## 🚀 How to Run the Project

### Prerequisites
```bash
pip install numpy pandas matplotlib apyori
```

### Execution Steps

1. **Clone or download the project files**
```bash
# Ensure you have the following files:
# - apriori.ipynb
# - Market_Basket_Optimisation.csv
```

2. **Run the Jupyter Notebook**
```bash
jupyter notebook apriori.ipynb
```

3. **Execute cells sequentially**
   - Install dependencies (cell 1)
   - Import libraries (cell 2)
   - Load dataset (cell 3)
   - Train Apriori model (cell 4)
   - View results (cells 5-9)

### Expected Output

The notebook will generate:
- Raw association rules from the Apriori algorithm
- Organized DataFrame with all rules
- Top 10 rules sorted by lift value

## 📊 Model Performance

- **Total Rules Discovered:** 9 high-quality association rules
- **Processing Time:** Fast (< 1 second for 7,501 transactions)
- **Rule Quality:** All rules have lift > 3.0, indicating strong associations

## 🔄 Future Enhancements

1. **Dynamic Parameters:** Implement grid search to optimize min_support, min_confidence, and min_lift
2. **Temporal Analysis:** Analyze seasonal patterns in item associations
3. **Customer Segmentation:** Apply clustering before association rule mining
4. **Visualization:** Create network graphs showing item relationships
5. **Real-time Recommendations:** Deploy model as API for point-of-sale systems
6. **Multi-item Rules:** Extend to 3-item combinations (A, B → C)

## 📝 Project Structure

```
├── apriori.ipynb                      # Main Jupyter notebook with analysis
├── Market_Basket_Optimisation.csv     # Transaction dataset
└── README.md                          # Project documentation
```

## 👥 Use Case

**Industry:** Hospitality (Hotel & Restaurant)  
**Department:** Food & Beverage Management  
**Application:** Menu Optimization, Cross-selling, Revenue Enhancement

## 📚 References

- Agrawal, R., & Srikant, R. (1994). Fast algorithms for mining association rules. VLDB Conference.
- Apyori Documentation: [https://pypi.org/project/apyori/](https://pypi.org/project/apyori/)

## 🤝 Contributing

This project was developed to help hotel management make data-driven decisions about menu offerings and promotional strategies. Feedback and suggestions for improvement are welcome!

## 📧 Contact

For questions or collaboration opportunities, please reach out through the project repository.

---

**Note:** This analysis compared both Apriori and Eclat algorithms, with Apriori producing superior results for this specific dataset and business context.