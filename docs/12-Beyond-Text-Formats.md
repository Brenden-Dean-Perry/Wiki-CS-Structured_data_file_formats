[← Structured Data File Formats](../README.md) | [Next page: Databases →](13-Databases.md)

# Beyond Text Formats

Every format so far is text, which means you can open it in any editor. **Binary formats** give that up in exchange for smaller files and faster parsing. This page is a short map of the options, so that you recognize the names and know when to look further.

- [Why binary is smaller](#why-binary-is-smaller)
- [The main options](#the-main-options)
- [Rows and columns](#rows-and-columns)
- [When to switch](#when-to-switch)

## Why binary is smaller

Take the value `"id": 1001`. In compact JSON, `"id":1001` takes 9 bytes: every character is a byte, and the name is repeated in every record.

**Protobuf** (Protocol Buffers) takes 3 bytes:

```text
08 E9 07
```

- `08` means "field number 1, stored as a variable-length integer". The name `id` isn't in the file. It lives in a separate schema that both sides have.
- `E9 07` is 1001, stored as a **varint**: 7 bits of the number per byte, with the lowest bits first. The eighth bit says whether another byte follows.

Step by step:

1. 1001 in binary is `1111101001`.
2. The lowest 7 bits are `1101001`. More bits follow, so the marker bit is set: `11101001`, which is `E9`.
3. The remaining bits are `111`. Nothing follows, so the byte is `00000111`, which is `07`.

The trade-off is plain: without the schema, `08 E9 07` tells you almost nothing. JSON explains itself.

## The main options

| Format | What it is | Schema | Typical use |
| --- | --- | --- | --- |
| **MessagePack** | JSON's data model in binary, plus raw bytes and timestamps | Not needed | Caches, real-time messages (SignalR supports it) |
| **CBOR** | Similar to MessagePack, and an internet standard ([RFC 8949](https://www.rfc-editor.org/rfc/rfc8949)) | Not needed | Small devices, passkeys (WebAuthn) |
| **Protobuf** | Google's compact format with numbered fields | Required | gRPC calls between services |
| **Avro** | Stores its schema with the file, and handles schema changes well | Required, embedded in files | Kafka and data pipelines |
| **Parquet** | Column-based storage with strong compression | Embedded | Analytics and data lakes |
| **SQLite** | A whole database in one file | SQL tables | Application files, local storage |

PostgreSQL's `jsonb` type and SQL Server's `json` type rest on the same idea. You write JSON, and the database stores a parsed binary form.

## Rows and columns

CSV and JSONL are **row-based**: everything about one record is stored together. Parquet is **column-based**: all the values of one column are stored together.

```text
Row-based:      1001,Ada,42.50 | 1002,Grace,18.00 | 1003,Alan,7.25

Column-based:   1001,1002,1003 | Ada,Grace,Alan | 42.50,18.00,7.25
```

To add up the totals, a row-based reader has to go through every name as well. A column-based reader goes straight to the last block. Similar values also sit side by side, which makes them compress better.

The reverse is true for "show me everything about order 1002". The row-based reader finds it in one place, and the column-based reader has to visit every block.

So use row-based storage for handling individual records, and column-based storage for analyzing many records at once. SQL Server's columnstore indexes work on the same principle.

## When to switch

Stay with text unless you have a measured reason not to. Being able to open a file and look at it is worth a lot when something breaks at 2 a.m.

Good reasons to move:

- You have measured, and parsing or bandwidth is the real bottleneck.
- You run analytical queries over many gigabytes, where Parquet is the usual answer.
- You are defining calls between services and want generated, strongly typed code, which gRPC with Protobuf provides.
- You store a lot of raw bytes, which text formats have to inflate with Base64.

Try gzip or Brotli compression first. As the [size comparison](09-Comparison.md#file-size-measured) shows, it removes most of the overhead of repeated names, and you can keep your format.

[← Structured Data File Formats](../README.md) | [Next page: Databases →](13-Databases.md)
