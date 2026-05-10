# Market Basket Analysis

## Business Problem

The objective of this project is to analyze customer purchasing behavior using Market Basket Analysis.  
The project identifies product associations and helps businesses improve cross-selling, product placement, promotions, and recommendation systems.

---

## Dataset Description

The dataset contains transactional purchase records with the following columns:

- Transaction ID
- Customer ID
- Transaction Date
- Product ID
- Product Name
- Quantity
- Unit Price

Each row represents a product purchased within a transaction.

---

## Data Cleaning Summary

The following preprocessing steps were performed:

- Checked missing values
- Removed invalid quantities
- Verified data types
- Removed duplicate records
- Cleaned transaction-product combinations

The cleaned dataset was used for analysis.

---

## Basket Preparation Method

The dataset was converted into basket format where:

- Rows represent transactions
- Columns represent products
- Values are converted into binary format:
  - 1 = Product purchased
  - 0 = Product not purchased

This basket format was used for the Apriori algorithm.

---

## Frequent Itemsets Summary

Frequent itemsets were generated using the Apriori algorithm.

A minimum support value of 0.02 was selected to identify meaningful product combinations.

Some highly frequent products and itemsets were identified successfully.

---

## Association Rules Summary

Association rules were generated using:

- Support
- Confidence
- Lift

Rules with higher lift values indicate stronger product relationships.

The generated rules helped identify products that are frequently purchased together.

---

## Top Rules with Interpretation

### Rule 1
- Antecedent: MB026
- Consequent: MB027, MB025
- Lift: 11.36

Interpretation:
Customers purchasing MB026 are also likely to purchase MB027 and MB025 together.

---

### Rule 2
- Antecedent: MB027, MB025
- Consequent: MB026
- Lift: 11.36

Interpretation:
Customers purchasing MB027 and MB025 are highly likely to purchase MB026.

---

### Rule 3
- Antecedent: MB016
- Consequent: MB018, MB017
- Lift: 10.47

Interpretation:
Customers buying MB016 also tend to purchase MB018 and MB017 together.

---

## Final Business Recommendations

- Bundle strongly associated products together
- Place related products near each other in stores
- Use association rules for cross-selling
- Create combo offers and promotional campaigns
- Improve recommendation systems using purchasing patterns

These recommendations can improve customer experience and increase sales.

# How to Run the Project

## Step 1: Clone the Repository

```bash
git clone <repository-link>
```

## Step 2: Open the Project Folder

```bash
cd project-folder
```

## Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

## Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

## Step 5: Open the Notebook

Open the `.ipynb` notebook file and run all cells sequentially.

## Step 6: View Results

The notebook will generate:
- Frequent itemsets
- Association rules
- Visualizations
- Business recommendations

---

# Conclusion

This project successfully analyzed customer purchasing behavior using Market Basket Analysis techniques. By applying the Apriori algorithm and association rule mining, meaningful relationships between products were identified.

## Key Findings
- Frequently purchased product combinations were discovered.
- Strong association rules helped identify cross-selling opportunities.
- Products with high lift and confidence values showed strong customer buying patterns.
- The analysis can help businesses improve product placement, bundle offers, and recommendation systems.

## Business Impact
- Increase sales through smart product recommendations.
- Improve customer shopping experience.
- Optimize marketing and promotional strategies.
- Enhance inventory planning based on purchasing trends.

Overall, this project demonstrates how data-driven insights can help businesses make better strategic decisions using customer transaction data.
