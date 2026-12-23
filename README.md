# Structured Data File Formats

A guide to the text formats that programs use to store and exchange data: JSON, JSONL, YAML, TOML, XML, CSV, INI, and `.env`.

- [What is a structured data format?](#what-is-a-structured-data-format)
- [What problem do they solve?](#what-problem-do-they-solve)
- [Why are there so many?](#why-are-there-so-many)
- [A first example, piece by piece](#a-first-example-piece-by-piece)
- [The same record in every format](#the-same-record-in-every-format)
- [Quick guide: which one should I use?](#quick-guide-which-one-should-i-use)
- [Pages in this guide](#pages-in-this-guide)
- [Running the examples](#running-the-examples)

## What is a structured data format?

Think of a paper order form. It has labeled boxes: *Name*, *Date*, *Total*. Anyone who picks it up knows which value is which because the layout tells them.

A **structured data format** does the same job for a file. It is a set of rules for writing data as text so that a program can tell where each value starts, where it ends, what it is called, and how it relates to the other values.

Two terms come up on every page:

- **Serialization** turns objects in memory into text (or bytes) that can be saved or sent.
- **Parsing** reads that text and works out its structure. **Deserialization** goes one step further and fills in your program's own objects from it.

## What problem do they solve?

Suppose you save an order by joining the values with commas:

```text
1001,Ada Lovelace,42.50
```

This works until a customer is called `Lovelace, Ada`. Now the line has four parts instead of three, and code that splits on commas reads `Ada` as the total:

```text
1001,Lovelace, Ada,42.50
```

**Before:** you invent your own rules for commas, quotes, line breaks, missing values, and lists. Every program that reads the file has to copy those rules exactly.

**After:** you use a format that has already settled those questions, and a tested parser that already exists for your language:

```json
{ "id": 1001, "customer": "Lovelace, Ada", "total": 42.50 }
```

The quotes mark where the name begins and ends, so the comma inside it is just text.

## Why are there so many?

Each format was a reaction to a different need:

| Format | Appeared | Created to |
| --- | --- | --- |
| CSV | 1970s, described in RFC 4180 in 2005 | Move tables between programs |
| INI | 1980s | Hold simple program settings |
| XML | 1998 | Mark up documents and exchange data with strict, checkable rules |
| JSON | Early 2000s | Send data between browsers and servers with less overhead than XML |
| YAML | 2001 | Be comfortable for people to read and write |
| TOML | 2013 | Be a configuration format with fewer surprises than YAML |
| JSONL | Early 2010s | Let JSON be appended to and read one record at a time |

No format replaced the others because they trade different things: strictness, readability, size, nesting, and streaming all pull against each other.

## A first example, piece by piece

JSON is the best place to start, because most of the other formats describe the same shapes with different punctuation.

```json
{
  "id": 1001,
  "customer": "Ada Lovelace",
  "paid": true,
  "notes": null,
  "items": [
    { "sku": "BOOK-1", "qty": 2 },
    { "sku": "PEN-7", "qty": 5 }
  ]
}
```

| Piece | What it is |
| --- | --- |
| `{ ... }` | An **object**: a set of named values |
| `"id": 1001` | A **key** (`id`) and its **value** (`1001`) |
| `"Ada Lovelace"` | A **string**, which is text inside double quotes |
| `true` | A **Boolean**, either `true` or `false` |
| `null` | An explicit "there is no value" |
| `[ ... ]` | An **array**: an ordered list of values |
| The two `{ "sku": ... }` parts | Objects **nested** inside the array |

Reading it in C#:

```csharp
using System.Text.Json;

string json = """
    { "id": 1001, "customer": "Ada Lovelace", "items": [ { "sku": "BOOK-1", "qty": 2 } ] }
    """;

Order order = JsonSerializer.Deserialize<Order>(json, JsonSerializerOptions.Web)!;
Console.WriteLine($"{order.Customer} ordered {order.Items[0].Qty} x {order.Items[0].Sku}");

record Order(int Id, string Customer, Item[] Items);
record Item(string Sku, int Qty);

// Output:
// Ada Lovelace ordered 2 x BOOK-1
```

`JsonSerializerOptions.Web` matches the camelCase names that are usual in JSON, such as `customer`, to the PascalCase names that are usual in C#, such as `Customer`.

## The same record in every format

One small order, written seven ways. Compare how each format marks names, nesting, and types.

**JSON**: braces, brackets, and quotes.

```json
{
  "id": 1001,
  "customer": "Ada Lovelace",
  "paid": true,
  "items": [
    { "sku": "BOOK-1", "qty": 2 },
    { "sku": "PEN-7", "qty": 5 }
  ]
}
```

**JSONL**: one complete JSON value per line. Here, two orders.

```jsonl
{"id":1001,"customer":"Ada Lovelace","paid":true,"items":[{"sku":"BOOK-1","qty":2},{"sku":"PEN-7","qty":5}]}
{"id":1002,"customer":"Grace Hopper","paid":false,"items":[{"sku":"PEN-7","qty":1}]}
```

**YAML**: indentation shows nesting, and `-` marks a list item.

```yaml
id: 1001
customer: Ada Lovelace   # comments are allowed
paid: true
items:
  - sku: BOOK-1
    qty: 2
  - sku: PEN-7
    qty: 5
```

**TOML**: `key = value` lines, grouped under headers.

```toml
id = 1001
customer = "Ada Lovelace"   # comments are allowed
paid = true

[[items]]
sku = "BOOK-1"
qty = 2

[[items]]
sku = "PEN-7"
qty = 5
```

**XML**: named opening and closing tags.

```xml
<order id="1001" paid="true">
  <customer>Ada Lovelace</customer>
  <items>
    <item sku="BOOK-1" qty="2" />
    <item sku="PEN-7" qty="5" />
  </items>
</order>
```

**CSV**: a plain grid. It has no nesting, so the order is repeated once for each item.

```csv
id,customer,paid,sku,qty
1001,Ada Lovelace,true,BOOK-1,2
1001,Ada Lovelace,true,PEN-7,5
```

**INI**: named sections of text settings. It has no lists, so the item number has to go into the section name by convention.

```ini
[order]
id = 1001
customer = Ada Lovelace
paid = true

[item.0]
sku = BOOK-1
qty = 2

[item.1]
sku = PEN-7
qty = 5
```

`.env` files are simpler still: one flat list of `NAME=value` settings. They are covered with INI.

## Quick guide: which one should I use?

| You need | Start with |
| --- | --- |
| A web API, or data passed between programs | JSON |
| Logs, exports, or very large sets of records | JSONL |
| A table for a spreadsheet or a bulk database load | CSV |
| A settings file that people edit by hand | TOML, or whatever your tool already expects |
| Kubernetes, GitHub Actions, or Docker Compose files | YAML, because those tools require it |
| Documents with mixed text and markup, or strict contracts between organizations | XML |
| Per-environment settings for local development | `.env` |

[Choosing a format](docs/10-Choosing-a-Format.md) explains the reasoning behind these.

## Pages in this guide

You don't need to read everything. Start with core concepts, then go to the format you are using.

**Start here**

- [Core concepts](docs/01-Core-Concepts.md): the ideas that every format shares, such as types, null, schemas, and streaming.

**The formats**

- [JSON](docs/02-JSON.md): the default for passing data between programs.
- [JSONL](docs/03-JSONL.md): one JSON record per line, for logs and large data sets.
- [YAML](docs/04-YAML.md): readable configuration, with some typing traps.
- [TOML](docs/05-TOML.md): settings files with clear types.
- [XML](docs/06-XML.md): tagged documents with strict validation.
- [CSV and TSV](docs/07-CSV-and-TSV.md): plain tables.
- [INI and .env](docs/08-INI-and-Env.md): simple name and value settings.

**Deciding**

- [Comparison](docs/09-Comparison.md): features, types, pros and cons, and file sizes side by side.
- [Choosing a format](docs/10-Choosing-a-Format.md): a decision chart, common situations, and converting safely.

**Going further (optional)**

- [Security](docs/11-Security.md): reading files you don't control.
- [Beyond text formats](docs/12-Beyond-Text-Formats.md): when a binary format fits better.
- [Structured files and databases](docs/13-Databases.md): loading and querying in SQL Server and PostgreSQL.

## Running the examples

Each C# example is a complete program. Create a console project with `dotnet new console`, paste the example into `Program.cs`, and use `dotnet run`. If an example needs a package, its first line names it, and `dotnet add package <name>` installs it.
