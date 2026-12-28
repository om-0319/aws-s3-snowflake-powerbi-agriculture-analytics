# Agriculture & Weather Analytics Pipeline (AWS S3 → Snowflake → Power BI)

End-to-end agricultural analytics pipeline integrating AWS S3, Snowflake, and Power BI to analyze crop yields and weather patterns.
Covers multi-page insights on rainfall, temperature, humidity, and yield across seasons, crops, and locations.

## Overview

This project builds a cloud-to-BI data pipeline using agricultural seasonal data (`data_season.csv`). Raw data is stored in an AWS S3 bucket, integrated into Snowflake via a Storage Integration, cleaned and transformed in Power Query, and visualized across a 4-page interactive Power BI dashboard.

## Data Pipeline Architecture

1. **AWS S3 (Storage):** Uploaded `data_season.csv` (218.8 KB) to `s3://powerbi.project`.
2. **Snowflake (Data Warehouse):** Created a Storage Integration (`PBI_Integration`) pointing to the S3 bucket and set up the `test.a1.a2` table schema (`Year`, `Location`, `Area`, `Rainfall`, `Temperature`, `Soil type`, `Irrigation`, `yeilds`, `Humidity`, `Crops`, `price`, `Season`).
3. **Power Query (ETL & Cleaning):** Transformed `data_season` with type casting, header promotion, column reordering, sorting, custom columns (`Rainfall Groups`), and row filtering.
4. **Power BI (Visualization):** Built 4 thematic report pages tracking environmental metrics and crop yields.

## Questions We Answered

### Rainfall Analysis
- Average rainfall trend by year
- Average rainfall by season (Rabi, Kharif, Zaid)
- Average rainfall by crop (Paddy, Arecanut, Cardamom, etc.)
- Average rainfall by location (Bangalore, Raichur, Kasaragodu, etc.)

### Temperature Analysis
- Average temperature trend by year
- Average temperature by season (Kharif, Zaid, Rabi)
- Average temperature by crop (Ginger, Tea, Cashew, etc.)
- Average temperature by location (Bangalore, Davangere, Raichur, etc.)

### Humidity Analysis
- Average humidity trend by year
- Average humidity by season (Rabi, Zaid, Kharif)
- Average humidity by crop (Cotton, Pepper, Blackgram, etc.)
- Average humidity by location (Davangere, Raichur, Hassan, etc.)

### Yield Analysis
- Average yield trend by year
- Average yield by season (Rabi, Zaid, Kharif)
- Average yield by crop (Cotton, Coconut, Ginger, etc.)
- Average yield by location (Kodagu, Mysuru, Madikeri, etc.)

## Tech Stack
- **Cloud Storage:** AWS S3
- **Data Warehouse:** Snowflake (SQL, Storage Integration)
- **ETL & BI:** Microsoft Power BI Desktop & Power Query

## Files
- `*.pbix` — Power BI report file
- `Data.png` — Power Query transformation view
- `S3 Bucket.png` — AWS S3 upload confirmation
- `Integration.jpg` — Snowflake storage integration & DDL script
- `S1.png`–`S4.png` — Dashboard preview images (Rainfall, Temperature, Humidity, Yield)
```[cite: 4, 5, 6, 7, 8, 9, 10]
