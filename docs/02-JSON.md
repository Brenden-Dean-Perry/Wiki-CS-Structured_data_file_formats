[← Structured Data File Formats](../README.md) | [Next page: JSONL →](03-JSONL.md)

# JSON

**JSON** (JavaScript Object Notation) is the default choice for passing data between programs. Douglas Crockford popularized it in the early 2000s, based on the way JavaScript writes objects. Its strength is how little there is to it: six kinds of value and a few punctuation marks. The current standard is [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259).

| | |
| --- | --- |
| **File extension** | `.json` |
| **Media type** | `application/json` |
| **Comments** | No |
| **Best at** | APIs, data exchange, and storing nested data |
| **Weakest at** | Files people edit by hand, and very large files |

- [Syntax](#syntax)
- [Mistakes that break a file](#mistakes-that-break-a-file)
- [JSON in C#](#json-in-c)
- [Number precision](#number-precision)
- [Duplicate keys](#duplicate-keys)
- [Checking structure with JSON Schema](#checking-structure-with-json-schema)
- [JSONC and JSON5](#jsonc-and-json5)
- [Pros and cons](#pros-and-cons)

## Syntax

```json
{
  "string": "Ada said \"hi\"\n",
  "number": 42.5,
  "exponent": 1.5e3,
  "boolean": true,
  "nothing": null,
  "array": [1, 2, 3],
  "object": { "nested": "yes" }
}
```

- Keys must be strings in **double** quotes.
- Inside a string, `\` starts an **escape sequence**, which is a code for a character that can't appear as itself: `\"` for a quote, `\\` for a backslash, `\n` for a line break, `\u00EB` for a character by number.
- Any value can be the top level of a file, not only an object or array.
- Spaces and line breaks between values have no meaning.

There is no date type. By convention, dates are strings in ISO 8601 form, such as `"2026-03-14T09:30:00Z"`.

## Mistakes that break a file

| Wrong | Right | Why |
| --- | --- | --- |
| `{ "a": 1, }` | `{ "a": 1 }` | No comma after the last item |
| `{ 'a': 1 }` | `{ "a": 1 }` | Double quotes only |
| `{ a: 1 }` | `{ "a": 1 }` | Keys need quotes |
| `{ "a": 01 }` | `{ "a": 1 }` | No leading zeros |
| `{ "a": .5 }` | `{ "a": 0.5 }` | A digit is needed before the point |
| `{ "a": NaN }` | `{ "a": null }` | `NaN` and `Infinity` don't exist in JSON |
| `{ "a": 1 } // note` | `{ "a": 1 }` | No comments |

## JSON in C#

`System.Text.Json` is built into .NET.

### Convert to and from your own types

```csharp
using System.Text.Json;

var options = new JsonSerializerOptions(JsonSerializerDefaults.Web) { WriteIndented = true };

var order = new Order(1001, "Ada Lovelace", new DateOnly(2026, 3, 14), 42.50m, null);
string json = JsonSerializer.Serialize(order, options);
Console.WriteLine(json);

Order copy = JsonSerializer.Deserialize<Order>(json, options)!;
Console.WriteLine(copy == order);

record Order(int Id, string Customer, DateOnly PlacedOn, decimal Total, string? Notes);

// Output:
// {
//   "id": 1001,
//   "customer": "Ada Lovelace",
//   "placedOn": "2026-03-14",
//   "total": 42.50,
//   "notes": null
// }
// True
```

`copy == order` is `True` because C# records compare by value.

### Read JSON without defining a type

`JsonNode` lets you explore and edit a document when you don't have, or don't want, a matching class:

```csharp
using System.Text.Json.Nodes;

JsonNode root = JsonNode.Parse("""{ "server": { "port": 8080, "tags": ["web"] } }""")!;

int port = (int)root["server"]!["port"]!;
Console.WriteLine(port);

root["server"]!["port"] = 9090;
root["server"]!["tags"]!.AsArray().Add("public");
Console.WriteLine(root.ToJsonString());

// Output:
// 8080
// {"server":{"port":9090,"tags":["web","public"]}}
```

## Number precision

The JSON standard doesn't limit the size of a number. Many parsers, including JavaScript's, store every number as a **double**: a 64-bit binary floating-point value that is exact for whole numbers only up to 2<sup>53</sup> (9,007,199,254,740,992).

```csharp
using System.Text.Json;

string json = "9007199254740993";

Console.WriteLine(JsonSerializer.Deserialize<long>(json));
Console.WriteLine((long)JsonSerializer.Deserialize<double>(json));

// Output:
// 9007199254740993
// 9007199254740992
```

The second line is off by one, and nothing reported an error. The file is fine. The precision was lost when the reader chose its type.

What to do:

- Send large IDs as **strings**: `"id": "9007199254740993"`.
- Read money into `decimal`, not `double`. `System.Text.Json` reads the digits straight into a `decimal`, so `42.50` stays exact.

## Duplicate keys

RFC 8259 says the names in an object *should* be unique, but it doesn't forbid repeats. Parsers disagree on what this means:

```json
{ "amount": 100, "amount": 999 }
```

| Reader | Result |
| --- | --- |
| `System.Text.Json` (default) | Last value wins: 999 |
| PostgreSQL `jsonb` | Last value wins: 999 |
| SQL Server `json` type | [First value is kept](https://learn.microsoft.com/sql/t-sql/data-types/json-data-type): 100 |

This is a security problem as well as a curiosity. If one service checks the first value and another acts on the last, an attacker can get 999 approved as 100. C# can reject duplicates:

```csharp
using System.Text.Json;

string json = """{ "Amount": 100, "Amount": 999 }""";

Console.WriteLine(JsonSerializer.Deserialize<Payment>(json)!.Amount);

try
{
    JsonSerializer.Deserialize<Payment>(json, JsonSerializerOptions.Strict);
}
catch (JsonException)
{
    Console.WriteLine("Rejected");
}

record Payment(int Amount);

// Output:
// 999
// Rejected
```

`Strict` also rejects properties that your type doesn't have.

## Checking structure with JSON Schema

[JSON Schema](https://json-schema.org/) describes what a valid document looks like, and is itself written in JSON:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["id", "qty"],
  "properties": {
    "id": { "type": "integer" },
    "qty": { "type": "integer", "minimum": 1 }
  }
}
```

With this schema, `{ "id": 1, "qty": 0 }` is well-formed JSON but fails validation, because `qty` is below the minimum.

Editors such as VS Code use schemas for autocomplete and error squiggles. To validate in C#, use a package such as [JsonSchema.Net](https://www.nuget.org/packages/JsonSchema.Net).

## JSONC and JSON5

These are looser relatives, not standard JSON. A strict parser rejects both.

- **JSONC** adds `//` and `/* */` comments. VS Code settings and `tsconfig.json` use it, and those files also allow trailing commas.
- **[JSON5](https://json5.org/)** goes further, with unquoted keys, single quotes, and trailing commas.

.NET can read JSONC when you ask for it:

```csharp
using System.Text.Json;

var options = new JsonSerializerOptions(JsonSerializerDefaults.Web)
{
    ReadCommentHandling = JsonCommentHandling.Skip,
    AllowTrailingCommas = true
};

string jsonc = """
    {
      // Used only on developer machines
      "port": 8080,
    }
    """;

Console.WriteLine(JsonSerializer.Deserialize<Settings>(jsonc, options)!.Port);

record Settings(int Port);

// Output:
// 8080
```

ASP.NET Core reads `appsettings.json` this way, which is why comments work there.

## Pros and cons

| Pros | Cons |
| --- | --- |
| Supported by practically every language | No comments |
| Small, strict grammar, so parsers mostly agree | No date, binary, or exact decimal type |
| Clear types for text, numbers, and Booleans | Repeats every key in every record, so it is bulky |
| Handles nested data naturally | One missing comma makes the whole file unreadable |
| [Good database support](13-Databases.md#json) | Can't be appended to without rewriting the closing `]` |

[← Structured Data File Formats](../README.md) | [Next page: JSONL →](03-JSONL.md)
