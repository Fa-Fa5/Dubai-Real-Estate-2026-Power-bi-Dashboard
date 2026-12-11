# **Dubai Real Estate Sales Analysis: Power BI Dashboard (Jan-Nov 2026)**

An interactive Power BI dashboard showing where and how property is being sold in Dubai: monthly volume, top areas, off-plan vs ready sales and property types. Built for anyone who needs a quick read of the 2026 sales market.

## **1. Business Problem**

Dubai's real estate market involves a large volume of property transactions across different property types and time periods. Understanding these transactions can help stakeholders identify market trends, evaluate transaction activity, and gain insights into property market behaviour.

This project aims to explore Dubai's real estate transaction data and transform raw data into meaningful insights using Microsoft Power BI.

## **2. Project Objectives**

The analysis focuses on answering the following questions:

- How does real estate transaction activity change over time?

- Which property types account for the largest share of transactions?

- What is the overall transaction value?

- Which months record the highest transaction activity?

- How do transaction patterns vary across property types?

## **3. Dataset**

- Source: https://dubailand.gov.ae/en/open-data/real-estate-data/

- Dataset: Dubai Real Estate Transactions

- Geographical Coverage: Dubai, UAE

- Time Period: Jan - Nov 2026

The dataset contains real estate transaction information, including transaction values, dates, and property-related attributes.

## **4. Tools & Technologies**

- Microsoft Power BI

- Power Query

- DAX

## **5. Key Findings**

- 146K sales worth AED 445.17bn, an average of AED 3.06M per transaction.
- January was the busiest month (about 17.4K). Volume then trended down: a dip in May (10.3K), a recovery to about 14K in July, and 10-12K by November.
- Off-plan sales are about 66% of transactions (97K vs 49K ready).
- Units are about 84% of transactions; land and buildings are each under 9%.
- Madinat Al Mataar leads all areas with 13.2K transactions, ahead of Jumeirah Village Circle (9.4K) and Business Bay (6.0K).

## **6. Analysis & Dashboard**

An interactive Power BI dashboard was developed to explore Dubai's real estate transaction patterns.

The dashboard includes:

- Key Performance Indicators: Overview of important transaction metrics.

- Transaction Value Analysis: Examination of overall transaction value.

- Property Type Distribution: Comparison of transaction activity across property types.

- Monthly Trends: Exploration of changes in transaction activity over time.

- Interactive Filters: Filtering by relevant property attributes and transaction periods.

## **7. Dashboard Preview**

(dashboard.png)

## **8. Limitations and Next Steps**

- Covers January to November only; December is not included.
- Sales under AED 1,000 were excluded, so totals may differ from official statistics.
- Average value can be skewed by a few very large deals; a median would be a useful addition.
- Next: add price per sq ft, month-over-month change, and a December update.
