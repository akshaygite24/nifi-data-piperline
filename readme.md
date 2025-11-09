# Sales Data ETL Pipeline

## Overview
This NiFi pipeline automates the ingestion and transformation of sales data.
It reads CSV files, converts them to JSON, filters valid records, and writes the clean output to a target directory.

## Flow Summary
- **GetFile** → Reads CSV files from the `input` directory.
- **UpdateAttribute** → Adds metadata (e.g., ingest timestamp, filename).
- **ConvertRecord** → Converts CSV to JSON.
- **QueryRecord** → Filters valid records (`price IS NOT NULL AND quantity > 0`).
- **PutFile** → Writes valid data to the `output` folder.
- **PutFile (failure)** → Stores invalid data for debugging.

## Output Example
Input CSV → Filtered Valid JSON (ready for analytics or downstream use)

## Tech Stack
- Apache NiFi 1.28.1k
- CSVReader / JsonRecordSetWriter
- Local file system for ingestion and output

## Flow Screenshot
![Flow Screenshot](./screenshots/Flow_Screenshot.png)

## Input CSV

order_id,customer_id,item,quantity,price,order_date<br>
1001,501,widget,2,25.00,2025-11-01<br>
1002,502,gadget,0,15.00,2025-11-02<br>
1003,503,widget,5,25.00,2025-11-03<br>
1004,504,widget,3,,2025-11-04<br>
1005,505,gizmo,1,50.00,2025-11-05

## Output JSON

``` 
[ {
  "order_id" : "1001",
  "customer_id" : "501",
  "item" : "widget",
  "quantity" : "2",
  "price" : "25.00",
  "order_date" : "2025-11-01"
},{
  "order_id" : "1003",
  "customer_id" : "503",
  "item" : "widget",
  "quantity" : "5",
  "price" : "25.00",
  "order_date" : "2025-11-03"
}, {
  "order_id" : "1005",
  "customer_id" : "505",
  "item" : "gizmo",
  "quantity" : "1",
  "price" : "50.00",
  "order_date" : "2025-11-05"
} ] 
```
