# Zepto E-commerce SQL Data Analysis

A SQL project analyzing product-level data from Zepto (a quick-commerce grocery 
delivery platform) to uncover pricing, discount, inventory, and revenue insights.

## Dataset

The dataset (zepto_v2.csv) contains ~3,700 product listings with fields:
- Category – product category (e.g., Fruits & Vegetables, Snacks)
- name – product name
- mrp – maximum retail price (originally in paise)
- discountPercent – discount offered
- availableQuantity – units in stock
- discountedSellingPrice – final selling price
- weightInGms – product weight
- outOfStock – stock status (TRUE/FALSE)
- quantity – order quantity

## Data Cleaning

- Removed records with `mrp = 0` (invalid entries)
- Converted `mrp` and `discountedSellingPrice` from paise to rupees
- Checked for and handled NULL values across all key columns
- Identified duplicate product listings (SKUs)

## Business Questions Answered

1. Top 10 best-value products by discount percentage
2. High-MRP products that are currently out of stock
3. Estimated revenue per category
4. Premium products (MRP > ₹500) with low discounts (<10%)
5. Top 5 categories by average discount percentage
6. Price-per-gram analysis for products over 100g
7. Weight-based product segmentation (Low / Medium / Bulk)
8. Total inventory weight per category

## Tools Used

- SQL (MySQL)
- CSV dataset
