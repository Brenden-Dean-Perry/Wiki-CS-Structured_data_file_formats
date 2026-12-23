[← Structured Data File Formats](../README.md) | [Next page: Choosing a format →](10-Choosing-a-Format.md)

# Comparison

All the formats side by side. For help with a decision, go to [Choosing a format](10-Choosing-a-Format.md).

- [Features](#features)
- [Data types](#data-types)
- [Pros and cons at a glance](#pros-and-cons-at-a-glance)
- [Tool support](#tool-support)
- [File size, measured](#file-size-measured)
- [What about speed?](#what-about-speed)
- [Pairs people often compare](#pairs-people-often-compare)

## Features

| | JSON | JSONL | YAML | TOML | XML | CSV | INI | .env |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Comments | No | No | Yes | Yes | Yes | No | Yes | Usually |
| Nesting | Yes | Yes | Yes | Yes, awkward when deep | Yes | No | One level | No |
| Lists | Yes | Yes | Yes | Yes | Repeated elements | Rows only | No | No |
| Mixed text and markup | No | No | No | No | Yes | No | No | No |
| Multi-line text | As `\n` | As `\n` | Excellent | Good | Good | In quotes | Rarely | Varies |
| Indentation matters | No | No | **Yes** | No | No | No | Rarely | No |
| Append without rewriting | No | **Yes** | As a new document | Only a new table at the end | No | **Yes** | Rarely safe | Yes |
| Read one record at a time | With a streaming parser | **Easy** | Per document | No | With a streaming parser | **Easy** | Not applicable | Not applicable |
| Common schema language | JSON Schema | JSON Schema, per line | JSON Schema | JSON Schema | XSD | None | None | None |
| Formal specification | RFC 8259 | Convention only | yaml.org | toml.io | W3C | RFC 4180, loosely followed | None | None |

## Data types

What the *file itself* can say about a value, without a schema:

| | JSON | YAML | TOML | XML | CSV | INI, .env |
| --- | --- | --- | --- | --- | --- | --- |
| Text | Yes | Yes | Yes | Yes | Yes | Yes |
| Number | One number type | Integer and float | Integer and float | As text | As text | As text |
| Boolean | Yes | Yes | Yes | As text | As text | As text |
| Null | Yes | Yes | **No** | `xsi:nil` convention | Unclear | No |
| Date and time | As text | Depends on version and parser | **Yes** | As text | As text | As text |
| Infinity, NaN | No | Yes | Yes | As text | As text | As text |
| Binary | As Base64 text | `!!binary`, if supported | As Base64 text | As Base64 text | As Base64 text | No |

**Base64** is a way of writing any bytes using 64 safe characters. It makes the data about a third larger.

JSONL has the same types as JSON. XML gets real types once an XSD is applied.

## Pros and cons at a glance

| Format | Biggest strengths | Biggest weaknesses |
| --- | --- | --- |
| [JSON](02-JSON.md) | Supported everywhere, simple, clear types | No comments, no dates, poor for huge files |
| [JSONL](03-JSONL.md) | Streams, appends, and survives damage | Hard for people to read, no formal standard |
| [YAML](04-YAML.md) | Readable, comments, long text | Indentation errors, guessed types, parser differences |
| [TOML](05-TOML.md) | Clear types, comments, dates, strict errors | Awkward for deep nesting, smaller ecosystem |
| [XML](06-XML.md) | Strongest validation, mixed content, namespaces | Verbose, complex, risky features to switch off |
| [CSV](07-CSV-and-TSV.md) | Compact, universal for tables | No types or nesting, many dialects |
| [INI](08-INI-and-Env.md#ini) | Simplest settings file | No standard, text only |
| [.env](08-INI-and-Env.md#env) | Fits how platforms pass settings | Flat, text only, easy to leak |

## Tool support

| Format | C# | SQL Server and PostgreSQL |
| --- | --- | --- |
| JSON | Built in | Built in |
| JSONL | Built in | Load as text, then use the JSON functions |
| YAML | Package: YamlDotNet | No |
| TOML | Package: Tomlyn | No |
| XML | Built in | Built in |
| CSV | Package: CsvHelper | Built-in bulk loading |
| INI | Package: Microsoft.Extensions.Configuration.Ini | No |

[Structured files and databases](13-Databases.md) has examples.

## File size, measured

The same 1,000 flat records, written in each format and then compressed with gzip:

| Format | Plain | Gzipped |
| --- | --- | --- |
| CSV | 32.1 KB | 7.2 KB |
| JSON, compact | 66.1 KB | 7.9 KB |
| JSONL | 66.1 KB | 7.9 KB |
| YAML | 66.1 KB | 8.0 KB |
| TOML | 76.1 KB | 8.2 KB |
| JSON, indented | 96.1 KB | 8.6 KB |
| XML, compact | 100.1 KB | 8.7 KB |
| XML, indented | 126.1 KB | 9.1 KB |

What the numbers show:

- **CSV is about half the size of the others** before compression, because column names appear once and not in every record.
- **Indentation costs a lot.** Indented JSON is about 45% larger than compact JSON.
- **XML is large** because each name is written twice, in the opening and closing tags.
- **Compression nearly removes the difference.** Indented XML is almost four times the size of CSV as plain text, but only about 25% larger after gzip. Repeated names are exactly what compression handles best.

So if your files are compressed anyway, as most web traffic is, size is a weak reason to choose one text format over another.

Exact numbers depend on your data. Longer names and shorter values make the gap wider.

<details>
<summary>The program that measured this</summary>

```csharp
// Packages: YamlDotNet, Tomlyn, CsvHelper
using System.IO.Compression;
using System.Text;
using System.Text.Json;
using System.Xml.Linq;
using CsvHelper;
using Tomlyn;
using YamlDotNet.Serialization;
using YamlDotNet.Serialization.NamingConventions;

string[] names = ["Ada Lovelace", "Grace Hopper", "Alan Turing", "Edsger Dijkstra", "Barbara Liskov"];
var random = new Random(42);
Order[] orders = Enumerable.Range(1, 1000)
    .Select(i => new Order(1000 + i, names[random.Next(names.Length)], random.Next(2) == 0, random.Next(100, 100_000) / 100.0))
    .ToArray();

var pretty = new JsonSerializerOptions(JsonSerializerDefaults.Web) { WriteIndented = true };
var tomlOptions = new TomlSerializerOptions { PropertyNamingPolicy = JsonNamingPolicy.CamelCase };
var yaml = new SerializerBuilder().WithNamingConvention(CamelCaseNamingConvention.Instance).Build();

var csv = new StringWriter();
using (var writer = CsvWriter.Create(csv))
{
    writer.WriteHeader("id", "customer", "paid", "total");
    foreach (Order o in orders)
    {
        writer.WriteField(o.Id);
        writer.WriteField(o.Customer);
        writer.WriteField(o.Paid);
        writer.WriteField(o.Total);
        writer.EndRecord();
    }
}

var xml = new XElement("orders", orders.Select(o => new XElement("order",
    new XElement("id", o.Id), new XElement("customer", o.Customer),
    new XElement("paid", o.Paid), new XElement("total", o.Total))));

var results = new Dictionary<string, string>
{
    ["CSV"] = csv.ToString(),
    ["JSON, compact"] = JsonSerializer.Serialize(orders, JsonSerializerOptions.Web),
    ["JSONL"] = string.Concat(orders.Select(o => JsonSerializer.Serialize(o, JsonSerializerOptions.Web) + "\n")),
    ["YAML"] = yaml.Serialize(orders),
    ["TOML"] = TomlSerializer.Serialize(new { Orders = orders }, tomlOptions),
    ["JSON, indented"] = JsonSerializer.Serialize(orders, pretty),
    ["XML, compact"] = xml.ToString(SaveOptions.DisableFormatting),
    ["XML, indented"] = xml.ToString()
};

foreach (var (name, text) in results)
{
    byte[] raw = Encoding.UTF8.GetBytes(text);
    using var buffer = new MemoryStream();
    using (var gzip = new GZipStream(buffer, CompressionLevel.Optimal, leaveOpen: true))
        gzip.Write(raw);
    Console.WriteLine($"{name,-15}{raw.Length / 1000.0,7:F1} KB{buffer.Length / 1000.0,7:F1} KB gzipped");
}

record Order(int Id, string Customer, bool Paid, double Total);

// Output:
// CSV               32.1 KB    7.2 KB gzipped
// JSON, compact     66.1 KB    7.9 KB gzipped
// JSONL             66.1 KB    7.9 KB gzipped
// YAML              66.1 KB    8.0 KB gzipped
// TOML              76.1 KB    8.2 KB gzipped
// JSON, indented    96.1 KB    8.6 KB gzipped
// XML, compact     100.1 KB    8.7 KB gzipped
// XML, indented    126.1 KB    9.1 KB gzipped
```

</details>

## What about speed?

This guide gives no speed ranking, because results depend more on the parser and the data than on the format. Some patterns do hold in general:

- CSV and JSON parsers are usually the fastest of the text formats, because the grammars are simple and a lot of work has gone into them.
- YAML is usually the slowest, because its grammar is large and depends on context.
- For settings files, speed hardly matters. They are small and read once.
- If parsing really is your bottleneck, a [binary format](12-Beyond-Text-Formats.md) will usually gain more than switching between text formats.

To compare libraries on your own data, use [BenchmarkDotNet](https://benchmarkdotnet.org/).

## Pairs people often compare

**JSON or YAML?** JSON when programs write the file, YAML when people do and the tool expects it. YAML's comments and readability are worth it only if someone actually edits the file.

**YAML or TOML?** For a new settings file with one or two levels of nesting, TOML is safer: nothing is guessed, and mistakes are reported. For deep nesting or long text blocks, YAML reads better.

**JSON or JSONL?** One document: JSON. Many separate records: JSONL. A good test is to ask, "Would I ever want to add one more to the end?"

**JSON or XML?** JSON for most data exchange. XML when you need mixed content, namespaces, strict XSD contracts, or when the other side requires it.

**CSV or JSONL?** CSV for flat tables, above all when people will open them in a spreadsheet. JSONL when records are nested, when their fields differ, or when types matter.

[← Structured Data File Formats](../README.md) | [Next page: Choosing a format →](10-Choosing-a-Format.md)
