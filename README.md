# A/B Testing Analysis – Facebook vs AdWords Campaigns

## 📌 Project Overview
This project analyzes one year of advertising data from Facebook and AdWords campaigns to compare performance. The notebook explores impressions, clicks, conversions, and costs to understand which platform is more effective under different conditions.

## 📊 Dataset
- **Period:** 365 days (2023)
- **Sources:** Simulated advertising dataset (Facebook Ads and AdWords)
- **Key Features:**
  - Ad Views
  - Ad Clicks
  - Ad Conversions
  - Cost per Ad
  - Click-Through Rate (CTR)
  - Conversion Rate
  - Cost per Click

## 🛠️ Methodology
1. **Data Cleaning**
   - Converted date fields into datetime format
   - Normalized cost fields
   - Created calculated metrics such as CTR and Conversion Rate

2. **Exploratory Data Analysis**
   - Summary statistics
   - Visualizations of impressions, clicks, and conversions

3. **Conversion Categorization**
   - Grouped conversions into categories:  
     *less than 6*, *6–10*, *11–15*, etc.

4. **A/B Comparison**
   - Evaluated Facebook vs AdWords performance side by side
   - Metrics analyzed: Conversions, CTR, CPC, Conversion Rate

## 📈 Key Results
- Facebook had higher conversions in the **6–10 conversion category** (around 125 total).
- AdWords was more cost-efficient, maintaining a lower and stable cost per click.
- Facebook showed occasional spikes in CTR above 2%, while AdWords remained steady near 1–1.5%.

## 📷 Visuals
The notebook includes:
- Distribution of conversions by category
- Daily CTR trends
- Cost per click comparison across platforms

## 🚀 How to Run
1. Clone this repository
   ```bash
   git clone https://github.com/yourusername/ab-testing-analysis.git
   cd ab-testing-analysis
