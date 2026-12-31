# Customer Segmentation for an Online Shop

Which groups of customers does an online shop have, and how should it treat each group? This project answers that with real order data, using Python, SQL and K-means clustering.

## Data
Online Retail dataset: 541,909 order lines from a UK online shop, December 2010 to December 2011.

## Steps
1. Clean the data with Pandas (missing customers, cancellations, invalid prices, duplicates, orders cancelled later)
2. Answer business questions with SQL
3. Describe each customer by recency, frequency and spending (RFM)
4. Group customers with K-means and compare different numbers of groups

## Results
- **16% of customers bring 64% of the revenue.** They order often (median 10 orders) and ordered recently (median 8 days ago).
- **38% of customers are inactive.** Their last order was about six months ago (median 177 days), and they bring only 7% of the revenue.
- **Cleaning changed the result.** Orders that were cancelled later had added about 392,000 GBP (4.5%) of false revenue and put the wrong product in first place.

After cleaning, the data has 388,165 order lines, 4,322 customers and 8.35 million GBP of revenue.

![Customers and revenue by group](charts/groups.png)

## Run it
```
python -m pip install -r requirements.txt
python -m jupyter notebook customer_segmentation.ipynb
```
The notebook downloads the data on the first run.

## Source
Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33 (CC BY 4.0)

Built with help from an AI assistant, which wrote the code and a first draft of the text.
