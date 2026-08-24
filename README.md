# Customer Segmentation for Marketing

## Project Overview

This project analyzes customer behavior using **Python and unsupervised machine learning** to identify meaningful customer segments based on engagement and customer lifetime value (CLV).

The analysis focuses on customer watch time, lifetime value, geographic region, and acquisition channel. K-Means clustering is used to group customers based on engagement and value, while region and acquisition channel are used afterward to profile the segments and evaluate where higher-value customers are coming from.

> **Data Source:** The dataset and original project scenario were provided through the 365 Data Science *Customer Segmentation in Marketing with Python* project. The data preparation, preprocessing decisions, clustering approach, validation, visualizations, segment profiling, and repository organization presented here reflect my completed project work.

---

## Business Questions

The analysis aims to answer the following questions:

* What customer groups can be identified based on engagement and customer lifetime value?
* Which customer segments are the most valuable?
* Which segments are the most engaged?
* Which segments present opportunities for upselling or re-engagement?
* Which acquisition channels generate a higher share of valuable customer segments?
* How do customer segments differ across geographic regions?

---

## Tools & Technologies

* **Python** — data cleaning, exploratory analysis, preprocessing, clustering, validation, and segment profiling
* **Pandas** — data manipulation and aggregation
* **NumPy** — numerical transformation
* **Matplotlib** — visualization
* **Seaborn** — exploratory and segment visualizations
* **SciPy** — hierarchical clustering and dendrogram analysis
* **Scikit-learn** — feature standardization, K-Means clustering, and cluster-validation metrics
* **Jupyter Notebook** — analysis environment

---

## Project Workflow

### 1. Data Understanding

Reviewed the dataset structure, variable types, missing values, duplicates, and descriptive statistics.

The dataset contains four original variables:

* `minutes_watched`
* `CLV`
* `region`
* `channel`

Readable labels were added for the region and acquisition-channel codes before analysis.

---

### 2. Data Cleaning

The `minutes_watched` variable contained missing observations.

Because a missing value does not necessarily mean zero engagement, records with missing watch time were removed rather than replacing them with zero.

Identical rows were retained because the dataset does not contain a unique customer identifier, so they could not be confirmed as duplicate customers.

---

### 3. Engagement Distribution & Transformation

The `minutes_watched` variable was strongly right-skewed and contained several extremely high observations.

Instead of removing high-engagement customers arbitrarily, a logarithmic transformation was applied:

```python
np.log1p(minutes_watched)
```

The original watch-time variable was retained for interpretation, while the transformed version was used for clustering.

---

### 4. Exploratory Data Analysis

Exploratory analysis examined:

* Customer lifetime value distribution
* Engagement distribution
* Relationship between engagement and CLV
* Average engagement and CLV by region
* Average engagement and CLV by acquisition channel

The relationship between transformed engagement and CLV was weak, indicating that the two variables capture different dimensions of customer behavior.

---

### 5. Feature Preparation

The clustering model used:

* `log_minutes_watched`
* `CLV`

Both variables were standardized using `StandardScaler` so that engagement and customer value contributed on comparable scales to the distance calculations used by K-Means.

---

### 6. Cluster Selection

Several possible cluster solutions were evaluated using:

* Hierarchical clustering dendrogram
* Elbow Method
* Silhouette Score
* Davies-Bouldin Index
* Calinski-Harabasz Score

A **four-cluster solution** was selected because it produced the highest Silhouette Score among the tested values and offered a clear balance between statistical separation and business interpretability.

---

### 7. Customer Segmentation

The final K-Means model identified four customer segments:

| Segment | Customers | Share | Avg. CLV | Median Minutes Watched |
|---|---:|---:|---:|---:|
| Premium Power Users | 200 | 5.4% | 309.48 | 2,386 |
| High-Value Engaged | 1,397 | 37.5% | 150.87 | 786 |
| Engaged Low-Value | 1,260 | 33.8% | 54.90 | 840.5 |
| Moderate-Value Inactive | 868 | 23.3% | 112.42 | 49 |

---

## Key Findings

### Premium Power Users Had the Highest Value and Engagement

Premium Power Users represented only **5.4% of customers**, but they recorded the highest average CLV and the highest median engagement.

This group represents the strongest retention and loyalty opportunity.

### High-Value Engaged Customers Formed the Largest Valuable Segment

High-Value Engaged customers accounted for **37.5% of the customer base**.

They combined relatively strong engagement with high CLV, making them an important segment for retention and selective upselling.

### Engaged Low-Value Customers Showed Monetization Potential

Engaged Low-Value customers represented **33.8% of customers**.

Although their engagement was relatively high, their average CLV was only **54.90**, the lowest among the four segments.

This suggests an opportunity to improve monetization through upgrades, bundles, or targeted offers.

### Moderate-Value Inactive Customers Showed Re-Engagement Potential

Moderate-Value Inactive customers represented **23.3% of customers**.

Their median watch time was only **49 minutes**, despite having moderate customer lifetime value.

This group may benefit from re-engagement, personalized content, reminder, or win-back campaigns.

---

### 8. Region & Acquisition Channel Profiling

Region and acquisition channel were not used to create the clusters.

Instead, they were used after clustering to understand the composition of each customer segment.

The analysis showed that the **Rest of the World** region was heavily represented among Engaged Low-Value customers, while the other segments were more geographically mixed.

Acquisition-channel distributions were also compared across the four segments.

---

### 9. Acquisition Channel Quality Analysis

To evaluate acquisition quality, the share of customers belonging to the two higher-value segments was calculated for each channel:

* Premium Power Users
* High-Value Engaged

This helps identify which channels are associated with a larger proportion of valuable customers.

Because the dataset does not contain advertising spend or customer acquisition cost, this analysis should be interpreted as **customer quality by acquisition channel**, not as marketing ROI.

---

### 10. Region Quality Analysis

The same high-value segment share was calculated by geographic region.

This provides another perspective on where higher-value customer groups are concentrated and helps support geographic marketing decisions.

---

## Main Insights

1. **Customer value and engagement do not move together perfectly.** Some customers are highly engaged but generate relatively low CLV, while others generate moderate value despite very low activity.

2. **Premium Power Users are the highest-priority retention segment.** Although they represent only 5.4% of customers, they have the strongest combination of engagement and lifetime value.

3. **Engaged Low-Value customers provide the clearest monetization opportunity.** They are active but generate substantially lower CLV than the high-value segments.

4. **Moderate-Value Inactive customers provide a clear re-engagement opportunity.** Their existing value suggests they may be worth reactivating.

5. **Acquisition channels differ in customer quality.** Some channels generate a larger proportion of high-value segments than others.

6. **Regional differences are also important.** The Rest of the World region is strongly represented among lower-value but engaged customers.

---

## Repository Structure

```text
customer-segmentation-marketing/
│
├── README.md
│
├── customer_segmentation_notebook.ipynb
│
└── data/
    ├── customer_segmentation_data.csv
    └── segmentation_data_legend.csv
```

---

## Skills Demonstrated

### Python

* Pandas
* NumPy
* Data cleaning
* Missing-value handling
* Exploratory data analysis
* Data transformation
* Feature scaling
* Data visualization

### Machine Learning

* Unsupervised learning
* K-Means clustering
* K-Means++ initialization
* Hierarchical clustering
* Elbow Method
* Silhouette Score
* Davies-Bouldin Index
* Calinski-Harabasz Score

### Marketing Analytics

* Customer segmentation
* Customer lifetime value analysis
* Engagement analysis
* Segment profiling
* Acquisition-channel analysis
* Geographic analysis
* Customer-quality comparison
* Marketing strategy interpretation

---

## Conclusion

This project demonstrates how unsupervised machine learning can be used to convert customer engagement and lifetime-value data into actionable customer segments.

The analysis identified four distinct groups with different combinations of value and engagement. Premium Power Users and High-Value Engaged customers represent the strongest retention opportunities, Engaged Low-Value customers present a monetization opportunity, and Moderate-Value Inactive customers represent a re-engagement opportunity.

Profiling the segments by acquisition channel and region further connects the clustering results to marketing decisions by showing where different types of customers are coming from.
