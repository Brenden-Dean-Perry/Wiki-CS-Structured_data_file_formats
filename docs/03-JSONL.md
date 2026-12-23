[← Structured Data File Formats](../README.md) | [Next page: YAML →](04-YAML.md)

# JSONL

**JSONL** (JSON Lines) is a text file where every line is one complete JSON value. That single rule fixes JSON's two weak spots, very large files and appending. Another common name is **NDJSON** (Newline-Delimited JSON), which is the same thing in practice.

| | |
| --- | --- |
| **File extension** | `.jsonl`, sometimes `.ndjson` |
| **Media type** | None is registered. `application/jsonl` and `application/x-ndjson` are both used |
| **Comments** | No |
| **Best at** | Logs, exports, event streams, and machine learning data sets |
| **Weakest at** | Single documents, and anything people read or edit by hand |

- [Syntax](#syntax)
- [Why not just use a JSON array?](#why-not-just-use-a-json-array)
- [Write and append in C#](#write-and-append-in-c)
- [Stream records in C#](#stream-records-in-c)
- [Keep going after a bad line](#keep-going-after-a-bad-line)
- [Pros and cons](#pros-and-cons)

## Syntax

```jsonl
{"id":1001,"customer":"Ada Lovelace","total":42.50}
{"id":1002,"customer":"Grace \"Amazing\" Hopper","total":18.00}
{"id":1003,"customer":"Alan Turing","total":7.25}
```

The [rules](https://jsonlines.org/):

1. The file is UTF-8.
2. Each line is a valid JSON value, usually an object.
3. Lines end with `\n`. `\r\n` also works, because JSON ignores the extra `\r` as whitespace.

There is no `[` at the start, no `]` at the end, and no commas between records.

**What if the text contains a line break?** JSON requires a line break inside a string to be written as the two characters `\n`. A real line break can therefore only appear *between* values, so splitting on line breaks is always safe. CSV doesn't have this guarantee, because a quoted CSV field may contain a real one.

The one thing you can't do is **pretty-print** (spread a record over several indented lines).

## Why not just use a JSON array?

| | JSON array | JSONL |
| --- | --- | --- |
| Add a record | Remove the `]`, add a comma, write the record, put `]` back | Write one line at the end |
| The program crashes halfway through writing | The whole file is invalid | Every finished line is still good |
| One record is damaged | The whole file fails to parse | One line fails |
| Split the work across machines | Needs a parser to find the boundaries | Cut at any line break |
| Command-line tools such as `grep`, `head`, `wc -l` | Not much use | Work on whole records |
| Hold details about the whole file, such as an export date | Easy, with an outer object | No natural place |

A JSON array is like a sealed letter: it isn't complete until the envelope is closed. JSONL is like a stack of postcards, each of which can be read alone.

## Write and append in C#

```csharp
using System.Text.Json;

string path = Path.GetTempFileName();

Order[] orders =
[
    new(1001, "Ada Lovelace", 42.50m),
    new(1002, "Line one\nline two", 18.00m)
];

// WriteIndented must stay false, because each record has to fit on one line.
using (var writer = new StreamWriter(path))
{
    foreach (Order order in orders)
        writer.WriteLine(JsonSerializer.Serialize(order, JsonSerializerOptions.Web));
}

// Adding a record never touches the existing ones.
File.AppendAllText(path, JsonSerializer.Serialize(new Order(1003, "Alan Turing", 7.25m), JsonSerializerOptions.Web) + "\n");

Console.WriteLine(File.ReadAllText(path));

record Order(int Id, string Customer, decimal Total);

// Output:
// {"id":1001,"customer":"Ada Lovelace","total":42.50}
// {"id":1002,"customer":"Line one\nline two","total":18.00}
// {"id":1003,"customer":"Alan Turing","total":7.25}
```

The line break in the second record was escaped as `\n`, so the record still takes one line.

## Stream records in C#

`DeserializeAsyncEnumerable` with `topLevelValues: true` reads one record at a time, so memory use stays flat however large the file is:

```csharp
using System.Text;
using System.Text.Json;

string jsonl = """
    {"id":1001,"customer":"Ada Lovelace","total":42.50}
    {"id":1002,"customer":"Grace Hopper","total":18.00}
    """;

// A real program would use File.OpenRead("orders.jsonl") here.
using var stream = new MemoryStream(Encoding.UTF8.GetBytes(jsonl));

decimal sum = 0;
await foreach (Order? order in JsonSerializer.DeserializeAsyncEnumerable<Order>(
    stream, topLevelValues: true, JsonSerializerOptions.Web))
{
    sum += order!.Total;
}
Console.WriteLine(sum);

record Order(int Id, string Customer, decimal Total);

// Output:
// 60.50
```

Leave out `topLevelValues` and the same method expects one JSON array, and streams its elements. That is how to handle a huge `.json` file that you can't change.

## Keep going after a bad line

The streaming method above stops at the first error. To skip damaged records instead, read line by line and handle each failure on its own:

```csharp
using System.Text.Json;

string[] lines =
[
    """{"id":1001,"total":42.50}""",
    """{"id":1002,"total":""",
    """{"id":1003,"total":7.25}"""
];

int number = 0;
foreach (string line in lines)   // For a file: File.ReadLines(path), which also streams
{
    number++;
    if (string.IsNullOrWhiteSpace(line)) continue;
    try
    {
        Order order = JsonSerializer.Deserialize<Order>(line, JsonSerializerOptions.Web)!;
        Console.WriteLine($"{order.Id}: {order.Total}");
    }
    catch (JsonException)
    {
        Console.WriteLine($"Skipped line {number}");
    }
}

record Order(int Id, decimal Total);

// Output:
// 1001: 42.50
// Skipped line 2
// 1003: 7.25
```

In real code, count or log the skipped lines. Otherwise a broken export looks the same as a small one.

## Pros and cons

| Pros | Cons |
| --- | --- |
| Add a record by writing one line | Hard for people to read when records are large |
| Constant memory use for any file size | No pretty-printing |
| Damage stays within one line | No place for details about the whole file |
| Easy to split, search, and process in parallel | Still repeats every key, though it compresses well |
| Records can be nested and can differ from each other | No formal standard, only a widely followed convention |

[← Structured Data File Formats](../README.md) | [Next page: YAML →](04-YAML.md)
