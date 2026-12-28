# StayNest ADF Pipeline

An Azure Data Factory project that moves StayNest's hotel booking files from a `raw` folder to a `bronze` folder in Azure Data Lake Storage Gen2.

StayNest receives daily CSV files for hotels, customers and bookings. These were being copied into the data lake by hand. This project automates that step.

## Pipelines

### 1\. `pl\_staynest\_raw\_to\_bronze` (main assignment)

|Activity|Type|What it does|
|-|-|-|
|`Get\_raw\_files`|Get Metadata|Lists the files in the `raw` folder using Child items|
|`Copy\_hotels`|Copy data|Copies `hotels.csv` from `raw` to `bronze`|

**What Get Metadata returned:** three child items, all of type File: `bookings.csv`, `customers.csv` and `hotels.csv`.

### 2\. `pl\_staynest\_copy\_all\_files` (optional stretch)

Copies every file in `raw` without naming any of them:

1. `Get\_raw\_files` lists the files in `raw`.
2. `For\_each\_file` loops over that list.
3. `Copy\_file`, inside the loop, copies the current file to `bronze`.

A new CSV added to `raw` is picked up on the next run with no change to the pipeline.

## Linked service

`ls\_staynest\_storage` connects Data Factory to the ADLS Gen2 storage account. All the datasets reuse it. No keys or connection strings are written in this README.

## Datasets

All are delimited text (CSV) with the first row as header.

|Dataset|Points at|Used by|
|-|-|-|
|`ds\_source`|`staynest/raw/hotels.csv`|`Copy\_hotels` source|
|`ds\_sink`|`staynest/bronze/`|Destination for both Copy activities|
|`ds\_raw\_folder`|`staynest/raw/`|Get Metadata|
|`ds\_raw\_file`|`staynest/raw/` + `fileName` parameter|`Copy\_file` source|

## How to run

1. Upload `hotels.csv`, `customers.csv` and `bookings.csv` to `staynest/raw/`.
2. Open the factory in Azure Data Factory Studio and go to **Author**.
3. Open a pipeline and click **Debug**.
4. Check that every activity shows **Succeeded** in the Output tab or in **Monitor**.
5. Check the `bronze` folder for the copied files.

Running a pipeline again overwrites files with the same name, so it does not create duplicates.

## Design notes

* **One parameterised dataset instead of many fixed ones:** forty files would otherwise need forty datasets and forty Copy activities. With a parameter, one of each handles them all.
* **Data Factory orchestrates; it does not do the heavy work:** it moves files and runs steps in order. Large or complex transformations are better handed to compute such as Databricks or SQL.

## Screenshots

**Pipeline canvas**

pipeline\_canvas.png

**Successful run in Monitor**

monitor\_run\_success.png

**Bronze folder**

task3\_bronze\_folder.png

**Get Metadata output**

Get\_metadata\_output.png

**Copy all files run (optional stretch)**

copy\_all\_files\_run.png

**Linked service connection test**

linked\_service.png

