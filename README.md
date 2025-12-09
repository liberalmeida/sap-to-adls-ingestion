# SAP → ADLS Ingestion (Sales Data)

This project demonstrates an **incremental ingestion pipeline** from **SAP B1 (HANA)** into **Azure Data Lake Storage** using Python.

## Highlights

- Connects to SAP (or MySQL replica) and extracts daily sales
- Writes data as **Parquet** partitioned by `year/month/day`
- Includes a basic **DataOps-friendly** structure (tests + CI)
- Ready to be orchestrated by **Azure Data Factory** or **Azure Functions**

## Tech

- Python · SQLAlchemy / pyhdb / mysql-connector
- Azure Data Lake Storage Gen2
- Azure Data Factory (JSON pipeline definition)
