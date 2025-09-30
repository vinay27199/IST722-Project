# IST722-Project

# FudgeMart & FudgeFlix Data Integration Project

## 📊 Project Overview

This project integrates customer feedback data from two distinct business domains - **FudgeMart** (retail e-commerce) and **FudgeFlix** (streaming service) - into a unified data warehouse for comprehensive customer analytics. The integration enables cross-platform insights into customer behavior, preferences, and ratings.

**Course:** IST 722 - Data Warehousing  
**Institution:** Syracuse University, School of Information Studies  
**Project Duration:** July 2025 - August 2025

## 👥 Team Members

- Spoothi Nagareddy
- Vinay Kumar Chandra
- Joe Taormina

## 🎯 Business Objective

**Focus:** Integrate the business process of customers providing ratings for various titles (FudgeFlix) and products (FudgeMart) into a unified analytical framework.

**Goal:** Enable cross-platform customer feedback analysis to identify:
- Top-performing products and content
- Customer engagement patterns
- Rating trends over time
- Category-specific insights

## 🏗️ Architecture & Design

### Star Schema Design

The project implements a **star schema** with merged dimensions and facts:

#### Dimensions
- **DIM_CUSTOMER** 
  - FudgeMart: 25 customers
  - FudgeFlix: 35 customers
  - Merged common attributes (customer_id, name, location)

- **DIM_ITEM**
  - FudgeMart: 53 products
  - FudgeFlix: 7,185 titles
  - Unified product/content catalog

- **DIM_DATE**
  - Date range: 1970-2019
  - Standard date dimension attributes

#### Facts
- **FACT_CUSTOMER_RATINGS**
  - FudgeMart: 1,039 ratings
  - FudgeFlix: 2,368 ratings
  - Total: 3,407 integrated customer ratings

- **OBT_FACT_CUSTOMER_RATINGS**
  - One Big Table implementation for simplified querying
  - Same row counts as fact table

### Data Lineage

The project includes comprehensive data lineage tracking from source systems (MSSQL) through the ETL process to the final Snowflake data warehouse.

**Key Assumption:** Queue Date in FudgeFlix was mapped to Review Date to align with FudgeMart's rating timestamp.

## 🛠️ Technology Stack

- **Source Databases:** Microsoft SQL Server (MSSQL)
- **Target Data Warehouse:** Snowflake
- **ETL/Transformation:** dbt (Data Build Tool)
- **Version Control:** Git
- **Visualization:** Power BI
- **Data Integrity:** 99% achieved through validation checks

## 📈 Analytics & Insights

### Key Analyses Performed

1. **Average Rating by Year**
   - Temporal trend analysis of customer satisfaction
   - Identified year-over-year rating patterns

2. **Average Rating by Category**
   - Product/content category performance comparison
   - Highlights top and bottom-performing categories

3. **Total Ratings by Customer**
   - Customer engagement level identification
   - Top reviewers and power users analysis

4. **Total Ratings by Item Type**
   - Distribution across products vs. streaming content
   - Volume comparison between platforms

### Power BI Dashboards

Two interactive dashboards were developed:
- **FudgeFlix Customer Feedback Analysis** - Streaming content insights
- **FudgeMart Customer Feedback Analysis** - Product rating insights
- **Unified View** - Cross-platform customer engagement metrics

## 🚀 Implementation Steps

1. **Dimensional Modeling**
   - Designed star schema to merge FudgeMart and FudgeFlix data
   - Identified common attributes and dimension hierarchies

2. **Data Migration**
   - Extracted data from MSSQL source systems
   - Loaded into Snowflake data warehouse
   - Achieved 99% data integrity

3. **ETL Pipeline Development**
   - Built transformation logic in dbt
   - Implemented data quality checks
   - Version controlled all transformations via Git

4. **Dashboard Development**
   - Created dynamic Power BI dashboards
   - Enabled drill-down capabilities for detailed analysis
   - Identified top customers and reviewers

## 💡 Key Recommendations

### Data Quality Improvements

1. **Add Source Identifier**
   - Include origin flag (FudgeMart/FudgeFlix) in each table
   - Enables better source system tracking

2. **Enhanced Item Classification**
   - Add `type_genre` attribute to Item dimension
   - Improves content/product categorization

3. **Rating Constraints**
   - Implement minimum rating value of 1 in FudgeFlix
   - Prevents null or invalid ratings

4. **Location Enhancement**
   - Expand customer location details in FudgeFlix
   - Include city, country, and region fields
   - Reduce dependency on postal code alone

## 📊 Project Outcomes

✅ Successfully merged two disparate data sources  
✅ Created unified customer feedback analytics platform  
✅ Delivered actionable insights for business stakeholders  
✅ Established scalable ETL pipeline for ongoing integration  
✅ Achieved 99% data integrity across migration  

**Contact:** For questions or collaboration opportunities, please reach out to the team members via their respective profiles.
