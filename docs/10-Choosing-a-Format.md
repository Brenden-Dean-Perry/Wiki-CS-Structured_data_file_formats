[← Structured Data File Formats](../README.md) | [Next page: Security →](11-Security.md)

# Choosing a Format

The first question is always **"does something already decide this for me?"** Kubernetes wants YAML, NuGet wants XML, and Cargo wants TOML. Using what a tool and its users expect beats any theoretical advantage.

If the choice is yours, the next question is who will edit the file.

- [Decision chart](#decision-chart)
- [Common situations](#common-situations)
- [Common mistakes](#common-mistakes)
- [Converting between formats](#converting-between-formats)

## Decision chart

```mermaid
flowchart TD
    A{"Does a tool or partner<br/>require a format?"} -->|Yes| B["Use that one"]
    A -->|No| C{"Will people edit<br/>the file by hand?"}
    C -->|"Yes, as settings"| D{"Deep nesting or<br/>long text blocks?"}
    D -->|No| E["TOML"]
    D -->|Yes| F["YAML"]
    C -->|"Yes, in a spreadsheet"| G["CSV"]
    C -->|No| H{"Is it a document with<br/>text and markup mixed?"}
    H -->|Yes| I["XML"]
    H -->|No| J{"Many separate records,<br/>or one document?"}
    J -->|"One document"| K["JSON"]
    J -->|"Many records"| L{"Flat rows with<br/>the same columns?"}
    L -->|Yes| M["CSV"]
    L -->|"No, nested or varied"| N["JSONL"]
```

The chart gives a starting point. If size or speed is critical, also look at [binary formats](12-Beyond-Text-Formats.md).

## Common situations

| Situation | Suggestion | Why |
| --- | --- | --- |
| Web API | JSON | Every client can read it |
| ASP.NET Core settings | JSON (`appsettings.json`) | It is the framework's default, comments work, and it layers with environment variables |
| Settings for a command-line tool you are writing | TOML | Easy to edit, and mistakes are reported clearly |
| Build and deployment pipelines | YAML | The tools require it |
| Application logs | JSONL | Each event is one line, and a crash can't corrupt earlier ones |
| Data for training or evaluating a language model | JSONL | It is the usual input format, and it streams |
| Export for the finance team | CSV | They will open it in Excel. Consider a real `.xlsx` file if types matter |
| Moving a table between databases | CSV | Both sides have fast bulk loaders |
| Nightly export of nested orders | JSONL, gzipped | Nesting is kept, and any size can be streamed |
| Invoices exchanged with other companies | XML | Standards such as UBL and XSD validation are already in place |
| Secrets on a developer machine | `.env` or .NET user secrets | They stay out of the repository |

## Common mistakes

| Mistake | What happens | Do this instead |
| --- | --- | --- |
| One huge JSON array for a log or export | Each append rewrites the end, and a crash breaks the file | JSONL |
| Reading CSV with `Split(',')` | Breaks on the first quoted comma | A CSV library |
| Building JSON or XML by joining strings | Breaks on quotes or `&`, and allows injection | A serializer |
| Unquoted versions and codes in YAML | `1.10` becomes `1.1` | Quote them |
| JSON for a file people edit every day | No comments to explain settings | TOML, YAML, or JSONC |
| `double` for money | Rounding errors | `decimal` |
| Dates as `03/04/2026` | Read as March 4 or April 3 | `2026-03-04` |

**Injection** means that a value is read as structure instead of data. If a name typed by a user contains `", "admin": true`, joining strings would add a new field to your JSON.

## Converting between formats

A conversion is safe only when the target can express everything in the source. This table shows what is lost:

| From → to | What you may lose |
| --- | --- |
| JSON → YAML | Nothing important, if risky text is quoted |
| YAML → JSON | Comments, anchors (their contents are copied out), non-text keys |
| JSON → TOML | Nulls. The top level must also be an object |
| TOML → JSON | Comments. Dates become text. Integers may lose precision in the reader |
| XML → JSON | The difference between attributes and elements, mixed content, namespaces, comments |
| JSON → XML | Types. Keys that aren't legal element names, such as `"2nd item"`, need renaming |
| JSON → CSV | Nesting, types, and the difference between null and empty |
| CSV → JSON | Nothing, but you must supply the types |

### Convert through your own types

A generic converter can only guess at types. If you read into a C# type first, the type settles every question:

```csharp
// Packages: YamlDotNet, Tomlyn
using System.Text.Json;
using Tomlyn;
using YamlDotNet.Serialization;
using YamlDotNet.Serialization.NamingConventions;

string yaml = """
    name: web-api
    version: 1.10
    port: 8080
    """;

App app = new DeserializerBuilder()
    .WithNamingConvention(CamelCaseNamingConvention.Instance)
    .Build()
    .Deserialize<App>(yaml);

Console.WriteLine(JsonSerializer.Serialize(app, JsonSerializerOptions.Web));
Console.Write(TomlSerializer.Serialize(app, new TomlSerializerOptions { PropertyNamingPolicy = JsonNamingPolicy.CamelCase }));

class App
{
    public string Name { get; set; } = "";
    public string Version { get; set; } = "";
    public int Port { get; set; }
}

// Output:
// {"name":"web-api","version":"1.10","port":8080}
// name = "web-api"
// version = "1.10"
// port = 8080
```

`Version` is a `string` in the class, so `1.10` survived even though the YAML had no quotes. A generic YAML-to-JSON converter would typically write the number `1.1`.

### Flatten nested data for CSV

You have to decide what a row *is*. The usual choice is one row for each item in the innermost list, with the outer values repeated:

```csharp
Order[] orders =
[
    new(1001, "Ada", [new("BOOK-1", 2), new("PEN-7", 5)]),
    new(1002, "Grace", [])
];

var rows = orders.SelectMany(o => o.Items, (o, item) => $"{o.Id},{o.Customer},{item.Sku},{item.Qty}");
foreach (string row in rows) Console.WriteLine(row);

record Order(int Id, string Customer, Item[] Items);
record Item(string Sku, int Qty);

// Output:
// 1001,Ada,BOOK-1,2
// 1001,Ada,PEN-7,5
```

(These values contain no commas or quotes, so plain text is enough to show the idea. Use a CSV library for real data.)

Order 1002 disappeared, because it has no items. This is the same effect as an inner join in SQL. If empty orders matter, use `o.Items.DefaultIfEmpty()` and write blank cells, or export orders and items as two files.

[← Structured Data File Formats](../README.md) | [Next page: Security →](11-Security.md)
