🏡 AirbnbTrendsAnalyzer
A multi-source data analysis project using Python to uncover pricing behavior, customer sentiment, and location-based insights from Airbnb listings in Boston.

📌 Project Summary
In this project, I analyzed open data from Airbnb (via Kaggle), Boston hotel listings, and Twitter posts to explore patterns in pricing, sentiment, and location distribution. The goal was to understand what influences customer choice and listing performance across the Boston area.

💡 Key Questions Addressed
How does neighborhood affect Airbnb listing distribution in Boston?

What makes travelers choose Airbnb over hotels?

What is the sentiment of Airbnb guests on social media after their stay?

Do property types (e.g., Apartment, Boat, Condo) influence booking preference?

How does listing price affect review count and listing performance?

📦 Pre-requisites & Libraries
Install dependencies:

bash
Copy
Edit
pip install pandas numpy matplotlib seaborn textblob gmplot requests requests_oauthlib
Libraries Used:

pandas, numpy, matplotlib, seaborn for data analysis & visualization

textblob for sentiment analysis

gmplot for mapping listings

requests, requests_oauthlib, json for accessing Twitter API

📂 Datasets Used
Airbnb Boston Listings (via Kaggle)

Listings (95+ columns)

Reviews

Calendar/pricing data

Boston Hotels Dataset

Twitter API Data

Tweets about Airbnb in Boston

📊 Analyses Conducted
📍 Analysis 1 — Neighborhood-Level Listing Trends
Visualized Airbnb listings across Boston neighborhoods.

Mapped amenity distributions and listing types per area.

🏨 Analysis 2 — Airbnb vs. Hotel Comparison
Compared pricing and availability between Airbnb and hotel locations.

Used Google Maps & heatmaps for live spatial comparisons.

💬 Analysis 3 — Social Media & Review Sentiment
Analyzed Airbnb reviews over time.

Used Twitter API + TextBlob to evaluate polarity of guest tweets.

🏠 Analysis 4 — Property Type Insights
Evaluated guest preferences by property type (Apartment, Condo, Boat).

Mapped bed types and room types across listings.

💸 Analysis 5 — Price vs. Performance
Correlated listing prices with number of reviews and guest behavior.

Tracked pricing trends over time as hosts increased.

📈 Sample Visualizations
<details> <summary>Click to view images</summary>
Neighborhood listing heatmaps

Airbnb vs. hotel price distribution

Sentiment trends across time and platforms

Property type breakdowns

Price vs. review count scatter plots

</details>
🔚 Conclusion
This analysis provided key insights into guest behavior, pricing trends, and social sentiment, helping inform both hosts and platforms on how to improve customer experience and pricing strategy.
