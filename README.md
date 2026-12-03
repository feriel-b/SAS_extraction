# SAS Extraction

A small Python script that scans a folder of SAS programs and writes an Excel inventory of what they read, write and connect to: LIBNAMEs and database connections, input tables, output tables (write-backs to permanent libraries), macro calls and `%LET` assignments. It is a quick way to map the data flow of a SAS code base before migrating or auditing it.

## Quick start

```bash
pip install pandas openpyxl

mkdir "SAS Files"            # the folder name matters, including the space
cp /path/to/your/*.sas "SAS Files/"

python wbackextract.py
```

The script reads every `.sas` file directly inside `SAS Files/` (subfolders are not scanned) and writes `final_analysisLastversion.xlsx` in the current directory.

## Output

One workbook, with a sheet only when it has rows:

| Sheet | Content |
|---|---|
| All Data | Every extracted statement, one row each |
| Input Tables | Tables read: `FROM`/`JOIN` in `PROC SQL`, `PROC IMPORT` source files |
| Output Tables | Write-backs to permanent libraries, with the type (`DATA_STEP`, `PROC_SQL_CREATE`, `PROC_SORT`, …) |
| Macro Calls | `%macro(...)` calls |
| LIBNAME Statements | Every `LIBNAME`, with its path or database engine |
| DB Connections | `LIBNAME` statements that use a database engine |

`final_analysisLastversion.xlsx` in this repository is a sample of that output.

## What it detects

- `%LET` assignments and macro calls
- `MERGE` source tables
- Outputs of `DATA` steps, `PROC SQL` (`CREATE TABLE`, `INSERT INTO`), `PROC SORT`, `MEANS`, `SUMMARY`, `FREQ`, `TRANSPOSE`, `APPEND`, `DATASETS MODIFY`, and statistical procedures with `OUT=` (`UNIVARIATE`, `CORR`, `REG`, `LOGISTIC`, `GLM`, `MIXED`, …)
- `PROC IMPORT` / `PROC EXPORT`
- `LIBNAME` statements, including the Oracle, Teradata, MySQL, PostgreSQL, SQL Server, DB2, ODBC, OLE DB and Netezza engines

A library counts as *permanent* when a `LIBNAME` with a quoted path for it appears in any of the scanned files; only writes to permanent libraries are flagged as write-backs.

## Limitations

The script uses regular expressions rather than a real SAS parser, so treat the output as a first pass to review:

- Macro variables are not resolved: an output such as `adam.&ds` is reported with the variable name as written
- Only top-level `.sas` files in `SAS Files/` are read

<!-- TODO: add a LICENSE file. -->
