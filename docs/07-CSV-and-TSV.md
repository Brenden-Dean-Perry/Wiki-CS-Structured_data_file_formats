[← Structured Data File Formats](../README.md) | [Next page: INI and .env →](08-INI-and-Env.md)

# CSV and TSV

**CSV** (Comma-Separated Values) stores a table as text: one row per line, with commas between the columns. It is older than every other format here, and any spreadsheet or database can read it. It was in use for decades before [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180) described it in 2005, so files in the wild vary a lot. **TSV** is the same idea with tabs instead of commas.

| | |
| --- | --- |
| **File extension** | `.csv`, `.tsv` |
| **Media type** | `text/csv`, `text/tab-separated-values` |
| **Comments** | No |
| **Best at** | Flat tables, spreadsheets, and bulk database loads |
| **Weakest at** | Nested data, and anything where types matter |

- [Syntax](#syntax)
- [Why splitting on commas fails](#why-splitting-on-commas-fails)
- [CSV in C#](#csv-in-c)
- [Culture: the decimal comma](#culture-the-decimal-comma)
- [What spreadsheets do to your data](#what-spreadsheets-do-to-your-data)
- [TSV](#tsv)
- [Pros and cons](#pros-and-cons)

## Syntax

```csv
id,customer,note,total
1001,"Lovelace, Ada","Says ""hi""",42.50
1002,Grace Hopper,,18.00
```

The rules in RFC 4180:

- The first line may be a **header** with the column names.
- A field that contains a comma, a double quote, or a line break must be wrapped in double quotes.
- Inside a quoted field, a double quote is written twice: `""`.
- Every row should have the same number of fields.
- Lines end with `\r\n`, although most programs also accept `\n`.

Row 1001 therefore holds the values `1001`, `Lovelace, Ada`, `Says "hi"`, and `42.50`.

A **dialect** is a variation on these rules, such as `;` as the separator, `\"` for quotes, or no header. Nothing in the file says which dialect it uses, so sender and receiver have to agree.

## Why splitting on commas fails

```csharp
string row = "1001,\"Lovelace, Ada\",\"Says \"\"hi\"\"\",42.50";

string[] parts = row.Split(',');
Console.WriteLine(parts.Length);
Console.WriteLine(string.Join(" | ", parts));

// Output:
// 5
// 1001 | "Lovelace |  Ada" | "Says ""hi""" | 42.50
```

There should be four fields. The name was cut in half, the quotes were left in, and every later column moved over by one.

Reading line by line doesn't fix it either, because a quoted field may contain a real line break. **Always use a CSV library.**

## CSV in C#

.NET has no general-purpose CSV reader. **CsvHelper** is a popular choice:

```csharp
// Package: CsvHelper (current versions; the API changed in 34)
using CsvHelper;

string csv = """"
    id,customer,note,total
    1001,"Lovelace, Ada","Says ""hi""",42.50
    1002,Grace Hopper,,18.00
    """";

using var reader = CsvReader.FromText(csv);   // or CsvReader.FromFile("orders.csv")
while (reader.Read())
{
    int id = reader.Parse<int>("id");
    string customer = reader.GetString("customer");
    string note = reader.GetString("note");
    decimal total = reader.Parse<decimal>("total");
    Console.WriteLine($"{id} | {customer} | {note} | {total}");
}

// Output:
// 1001 | Lovelace, Ada | Says "hi" | 42.50
// 1002 | Grace Hopper |  | 18.00
```

Writing adds quotes only where they are needed:

```csharp
// Package: CsvHelper (current versions; the API changed in 34)
using CsvHelper;

var text = new StringWriter();
using (var writer = CsvWriter.Create(text))   // or CsvWriter.ToFile("orders.csv")
{
    writer.WriteHeader("id", "customer", "total");
    writer.WriteField(1001);
    writer.WriteField("Lovelace, Ada");
    writer.WriteField(42.50m);
    writer.EndRecord();
}
Console.Write(text);

// Output:
// id,customer,total
// 1001,"Lovelace, Ada",42.50
```

The reader streams, so it handles files larger than memory.

## Culture: the decimal comma

Many countries write 42.50 as `42,50`. This **culture** setting affects parsing, and it can go wrong without an error:

```csharp
using System.Globalization;

var german = CultureInfo.GetCultureInfo("de-DE");

Console.WriteLine(decimal.Parse("42.50", CultureInfo.InvariantCulture) == 42.5m);
Console.WriteLine(decimal.Parse("42.50", german) == 4250m);

// Output:
// True
// True
```

In German, `.` separates thousands, so `42.50` was read as four thousand two hundred fifty. `decimal.Parse(text)` with no culture uses the computer's settings, so the same code can work on your machine and fail on a customer's.

- For files that programs exchange, always write and read with `CultureInfo.InvariantCulture`.
- Excel in these regions saves "CSV" with `;` between columns, because the comma is taken. Expect both kinds from users.
- Write dates as `yyyy-MM-dd`, which has only one reading.

## What spreadsheets do to your data

Opening a CSV file in a spreadsheet and saving it again can change it, because the spreadsheet guesses types much like YAML does:

| In the file | After opening in Excel | Why |
| --- | --- | --- |
| `00123` | `123` | Read as a number |
| `1234567890123456789` | `1234567890123450000` | Excel keeps 15 significant digits |
| `MARCH1` | `1-Mar` | Looks like a date. This was the name of a human gene, and it was officially renamed `MARCHF1` in part because of this problem |
| `Zoë` | `ZoÃ«` | UTF-8 file without a [BOM](01-Core-Concepts.md#text-encoding) |

To avoid this, import with **Data > From Text/CSV** and set those columns to Text, rather than double-clicking the file.

Cells that begin with `=`, `+`, `-`, or `@` can also run as formulas, which is a [security risk](11-Security.md#csv-formula-injection).

## TSV

```tsv
id	customer	total
1001	Lovelace, Ada	42.50
```

Tabs rarely appear in real text, so most values need no quoting. The catch is that TSV files usually have no quoting rule at all. A tab or line break inside a value must be removed or replaced, or written with an escape such as `\t` that both sides have agreed on.

## Pros and cons

| Pros | Cons |
| --- | --- |
| Opens in any spreadsheet | No types: everything is text |
| Very compact, since names appear only once | No nesting |
| Fast to [load into databases](13-Databases.md#csv) | Many dialects, and nothing in the file says which one |
| Easy to stream and append | Null and empty look the same |
| People can read and edit it | A line break inside a value defeats line-based tools |

[← Structured Data File Formats](../README.md) | [Next page: INI and .env →](08-INI-and-Env.md)
