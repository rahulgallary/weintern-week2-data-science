# WeIntern Pvt Ltd - Week 2 Data Science Assignment

End-to-end sales data analysis and prediction project built in Google Colab using Python. It covers data cleaning, exploratory data analysis (EDA), and machine learning models to predict order sales.

## Project Files
- `week2_sales_analysis.ipynb` — Complete notebook with Task 1, Task 2, and Task 3
- `raw_sales_data.csv` — Original uncleaned dataset
- `cleaned_sales_data.csv` — Final cleaned dataset used for EDA
- `encoded_sales_data.csv` — One-hot encoded dataset used for ML modeling
- `missing_heatmap_before.png` — Missing values visualization before cleaning
- `missing_heatmap_after.png` — Missing values visualization after cleaning

## Task 1: Data Cleaning
- Removed duplicate rows and standardized text spacing, casing, and short codes (e.g., `M`/`F`, `Upi`).
- Removed currency symbols (`Rs.`, `₹`) and commas from `unit_price` and `sales`.
- Fixed mixed date formats in `order_date` (`2022-01-02` to `2024-12-30`).
- Handled extreme outliers using IQR capping and filled missing values (including mode imputation for categorical columns).
- Exported `cleaned_sales_data.csv` (1,500 cleaned orders) and one-hot encoded `encoded_sales_data.csv`.

### Missing Values Check
| Before Cleaning | After Cleaning |
| :---: | :---: |
| ![Missing Values Before](missing_heatmap_before.png) | ![Missing Values After](missing_heatmap_after.png) |

## Task 2: Exploratory Data Analysis (EDA)
Analyzed overall KPIs, distributions, monthly trends, product categories, regions/cities, customer segments, payment/shipping modes, discount vs. profit, marketing spend vs. sales, and numeric correlations.

- **Total Sales:** `[Total Sales]`
- **Total Profit:** `[Total Profit]`
- **Average Order Value:** `[Avg Order Value]`
- **Average Customer Rating:** `[Avg Customer Rating]`
- **Best / Lowest Sales Month:** `[Best Month]` / `[Lowest Month]`
- **Top Category & Region:** `[Top Category]` | `[Top Region]`
- **Key Correlations:** `discount_pct` vs. `profit` = `[corr]`, `marketing_spend` vs. `sales` = `[corr]`

## Task 3: Sales Prediction (Machine Learning)
- Loaded `encoded_sales_data.csv` and dropped `profit` (to avoid data leakage) along with `order_id`, `order_date`, and `city`.
- Used `[Number of features]` numeric and one-hot encoded features with an **80/20 train-test split** (`random_state=42`).

### Model Comparison
| Model | R² Score | MAE | RMSE |
| :--- | :---: | :---: | :---: |
| Linear Regression | `[LR R2]` | `[LR MAE]` | `[LR RMSE]` |
| Random Forest Regressor | `[RF R2]` | `[RF MAE]` | `[RF RMSE]` |

- **Best Model:** `[Best Model]`
- **Top Predictive Features (Random Forest):** `[Feature 1]`, `[Feature 2]`, `[Feature 3]`

## Tools Used
- Python (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`)
- Google Colab

## How to Run
1. Download `week2_sales_analysis.ipynb` and `raw_sales_data.csv` (or open directly in Google Colab).
2. Upload the CSV files into the Colab Files panel if running cells individually.
3. Run all cells in sequence.
