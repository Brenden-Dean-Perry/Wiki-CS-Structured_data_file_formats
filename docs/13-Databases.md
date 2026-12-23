[← Structured Data File Formats](../README.md)

# Structured Files and Databases

An optional reference for getting these formats in and out of SQL Server and PostgreSQL. The examples assume current versions of both. Neither database reads YAML, TOML, or INI, so convert those to JSON in your application first.

- [JSON](#json)
- [JSONL](#jsonl)
- [XML](#xml)
- [CSV](#csv)

## JSON

Both databases can pull out one value or turn an array into rows. The text `$.customer` is a **path expression**: `$` is the whole document, and `.customer` steps into that key.

```sql
-- SQL Server
DECLARE @doc nvarchar(max) = N'{ "customer": "Ada", "items": [ { "sku": "BOOK-1", "qty": 2 }, { "sku": "PEN-7", "qty": 5 } ] }';

SELECT JSON_VALUE(@doc, '$.customer');
-- Ada

SELECT sku, qty
FROM OPENJSON(@doc, '$.items') WITH (sku varchar(20), qty int);
-- BOOK-1 | 2
-- PEN-7  | 5
```

```sql
-- PostgreSQL
CREATE TABLE orders (doc jsonb);
INSERT INTO orders VALUES
  ('{ "customer": "Ada", "items": [ { "sku": "BOOK-1", "qty": 2 }, { "sku": "PEN-7", "qty": 5 } ] }');

SELECT doc->>'customer' FROM orders;

SELECT item->>'sku', (item->>'qty')::int
FROM orders, jsonb_array_elements(doc->'items') AS item;

-- Output:
-- Ada
-- BOOK-1 | 2
-- PEN-7 | 5
```

- In PostgreSQL, prefer `jsonb` over `json`. It is stored in parsed form, so it is faster to query. It doesn't keep the original spacing, key order, or duplicate keys.
- A wrong path gives `NULL`, not an error, in both databases. Check your spelling when a column comes back empty.

## JSONL

Load each line as one text value, then treat it as JSON. The unusual delimiters below are control characters that never appear unescaped in JSON, so each line arrives whole.

```sql
-- SQL Server
CREATE TABLE #staging (line nvarchar(max));

BULK INSERT #staging FROM 'C:\data\orders.jsonl'
WITH (CODEPAGE = '65001', ROWTERMINATOR = '0x0a', FIELDTERMINATOR = '0x0b');   -- 65001 is UTF-8

SELECT o.*
FROM #staging
CROSS APPLY OPENJSON(line) WITH (id int, customer nvarchar(100), total decimal(10, 2)) AS o;
```

```sql
-- PostgreSQL (\copy is a psql command that reads a file on your own machine)
CREATE TABLE staging (doc jsonb);
\copy staging FROM 'orders.jsonl' WITH (FORMAT csv, QUOTE E'\x01', DELIMITER E'\x02')

SELECT doc->>'id', doc->>'customer', doc->>'total' FROM staging;

-- Output:
-- 1001 | Ada Lovelace | 42.50
-- 1002 | Grace "Amazing" Hopper | 18.00
-- 1003 | Alan Turing | 7.25
```

## XML

Both use **XPath**, a small language for addressing parts of an XML document.

```sql
-- SQL Server
DECLARE @doc xml = N'<order id="1001"><item sku="BOOK-1" qty="2" /><item sku="PEN-7" qty="5" /></order>';

SELECT i.value('@sku', 'varchar(20)') AS sku, i.value('@qty', 'int') AS qty
FROM @doc.nodes('/order/item') AS t(i);
-- BOOK-1 | 2
-- PEN-7  | 5
```

```sql
-- PostgreSQL
SELECT t.*
FROM XMLTABLE('/order/item'
  PASSING ('<order id="1001"><item sku="BOOK-1" qty="2" /><item sku="PEN-7" qty="5" /></order>'::xml)
  COLUMNS sku text PATH '@sku', qty int PATH '@qty') AS t;

-- Output:
-- BOOK-1 | 2
-- PEN-7 | 5
```

If the document has a [default namespace](06-XML.md#namespaces), you must declare it in the query too, or you get no rows and no error.

## CSV

```sql
-- SQL Server
CREATE TABLE dbo.Orders (id int, customer nvarchar(100), note nvarchar(200), total decimal(10, 2));

BULK INSERT dbo.Orders FROM 'C:\data\orders.csv'
WITH (FORMAT = 'CSV', FIRSTROW = 2, CODEPAGE = '65001', ROWTERMINATOR = '0x0a');
```

```sql
-- PostgreSQL
CREATE TABLE orders (id int, customer text, note text, total numeric(10, 2));
\copy orders FROM 'orders.csv' WITH (FORMAT csv, HEADER)

SELECT id, customer, note, total FROM orders;

-- Output:
-- 1001 | Lovelace, Ada | Says "hi" | 42.50
-- 1002 | Grace Hopper | NULL | 18.00
```

- SQL Server reads the path on the **server**, not on your machine.
- `FIRSTROW = 2` and `HEADER` skip the line of column names.
- PostgreSQL loads an empty field as `NULL` and `""` as an empty string.

[← Structured Data File Formats](../README.md)
