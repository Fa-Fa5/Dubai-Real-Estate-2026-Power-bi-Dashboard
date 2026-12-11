# Dubai Real Estate Sales Analysis: Power BI Dashboard (Jan-Nov 2026)

An interactive Power BI dashboard showing where and how property is being sold in Dubai: monthly volume, top areas, off-plan vs ready sales and property types. Built for anyone who needs a quick read of the 2026 sales market.

![Dashboard preview](dashboard(1).png)

## Key Findings

- **146K sales worth AED 445.17bn**, an average of **AED 3.06M** per transaction.
- **January was the busiest month** (about 17.4K). Volume then trended down: a dip in May (10.3K), a recovery to about 14K in July, and 10-12K by November.
- **Off-plan sales are about 66%** of transactions (97K vs 49K ready).
- **Units are about 84%** of transactions; land and buildings are each under 9%.
- **Madinat Al Mataar leads all areas** with 13.2K transactions, ahead of Jumeirah Village Circle (9.4K) and Business Bay (6.0K).

## Business Problem

Dubai's real estate market involves a large volume of property transactions across different property types and time periods. Understanding these transactions can help stakeholders identify market trends, evaluate transaction activity, and gain insights into property market behaviour.

This project explores Dubai's real estate transaction data and turns raw data into meaningful insights using Microsoft Power BI.

## Project Objectives

- How does transaction activity change month to month?
- Which areas and property types drive the most transactions?
- How much of the market is off-plan vs ready?
- What is the total and average transaction value?

## Dataset

- **Source:** [Dubai Land Department Open Data](https://dubailand.gov.ae/en/open-data/real-estate-data/)
- **Dataset:** Dubai Real Estate Transactions
- **Coverage:** Dubai, UAE
- **Period:** January to November 2026

The dataset contains real estate transaction information, including transaction values, dates, and property-related attributes.

**Cleaning (Power Query):** removed unused columns and duplicate rows, kept sales transactions only, kept transactions of AED 1,000 or more, filled blank room values with "Not specified", and standardised area names to Title Case.

## Dashboard

The dashboard includes:

- **KPI cards:** total transactions, total transaction value, average transaction value and top month
- **Monthly trend:** transaction volume across Jan to Nov 2026
- **Top areas:** the 10 areas with the most transactions
- **Off-plan vs ready:** comparison of the two sale types
- **Property type split:** units, land and buildings
- **Interactive slicers:** filter by Property Type and Sales Type, with a Clear all slicers button

## Limitations and Next Steps

- Covers January to November only; December is not included.
- Sales under AED 1,000 were excluded, so totals may differ from official statistics.
- Average value can be skewed by a few very large deals; a median would be a useful addition.
- Next: add price per sq ft, month-over-month change, and a December update.

## Tools and Technologies

Microsoft Power BI, Power Query, DAX
