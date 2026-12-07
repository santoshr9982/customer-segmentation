# Customer Segmentation with RFM and K-Means

Segmenting 4,338 customers of a UK online retailer by purchase behaviour to guide targeted marketing.

## Key finding
**16% of customers (Champions) generate 65% of revenue.** Champions and Loyal customers together, 43% of the base, bring in 88% of revenue.

## Data
UCI Online Retail dataset: about 542k transactions (Dec 2010 to Dec 2011).

**Cleaning:**
- Dropped about 135k rows with missing CustomerID (25%), since IDs can't be imputed and RFM needs every purchase linked to a customer
- Removed about 8.9k cancelled orders (InvoiceNo starting with "C") and zero-price rows
- Removed about 5.2k duplicate rows
- Fixed a day/month date-format issue (dd-mm-yyyy)
- Final data: 392,691 transactions, 4,338 customers

## Approach
1. Built RFM features per customer: Recency (days since last purchase), Frequency (unique orders), Monetary (total spend)
2. Applied a log transform (heavy right skew) and StandardScaler
3. Chose k = 4 using the elbow method and silhouette score, balancing cluster quality with business usefulness
4. Profiled and named the clusters

## Segments
| Segment | Avg Recency | Avg Orders | Avg Spend | % Customers | % Revenue | Action |
|---|---|---|---|---|---|---|
| Champions | 12 days | 14 | £8,088 | 16.4% | 64.9% | VIP rewards, early access |
| Loyal | 72 days | 4 | £1,802 | 26.9% | 23.6% | Loyalty points, timely reminders |
| New / Promising | 18 days | 2 | £557 | 19.3% | 5.2% | Welcome offers to drive a 2nd purchase |
| Lost | 182 days | 1 | £341 | 37.4% | 6.2% | Low-cost win-back, or deprioritise |

## Extra insight
About X "Loyal" customers (£Y in past revenue) haven't purchased in over 4 months. They're high-value win-back targets that K-Means alone doesn't flag.

## Why K-Means (and not DBSCAN)
RFM data forms one dense region with a long tail, so DBSCAN would label high-value customers as noise. K-Means assigns every customer a segment and gives interpretable cluster centres.

## Limitations and next steps
- A few very large accounts (£100k+) are likely wholesale buyers and could be analysed separately
- Possible extra features: tenure, average order value, product categories

## Tech
Python, pandas, matplotlib, seaborn, scikit-learn (KMeans, StandardScaler, silhouette_score)