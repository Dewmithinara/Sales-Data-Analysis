
### Power BI Sales Data Analysis Project
---

## Dash Borad :
<img width="1393" height="803" alt="image" src="https://github.com/user-attachments/assets/6b7e3f81-09ab-4d13-b53b-06ef1817e397" />



## Interactive DashBorad
[**Explore the Dashborad**](https://app.powerbi.com/links/HjD7tWfm5l?ctid=44e3cf94-19c9-4e32-96c3-14f5bf01391a&pbi_source=linkShare)



## Project Overview

This Power BI project focuses on analyzing sales data to gain meaningful business insights. The report is designed using Power BI best practices, including a clean data model, star schema architecture, and efficient DAX measures. The goal of this project is to demonstrate strong fundamentals in data modeling, DAX, and analytical thinking.

---

## Tools & Technologies

Power BI Desktop

DAX (Data Analysis Expressions)

Power Query (for data cleaning and transformation)

Star Schema Data Modeling

---

## Data Model Overview

The data model follows a Star Schema, which is the recommended approach for Power BI reporting.

One central Fact Table that stores transactional sales data

Multiple Dimension Tables that store descriptive information

This structure improves performance, simplifies DAX calculations, and ensures accurate filtering across visuals.

---

## Tables Used

## Fact Table

### Fact Sales

Contains measurable data such as Net Sales, Quantity, and other numeric values

Includes foreign keys to connect with dimension tables

### Dimension Tables

Date Table – Used for time-based analysis (MTD, QTD, YTD)

Product Table – Contains product-related details

Customer / Other Dimension Tables – Contain descriptive attributes used for filtering and slicing

---

## Keys & Relationships

### Primary Key

Uniquely identifies each row in a dimension table

Does not contain duplicate or blank values

Example: ProductID, Date

### Foreign Key

Exists in the fact table

Refers to the primary key of dimension tables

Enables relationships between tables

### Candidate Key

Columns that can uniquely identify rows

One candidate key is selected as the primary key

### Relationships

One-to-Many relationships

Dimension tables on the "One" side

Fact table on the "Many" side

Single-direction filtering for accurate results

---

## DAX Usage

DAX is used to create measures that perform calculations dynamically based on filters and slicers.

Key DAX concepts used in this project:

Aggregations (SUM, COUNT)

CALCULATE for context modification

Time Intelligence (MTD, QTD, YTD)

Relationship handling using USERELATIONSHIP where required

All DAX measures depend on a well-structured data model, making calculations efficient and reliable.

---

## Report Features

Interactive visuals and slicers

Time-based sales analysis

Product and customer-level insights

Clean and user-friendly dashboard design

---

## Business Value

This project helps stakeholders:

Track sales performance over time

Identify top-performing products

Analyze trends using time intelligence

Make data-driven decisions
