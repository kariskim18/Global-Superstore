# Global Superstore: Customer Analysis
I analyzed the Global Superstore dataset to identify customer purchasing trends, evaluate profitability, and explore their potential implications for e-commerce and marketing strategies.

<img src="Images/Finding1" alt="Finding1" width="500">
<img src="Images/Finding2" alt="Finding2" width="500">
<img src="Images/Finding3" alt="Finding3" width="500">

## Project Objectives
- Analyze customer purchasing behavior across different customer segments
- Identify high-value customers and evaluate their contribution to overall sales
- Examine the relationship between discount levels and profitability
- Translate data findings into potential business and marketing recommendations

## Data/Technologies Used
**Languages & Libraries:** Python, pandas, numpy, matplotlib.pyplot, seaborn, sqlite3

**Data Source:** Kaggle

## Key Findings
- **Customer Segmentation**: The consumer segment represents the largest customer group, but corporate customers generated the highest average sales per customer
- **Customer Value**: The top 10 customers accounted for 2.47% of total sales, and those who generate the most revenue aren't always the most profitable
- **Discount Strategy**: Profitability is inverse to discount levels. Transactions with discounts above 40% have a -74.13% profit margin, suggesting potential opportunities to reassess promotional pricing strategies.

## Methodology
- Imported the Global Superstore dataset using Pandas
- Inspected, cleaned, and prepared the dataset for analysis.
- Aggregated transaction data to evaluate customer sales, profitability, and purchasing behavior
- Used SQLite to store and query structured data.
- Created visualizations using Matplotlib and Seaborn to communicate findings.

## How to Run
1. **Clone the repository**
    ```bash
   git clone https://github.com/kariskim18/Global-Superstore.git
   cd Global-Superstore
   ```
2. **Install the required packages:**
   ```bash
   pip install -r requirements.txt

3. **Run the notebook:**
   ```bash
   jupyter notebook
   ```
