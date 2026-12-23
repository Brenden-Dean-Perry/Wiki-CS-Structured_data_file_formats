[← Structured Data File Formats](../README.md) | [Next page: TOML →](05-TOML.md)

# YAML

**YAML** (YAML Ain't Markup Language) shows structure with indentation instead of braces, which makes it pleasant to read. It first appeared in 2001 and is now the usual configuration format for DevOps tools: Kubernetes, GitHub Actions, Docker Compose, and Ansible all use it. The simple look hides a large specification, and most YAML trouble comes from that gap.

| | |
| --- | --- |
| **File extension** | `.yaml` or `.yml` |
| **Media type** | `application/yaml` ([RFC 9512](https://www.rfc-editor.org/rfc/rfc9512)) |
| **Comments** | Yes, with `#` |
| **Best at** | Configuration for tools that require it, and files with long text blocks |
| **Weakest at** | Data exchange between programs, and very large files |

- [Syntax](#syntax)
- [Multi-line text](#multi-line-text)
- [Anchors and aliases](#anchors-and-aliases)
- [Several documents in one file](#several-documents-in-one-file)
- [Implicit typing traps](#implicit-typing-traps)
- [YAML in C#](#yaml-in-c)
- [Pros and cons](#pros-and-cons)

## Syntax

```yaml
# A mapping: key, colon, space, value
name: web-api
replicas: 3
enabled: true
owner: null        # ~ or nothing at all also means null

# A nested mapping: indent with spaces
server:
  host: localhost
  port: 8080

# A sequence: one dash per item
tags:
  - web
  - public

# A sequence of mappings: the dash starts the item, and its keys line up
volumes:
  - name: data
    size: 10
  - name: logs
    size: 5

# Flow style: compact and JSON-like
limits: { cpu: 2, memory: 512 }
```

- **Tabs are not allowed for indentation.** Use spaces, usually two per level.
- The **space after the colon is required**. `port:8080` is the single string `port:8080`, not a key and a value.
- YAML 1.2 was designed so that JSON is also valid YAML. That is handy when you have a YAML parser and a JSON file.

Because indentation carries the meaning, one wrong space can change the data without causing an error:

```yaml
server:
  host: localhost
port: 8080
```

This is valid, but `port` is no longer part of `server`.

## Multi-line text

This is something YAML does better than any other format here. A **block scalar** is text that continues over the indented lines below it:

| Marker | Name | Line breaks |
| --- | --- | --- |
| `\|` | Literal | Kept as they are |
| `>` | Folded | Single breaks become spaces, and a blank line becomes a break |

```csharp
// Package: YamlDotNet
using System.Text.Json;
using YamlDotNet.Serialization;

string yaml = """
    script: |
      echo one
      echo two
    summary: >
      This long sentence
      is one line.
    trimmed: |-
      no break at the end
    """;

var data = new DeserializerBuilder().Build().Deserialize<Dictionary<string, string>>(yaml);
foreach (var (key, value) in data)
    Console.WriteLine($"{key}: {JsonSerializer.Serialize(value)}");

// Output:
// script: "echo one\necho two\n"
// summary: "This long sentence is one line.\n"
// trimmed: "no break at the end"
```

Each result ends with one line break unless you add `-` (as in `|-` or `>-`), which removes it. A stray final line break is a common reason that a token or password copied into YAML doesn't work.

## Anchors and aliases

An **anchor** (`&name`) labels a value. An **alias** (`*name`) reuses it.

```yaml
defaults: &defaults
  retries: 3
  timeout: 30

billing:
  <<: *defaults     # copy every key from defaults
  timeout: 60       # then override one

search: *defaults   # exactly the same as defaults
```

`billing` ends up with `retries: 3` and `timeout: 60`.

The `<<` **merge key** was an optional extra for YAML 1.1 and isn't part of the 1.2 specification. Many parsers support it, but some don't, or need it switched on. In YamlDotNet, you wrap the parser in a `MergingParser`.

## Several documents in one file

A line with `---` starts a new document. Kubernetes files use this often:

```yaml
kind: Service
name: web
---
kind: Deployment
name: web
```

Many simple "load" functions expect only one document, so check that your code handles all of them.

## Implicit typing traps

As [Core concepts](01-Core-Concepts.md#types-who-decides-what-a-value-means) explained, an unquoted YAML value gets its type by matching patterns. The patterns changed between YAML 1.1 (2005) and 1.2 (2009), and parsers for both versions are still in wide use. The same file can therefore mean different things to different programs.

These results are from two real parsers: PyYAML for Python, which follows 1.1, and `yaml` for JavaScript, which follows 1.2.

| You write | YAML 1.1 (PyYAML) | YAML 1.2 (`yaml` for JavaScript) | You probably meant |
| --- | --- | --- | --- |
| `country: NO` | `False` | `"NO"` | Norway |
| `version: 1.10` | `1.1` | `1.1` | `"1.10"` |
| `ports: 22:22` | `1342` | `"22:22"` | `"22:22"` |
| `mode: 0777` | `511` | `777` | It depends |
| `zip: 012345` | `5349` | `12345` | `"012345"` |
| `day: 2026-03-14` | A date | `"2026-03-14"` | Either |

Why each one happens:

- **`NO`:** YAML 1.1 accepts `yes`, `no`, `on`, and `off` as Booleans. This is known as the **Norway problem**, after the country code. YAML 1.2 accepts only `true` and `false`.
- **`1.10`:** This matches the pattern for a decimal number, and as numbers, 1.10 and 1.1 are equal.
- **`22:22`:** YAML 1.1 has **sexagesimal** (base 60) numbers, intended for times. 22 × 60 + 22 = 1342. Docker port mappings run into this.
- **`0777` and `012345`:** In YAML 1.1, a leading zero means **octal** (base 8). In 1.2, octal is written `0o777`.

**The fix is one habit: put quotes around text that could be mistaken for something else.** That includes versions, country codes, ZIP codes, phone numbers, times, and IDs.

```yaml
country: "NO"
version: "1.10"
ports: "22:22"
```

## YAML in C#

.NET has no built-in YAML support. **YamlDotNet** is the most widely used package:

```csharp
// Package: YamlDotNet
using YamlDotNet.Serialization;
using YamlDotNet.Serialization.NamingConventions;

string yaml = """
    name: web-api
    server:
      host: localhost
      port: 8080
    tags: [web, public]
    """;

var deserializer = new DeserializerBuilder()
    .WithNamingConvention(CamelCaseNamingConvention.Instance)
    .WithDuplicateKeyChecking()
    .Build();

AppConfig config = deserializer.Deserialize<AppConfig>(yaml);
Console.WriteLine($"{config.Name} at {config.Server.Host}:{config.Server.Port}, {config.Tags.Count} tags");

class AppConfig
{
    public string Name { get; set; } = "";
    public Server Server { get; set; } = new();
    public List<string> Tags { get; set; } = [];
}

class Server
{
    public string Host { get; set; } = "";
    public int Port { get; set; }
}

// Output:
// web-api at localhost:8080, 2 tags
```

`WithDuplicateKeyChecking()` makes a repeated key an error. Without it, the last value silently wins.

### Your C# type decides how a value is read

YamlDotNet avoids most typing traps by looking at the property you are filling. The same text gives different results:

```csharp
// Package: YamlDotNet
using YamlDotNet.Serialization;

var deserializer = new DeserializerBuilder().Build();

Console.WriteLine(deserializer.Deserialize<string>("NO"));
Console.WriteLine(deserializer.Deserialize<bool>("NO"));
Console.WriteLine(deserializer.Deserialize<string>("22:22"));
Console.WriteLine(deserializer.Deserialize<int>("22:22"));
Console.WriteLine(deserializer.Deserialize<int>("010"));

// Output:
// NO
// False
// 22:22
// 1342
// 8
```

A `string` property keeps the original text. A `bool` or `int` property follows YAML 1.1 rules, so `22:22` becomes 1342 and `010` becomes 8.

The same care applies when you *write* YAML, because another parser may read it. Add `.WithQuotingNecessaryStrings(quoteYaml1_1Strings: true)` to YamlDotNet's `SerializerBuilder`, and it puts quotes around risky text such as `NO`.

## Pros and cons

| Pros | Cons |
| --- | --- |
| Very readable, with little punctuation | A wrong space can change the meaning without an error |
| Comments | Implicit typing gives surprising results |
| Excellent multi-line text | Parsers disagree, especially between versions 1.1 and 1.2 |
| Anchors reduce repetition | The specification is large, and few parsers support all of it |
| Required by many DevOps tools, with good editor support | Slower to parse than JSON, and [some parsers can create arbitrary objects](11-Security.md#yaml-tags-that-create-objects) |

[← Structured Data File Formats](../README.md) | [Next page: TOML →](05-TOML.md)
