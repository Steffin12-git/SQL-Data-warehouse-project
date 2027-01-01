# SQL Server Data Warehouse

A data warehouse project in SQL Server that brings sales data from a CRM system and an ERP system into one place.

**Status: in progress.** The raw data (Bronze) layer is built. The cleaned (Silver) and reporting (Gold) layers are planned.

---

## 🏗️ Architecture

The project follows the Medallion Architecture, where data moves through three layers:

| Layer | Purpose | Status |
| --- | --- | --- |
| **Bronze** | Raw data, exactly as received from the source files | Built |
| **Silver** | Cleaned data in the same formats everywhere | Planned |
| **Gold** | Star schema for customer, product and sales reports | Planned |

Diagrams: [Data architecture](doc/Data%20Architecture.drawio) and [data flow](doc/data_flow_daigram.drawio). Open them with [draw.io](https://www.drawio.com/).

---

## ✅ What Is Built

- **Database setup:** one script creates the `DataWarehouse` database and a schema for each layer.
- **Raw tables:** six tables for customer, product, sales, location and category data.
- **Load procedure:** `bronze.load_bronze` empties and reloads all six tables from CSV files with `BULK INSERT`, prints the time each load takes and reports errors.

The six source files hold more than 116,000 records:

| Source | Files |
| --- | --- |
| CRM | `cust_info.csv`, `prd_info.csv`, `sales_details.csv` |
| ERP | `CUST_AZ12.csv`, `LOC_A101.csv`, `PX_CAT_G1V2.csv` |

---

## ▶️ How to Run

You need [SQL Server Express](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) and SQL Server Management Studio.

> ⚠️ **Warning:** The first script deletes any existing database with the name `DataWarehouse`, then creates it again.

1. Run `script/init_database.sql.sql`.
2. Run `script/bronze/bronze_layer_table_creation.sql` in the `DataWarehouse` database.
3. In `script/bronze/bronze_layer_data_insert_stored_procedure.sql`, change the file paths to your own folder. Then run the script.
4. Load the data:

```sql
EXEC bronze.load_bronze;
```

---

## 🔜 Next Steps

- Build the Silver layer: fix data quality problems and use standard formats.
- Build the Gold layer: fact and dimension tables in a star schema.
- Add data quality tests.
- Write SQL analysis of customers, products and sales trends.

---

## 📂 Repository Structure

```
SQL-Data-warehouse-project/
├── dataset/        # CRM and ERP source files (CSV)
├── doc/            # Architecture, data flow and requirements
├── images/         # Reference diagrams
├── script/         # Database setup and Bronze layer scripts
├── test/           # Reserved for data quality tests
├── LICENSE
└── README.md
```

---

## 🙌 Acknowledgment

The project plan follows the [SQL Data Warehouse project template on Notion](https://www.notion.com/templates/sql-data-warehouse-project).

## 🛡️ License

This project is licensed under the [MIT License](LICENSE).
