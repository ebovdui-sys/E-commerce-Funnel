# E-commerce Business Analysis

## Project Overview
In Tableau Public create an interactive dashboard for analyzing conversions in an online store for managers in the marketing department.

A dashboard should display information about online store conversions so that:
1. Users can quickly view key store metrics and conversions (overall and in key segments)
2. Users can independently research conversions and determine how conversions vary depending on visitor groups and traffic sources, etc.

## Tech Stack
* **SQL:** Data extraction, joining multiple sources, and pre-processing the public GA4 dataset in BigQuery.
* **Tableau** Interactive dashboard for business the marketing department.

The data is taken in the public GA4 dataset in BigQuery:
https://console.cloud.google.com/bigquery?ws=!1m4!1m3!3m2!1sbigquery-public-data!2sga4_obfuscated_sample_ecommerce

## Visualizations
* [Tableau Dashboard](https://public.tableau.com/views/Project_1Ecommerce_funnel/Dashboard2?publish=yes)

## Key Insights
* **Total session starts**: 354,857
* **Purchases completed**: 4,745 
* Only 21% of visitors proceed from session start to viewing a product. Nearly 79% of users leave before interacting with a product page.
* The conversion rates across devices are very similar. However, desktop traffic remains important.
* The core audience is English-speaking, international audiences exist but are secondary.

## Conclusions
* Most users leave before viewing products.
* Most users who browse productsleave before adding them to the cart.
* Traffic quality is likely bringing low-intent users.
* Landing page optimization should be prioritized
* Mobile users often convert less.

## Recommendations
* Improve the product relevance, catalog navigation, and site performance.
* Landing page optimization: hero section, product recommendations, category clarity, search functionality.
* Simplify the cart and checkout flow: trust concerns, missing payment options, too many form fields.
* Optimize mobile experience: speed, responsive design, easy forms.