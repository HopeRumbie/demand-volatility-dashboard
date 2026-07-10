# Demand Volatility & Safety Stock Analysis

Interactive Power BI dashboard analyzing 5 years of daily retail sales data (2019–2023) across 50 stores and 50 items to identify high-risk inventory items and calculate data-driven safety stock recommendations.

## Business Question
How can inventory managers identify products with unpredictable demand and determine appropriate safety stock levels to reduce stockouts without unnecessarily increasing inventory carrying costs?

## Key Findings
- **Avg Daily Demand:** 29.26 units/item/day
- Identified significant differences in demand volatility across products using the Coefficient of Variation (CV), highlighting items requiring differentiated inventory strategies.
- **Promotional Uplift:** Promotions increased average daily demand by approximately 50%, indicating that reorder policies should account for promotional periods.
- **Safety Stock Range:** Required buffer stock ranges from ~21 to ~67 units 
  depending on item volatility, at a 95% service level with a 7-day lead time.
- Total sales grew from ~24M (2019) to ~28M+ (2023),supporting higher long-term inventory requirements.

## Recommendation
Items with high Coefficient of Variation (>0.40) and lower average demand are 
the highest stockout risk despite representing a smaller share of total volume. 
A flat reorder policy underserves these items. Recommend implementing 
demand-variance-scaled safety stock (Z × σ × √Lead Time) rather than a single 
fixed buffer across all SKUs, prioritizing the top 10 items shown in the 
Safety Stock chart.

## Dashboard
![Dashboard Overview](dashboard-overview.png)

## Business Impact

This dashboard enables inventory managers to:

• Identify high-risk SKUs (Stock Keeping Units) before stockouts occur.
• Adjust safety stock based on historical demand variability.
• Quantify the impact of promotions on inventory requirements.
• Prioritize inventory investments using data rather than fixed reorder rules.
## Methodology
- **Safety Stock formula:** Z-score (1.65, 95% service level) × demand 
  standard deviation × √(lead time in days). Lead time assumed at 7 days.
- **Coefficient of Variation:** standard deviation of daily demand ÷ average 
  daily demand — a normalized measure of forecast difficulty across items with 
  different volume levels.

## Tools
Power BI Desktop, Power Query, DAX

## Data Source
Synthetic daily retail sales dataset (Kaggle), 50 stores × 50 items, Jan 2019–Dec 2023.
