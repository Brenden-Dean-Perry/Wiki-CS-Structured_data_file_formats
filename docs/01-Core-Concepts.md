[← Structured Data File Formats](../README.md) | [Next page: JSON →](02-JSON.md)

# Core Concepts

These ideas apply to every format in this guide. Once they are clear, each format is mostly a matter of punctuation.

- [Syntax and data model](#syntax-and-data-model)
- [The three shapes of data](#the-three-shapes-of-data)
- [Types: who decides what a value means?](#types-who-decides-what-a-value-means)
- [Missing, null, and empty](#missing-null-and-empty)
- [Well-formed and valid](#well-formed-and-valid)
- [Loading everything or streaming](#loading-everything-or-streaming)
- [Text encoding](#text-encoding)
- [Round trips](#round-trips)

## Syntax and data model

A format has two layers:

- The **syntax** is how it looks: braces, tags, indentation.
- The **data model** is what it can express: which kinds of values exist and how they can be combined.

Compare it to spoken languages. "Two books" and "deux livres" have different syntax but the same meaning.

These two snippets have different syntax and an identical data model:

```json
{ "server": { "port": 8080 } }
```

```yaml
server:
  port: 8080
```

That distinction explains why some conversions are easy and others lose information. JSON to YAML is easy, because YAML can express everything JSON can. JSON to CSV is not, because a grid of rows has nowhere to put nested data.

## The three shapes of data

Nearly all structured data is built from three pieces:

| Shape | Meaning | JSON | YAML | TOML | XML |
| --- | --- | --- | --- | --- | --- |
| **Scalar** | One single value | `42`, `"hi"` | `42`, `hi` | `42`, `"hi"` | Text or an attribute |
| **Mapping** | Named values | Object `{}` | Mapping | Table | Child elements or attributes |
| **Sequence** | An ordered list | Array `[]` | Sequence | Array | Repeated elements |

The names differ (object, map, dictionary, table), but the idea is the same.

Formats built on these three pieces form a **tree**: one root value, with branches inside branches. CSV is the exception. Its model is a **table**, which is rows and columns of scalars and nothing deeper.

XML also differs in a way that matters. It has no built-in mapping or sequence type, only elements that contain text and other elements. If an `<items>` element holds a single `<item>`, nothing in the file says whether that is a list of one or a plain child. The reader has to know.

## Types: who decides what a value means?

When a program reads `1001`, is that a number or text? Formats answer in three ways.

| Approach | Formats | How it works |
| --- | --- | --- |
| **Explicit syntax** | JSON, TOML | Quotes mean text and no quotes mean something else, so the file decides |
| **Implicit typing** | YAML | An unquoted value is matched against patterns, so the *parser* decides |
| **Untyped text** | CSV, INI, `.env`, XML without a schema | Everything is text, so the *program reading it* decides |

Implicit typing is convenient but can guess wrong. In YAML, `version: 1.10` is a number, and the number 1.10 is the same as 1.1. The trailing zero is gone before your code sees it. The [YAML page](04-YAML.md#implicit-typing-traps) covers this in detail.

Untyped text never guesses, but it moves the work to you. If a CSV cell contains `01/02/2026`, only the people exchanging the file know whether that is January 2 or February 1.

## Missing, null, and empty

These three are different, and mixing them up causes real bugs:

| State | JSON | Meaning |
| --- | --- | --- |
| Missing | `{ }` | The sender said nothing about `notes` |
| Null | `{ "notes": null }` | The sender said there is no value |
| Empty | `{ "notes": "" }` | The value is known, and it is empty text |

In an API that updates a record, missing often means "leave it alone" and null means "clear it".

Not every format can express all three:

- **TOML** has no null. You leave the key out.
- **CSV** can't reliably separate null from empty. Both usually look like nothing between two commas.
- **XML** has a convention for null, the attribute `xsi:nil="true"`, but both sides have to agree to use it.

## Well-formed and valid

- **Well-formed** means the text follows the format's syntax rules. Any parser can check this. (XML uses this exact term. For other formats, people often just say "valid JSON".)
- **Valid** means the data also follows the rules for *your* kind of document, for example "every order has an `id`, and `qty` is at least 1".

A **schema** is a file that describes those second rules so that a tool can check them.

This is well-formed JSON, but it isn't a valid order:

```json
{ "id": "banana", "qty": -5 }
```

It is like a sentence with perfect grammar that makes no sense: "The banana ordered minus five Tuesdays."

| Format | Schema language |
| --- | --- |
| JSON | [JSON Schema](https://json-schema.org/) |
| YAML, TOML | Usually JSON Schema as well, applied to the parsed data |
| XML | XSD, the XML Schema Definition language, plus DTD and RELAX NG |
| CSV | Nothing in common use |

## Loading everything or streaming

There are two ways to read a file:

- **Load it all.** The parser builds the whole tree in memory. You can move around in it freely, but memory use grows with the file, and the tree is often several times larger than the text.
- **Stream it.** The parser hands you one piece at a time and forgets it afterward. Memory use stays small and flat, but you can only move forward.

Loading is like printing a whole book before reading it. Streaming is like reading over someone's shoulder as they turn the pages.

The format affects how easy streaming is. In JSONL and simple CSV, a line break ends a record, so a reader can take one line at a time. A JSON array is a single value that isn't finished until its closing `]`, so streaming it takes a parser that can report partial progress. .NET has one, and the [JSONL page](03-JSONL.md) shows both.

## Text encoding

Files hold bytes, not letters. An **encoding** is the rule for turning one into the other. **UTF-8** can represent every Unicode character and is the normal choice for every format here. JSON sent between systems must use it (RFC 8259), and TOML requires it.

If the writer uses one encoding and the reader assumes another, you get garbled text (**mojibake**):

```csharp
using System.Text;

byte[] bytes = Encoding.UTF8.GetBytes("Zoë");
Console.WriteLine(Encoding.UTF8.GetString(bytes));
Console.WriteLine(Encoding.Latin1.GetString(bytes));

// Output:
// Zoë
// ZoÃ«
```

`ë` takes two bytes in UTF-8. Latin-1 treats every byte as its own character, so one letter turns into two.

A **byte order mark** (BOM) is three optional bytes, `EF BB BF`, at the start of a UTF-8 file. Excel uses it to recognize UTF-8 in CSV files. RFC 8259 says JSON sent over a network must not have one, and some parsers fail on it. In C#, `new UTF8Encoding(encoderShouldEmitUTF8Identifier: false)` writes without it.

## Round trips

A **round trip** means reading a file and writing it back. The *data* usually survives. These details often don't:

- Comments
- Key order, blank lines, and indentation
- How a value was written, such as `1.50` compared with `1.5`, or `'text'` compared with `"text"`

This matters when a program edits a file that people also edit. If your tool loads a settings file, changes one value, and saves it, everyone's comments may vanish. Use a parser that keeps a full **syntax tree** (a tree of the original text, including comments and spacing), or change only the text you need to change.

[← Structured Data File Formats](../README.md) | [Next page: JSON →](02-JSON.md)
