# Agriculture-Climate-Yield-Analysis-Dashboard
📌 Project Overview

This project analyzes the relationship between climatic conditions and agricultural yield using a dataset of 3,159 records. Data was ingested and processed using AWS and Snowflake, and an interactive Power BI dashboard was developed to visualize trends across rainfall, temperature, humidity, and crop yields for informed agricultural decision-making.

📊 Dataset Description

Total Records: 3,159

Columns:

Year

Location

Area

Rainfall

Temperature

Humidity

Soil Type

Irrigation

Crops

Yield

Price

🔄 Data Pipeline

Raw agricultural data stored in AWS S3

Data loaded into Snowflake using external stages and COPY commands

Data cleaned, aggregated, and transformed using SQL in Snowflake

Final analytical dataset connected to Power BI for visualization

🔍 Key Analysis Performed

Rainfall Analysis

Average rainfall by year, season, crop, and location

Temperature Analysis

Seasonal and crop-wise temperature variations

Humidity Analysis

Comparison of humidity levels across regions and seasons

Yield Analysis

Yield trends by year, crop, season, and location

Identification of high-performing crops and regions

📈 Dashboard Highlights

Interactive Power BI dashboard with slicers for Year, Crop, Season, and Location

Multi-dimensional comparisons using bar charts

Clear insights into climate impact on crop productivity

🛠 Tech Stack

AWS S3 – Data storage

Snowflake – Cloud data warehouse & SQL transformations

Power BI – Data modeling, DAX & dashboard visualization

SQL – Data extraction and aggregation

📌 Key Insights

Rabi season recorded the highest average yield

Cotton and Coconut emerged as top-yield crops

Kodagu and Mysuru showed consistently high agricultural productivity

Climate variables strongly influence yield patterns
