# ⚾ MLB Statcast Analytics: Offensive Conversion & Pipeline Efficiency

## 📌 Executive Summary
In modern analytics, whether optimizing a corporate sales pipeline or a baseball swing, the fundamental goal is identical: maximize conversion rates by identifying the optimal combination of inputs. 

This project analyzes the Toronto Blue Jays' late-season 2025 offensive performance using raw MLB Statcast API data. By transforming raw physics data (Exit Velocity, Launch Angle, Pitch Tracking) into actionable business intelligence, this analysis maps out the team's offensive efficiency, identifies high-value output zones, and exposes competitor vulnerabilities.

## 🛠️ Tech Stack & Architecture
* **Data Acquisition (`pybaseball`):** Scraped pitch-by-pitch Statcast data directly from MLB servers for the September pennant chase (3,500+ raw records).
* **Data Engineering (Pandas):** * Filtered unstructured helpdesk/pitch data to isolate actionable offensive events.
  * Cleansed null values and edge-case anomalies (e.g., foul balls that register velocity but do not conclude the conversion funnel).
  * Engineered binary classification features (`is_hit`, `is_barrel`) to measure conversion success.
  * Applied feature engineering to calculate market leverage (Ball/Strike count advantage).
* **Data Visualization (Seaborn & Matplotlib):** Designed a multi-part visual presentation utilizing hexbin heatmaps, horizontal bar charts, and boxplots to communicate statistical findings to non-technical stakeholders.

## 📊 Key Business Insights 
1. **The "High-Value" Output Zone:** Raw power (Exit Velocity > 98 mph) only translates to successful conversions when paired with a highly targeted trajectory (Launch Angle between 20° and 35°). Elite speed driven into the ground results in a 0% conversion rate—the equivalent of high marketing spend with poor targeting.
2. **Product Conversion Anomalies:** The analysis revealed distinct structural strengths against specific "products," notably an elite .410 conversion rate against opposing Sliders, compared to lower efficiency against Fastballs and Sinkers.
3. **Competitor Vulnerability:** By grouping the engineered `is_barrel` metric against opposing personnel, the model successfully identified the weakest links in the competitor's pitching staff, while simultaneously validating the invulnerability of top-tier opponents (e.g., Garrett Crochet, who yielded a 0% high-value output rate).
4. **The Impact of Leverage:** Output quality degrades under pressure. Boxplot distributions clearly show that when the market conditions favor the competitor (Pitcher Ahead), the median exit velocity drops significantly compared to favorable leverage counts.

---

## 📸 Dashboard Gallery: Drilling Down into the Data

### 1. The Macro View: The "Barrel" Heatmap
![Barrel Heatmap](bluejays_barrel_heatmap.png)
*Identifies the optimal physical parameters required to guarantee a high-value conversion vs. a wasted pipeline effort ("Loud Outs").*

### 2. Product Analysis: Conversion Rate by Pitch Type
![Pitch Conversion](bluejays_pitch_conversion.png)
*Highlights structural strengths and weaknesses in the conversion funnel when facing specific product types (breaking balls vs. fastballs).*

### 3. Competitor Vulnerability: Target Identification
![Competitor Vulnerability](bluejays_competitor_vulnerability.png)
*Aggregates high-value output percentages against opposing personnel to identify which competitors are most vulnerable to our offensive pipeline.*

### 4. Market Conditions: The Impact of Leverage
![Market Conditions](bluejays_market_conditions.png)
*Feature engineering applied to ball/strike counts to visualize how external pressure directly dictates the final quality of the output.*

---