[← Structured Data File Formats](../README.md) | [Next page: XML →](06-XML.md)

# TOML

**TOML** (Tom's Obvious, Minimal Language) is a configuration format that looks like an INI file but has real types and a precise specification. Tom Preston-Werner, a co-founder of GitHub, created it in 2013 as a simpler alternative to YAML. You will meet it in Rust (`Cargo.toml`) and Python (`pyproject.toml`).

| | |
| --- | --- |
| **File extension** | `.toml` |
| **Media type** | `application/toml` |
| **Comments** | Yes, with `#` |
| **Best at** | Settings files that people edit |
| **Weakest at** | Deeply nested data, and data exchange between programs |

- [Syntax](#syntax)
- [Tables](#tables)
- [Arrays of tables](#arrays-of-tables)
- [Dates and times](#dates-and-times)
- [Rules that catch mistakes](#rules-that-catch-mistakes)
- [What changed in TOML 1.1](#what-changed-in-toml-11)
- [TOML in C#](#toml-in-c)
- [Pros and cons](#pros-and-cons)

## Syntax

```toml
# Every setting is key = value
title = "Web API"          # text always has quotes
port = 8080
ratio = 0.75
big = 1_000_000            # underscores make long numbers readable
enabled = true
tags = ["web", "public"]

# Single quotes: a literal string, where backslashes are ordinary characters
path = 'C:\apps\web'

# Triple quotes: text over several lines
message = """
Hello,
welcome back."""
```

Text always needs quotes, so TOML has none of YAML's guessing. `country = NO` isn't Norway *or* false. It is a syntax error, and you find out right away.

## Tables

A **table** is TOML's name for a mapping. A header in square brackets starts one, and every key below it belongs to that table until the next header:

```toml
title = "Web API"

[server]
host = "localhost"
port = 8080

[server.tls]
enabled = true
```

As JSON:

```json
{
  "title": "Web API",
  "server": {
    "host": "localhost",
    "port": 8080,
    "tls": { "enabled": true }
  }
}
```

Indentation has no meaning in TOML. The header alone says where you are, like a full street address that makes sense without knowing the previous one.

**A common mistake:** top-level keys must come *before* the first header. A `title` placed at the end of this file would become part of `server.tls`.

Short tables can be written on one line as an **inline table**, and **dotted keys** set nested values without a header:

```toml
point = { x = 1, y = 2 }
server.port = 8080
```

## Arrays of tables

**Double** brackets add one item to a list each time they appear:

```toml
[[plugins]]
name = "auth"
order = 1

[[plugins]]
name = "cache"
order = 2
```

As JSON:

```json
{
  "plugins": [
    { "name": "auth", "order": 1 },
    { "name": "cache", "order": 2 }
  ]
}
```

Read `[[plugins]]` as "start another plugin". `[plugins]`, with single brackets, means one table, and using it twice is an error.

## Dates and times

TOML is the only text format in this guide with date types in its core syntax. They are written without quotes:

```toml
with_offset = 2026-03-14T09:30:00Z     # an exact moment
local_datetime = 2026-03-14T09:30:00   # no time zone
local_date = 2026-03-14
local_time = 09:30:00
```

An **offset** states the distance from UTC, so `with_offset` is one exact moment anywhere in the world. The **local** kinds have no time zone, which suits things like "the shop opens at 09:30".

## Rules that catch mistakes

- **No duplicate keys.** Setting the same key twice is an error, not "last one wins".
- **No null.** To say there is no value, leave the key out.
- **Integers and floats are different types.** `1` is an integer and `1.0` is a float.
- **64-bit integers.** Parsers must handle the whole range without losing digits, so JSON's [number precision problem](02-JSON.md#number-precision) doesn't arise.

## What changed in TOML 1.1

[Version 1.1.0](https://github.com/toml-lang/toml/releases/tag/1.1.0) came out in December 2025, almost five years after 1.0. The most visible change is that inline tables can span several lines and end with a comma:

```toml
# TOML 1.1 only
server = {
  host = "localhost",
  port = 8080,
}
```

It also made seconds optional in times (`09:30`) and added the escapes `\e` and `\xHH`.

**Check your parser's version before using these.** A 1.0 parser rejects the file above. Every valid 1.0 file is still fine in 1.1, so 1.0 syntax is the safe choice for files that other tools read.

## TOML in C#

.NET has no built-in TOML support. **Tomlyn** is a well-established package that works much like `System.Text.Json`:

```csharp
// Package: Tomlyn
using System.Text.Json;
using Tomlyn;

string toml = """
    title = "Web API"
    released = 2026-03-14

    [server]
    host = "localhost"
    port = 8080

    [[plugins]]
    name = "auth"

    [[plugins]]
    name = "cache"
    """;

var options = new TomlSerializerOptions { PropertyNamingPolicy = JsonNamingPolicy.CamelCase };
AppConfig config = TomlSerializer.Deserialize<AppConfig>(toml, options)!;

Console.WriteLine($"{config.Title} at {config.Server.Host}:{config.Server.Port}");
Console.WriteLine($"Released {config.Released:yyyy-MM-dd}, {config.Plugins.Length} plugins");

record AppConfig(string Title, DateOnly Released, Server Server, Plugin[] Plugins);
record Server(string Host, int Port);
record Plugin(string Name);

// Output:
// Web API at localhost:8080
// Released 2026-03-14, 2 plugins
```

Mistakes are reported with their position:

```csharp
// Package: Tomlyn
using Tomlyn;
using Tomlyn.Model;

foreach (string toml in new[] { "country = NO", "port = 1\nport = 2" })
{
    try { TomlSerializer.Deserialize<TomlTable>(toml); }
    catch (TomlException ex) { Console.WriteLine(ex.Message); }
}

// Output:
// (1,11) : error : Unexpected token `NO` while parsing a value.
// (2,8) : error : Duplicate key 'port' was encountered.
```

## Pros and cons

| Pros | Cons |
| --- | --- |
| Clear types, with no guessing | Repetitive and hard to follow when deeply nested |
| Comments | No null |
| Built-in dates and times | Less widely supported than JSON or YAML |
| Duplicate keys are errors | `[[arrays of tables]]` take some getting used to |
| Indentation can't break anything | Not suited to streaming or large data |

[← Structured Data File Formats](../README.md) | [Next page: XML →](06-XML.md)
