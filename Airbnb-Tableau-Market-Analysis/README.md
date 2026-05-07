# Airbnb Market Analysis Dashboard – Tableau Project

## Project Overview

This project presents an interactive Tableau dashboard analysing Airbnb listing data.  
The goal of this project is to explore pricing patterns, availability trends, host performance, and review behaviour within the Airbnb market.

The dataset contains three relational sheets:

- Listings
- Reviews
- Calendar

The dashboard provides business insights for property investors, hosts, and market analysts.

---

## Dataset Description

### 1 Listings Sheet
Contains detailed information about:
- Host details
- Location (city, neighbourhood, country)
- Property type & room type
- Price
- Availability
- Review scores
- Accommodation capacity

### 2 Reviews Sheet
Includes:
- Listing ID
- Review date
- Reviewer details
- Customer comments

### 3 Calendar Sheet
Includes:
- Listing ID
- Date
- Availability status
- Daily price

All sheets are connected using:
- `id` (Listings)
- `listing_id` (Reviews & Calendar)

---

## Dashboard Features

The Tableau dashboard includes:

- Average price analysis
- Room type distribution
- Property type comparison
- Availability trends
- Review score insights
- Geographic distribution
- Host performance metrics

The dashboard allows interactive filtering by:
- Neighbourhood
- Room Type
- Property Type
- Date

---

## Tools Used

- Tableau
- Microsoft Excel
- Data Cleaning & Relational Joins

---

## Dashboard Preview

![Dashboard Preview](images/dashboard_preview.png)

---

## Project Structure

airbnb-tableau-market-analysis
│
├── data/
├── dashboard/
├── images/
└── README.md

## Author

**Aadil Nawaz**  
MSc Advanced Computer Science | 
Aspiring Data Analyst  
Data Analytics | SQL | Tableau | PowerBI | Python | Excel
