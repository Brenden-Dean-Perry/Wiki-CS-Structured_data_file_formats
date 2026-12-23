[← Structured Data File Formats](../README.md) | [Next page: CSV and TSV →](07-CSV-and-TSV.md)

# XML

**XML** (Extensible Markup Language) describes data with named tags. It became a W3C standard in 1998, as a simpler descendant of SGML, the family that HTML also grew out of. JSON has replaced it in most new web APIs, but it is still everywhere: Office files (`.docx` and `.xlsx` are zipped XML), `.csproj` files, SVG images, RSS feeds, SOAP services, and electronic invoices.

| | |
| --- | --- |
| **File extension** | `.xml`, plus many specific ones such as `.svg` and `.csproj` |
| **Media type** | `application/xml` |
| **Comments** | Yes, with `<!-- -->` |
| **Best at** | Documents with mixed text and markup, and strict contracts between organizations |
| **Weakest at** | Compact data exchange, and quick hand editing |

- [Syntax](#syntax)
- [Elements or attributes?](#elements-or-attributes)
- [Namespaces](#namespaces)
- [XML in C#](#xml-in-c)
- [Validating with XSD](#validating-with-xsd)
- [Pros and cons](#pros-and-cons)

## Syntax

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- One order -->
<order id="1001">
  <customer>Ada Lovelace</customer>
  <note>Wrap &amp; send, please</note>
  <gift />
</order>
```

| Piece | Name |
| --- | --- |
| `<?xml ... ?>` | The **declaration**. Optional, but if present it must be the very first thing in the file |
| `<customer>...</customer>` | An **element**: an opening tag, content, and a closing tag |
| `id="1001"` | An **attribute**: a name and value inside a tag |
| `<gift />` | An **empty element**, the same as `<gift></gift>` |
| `&amp;` | An **entity reference**, a code that stands for a character |

The rules are strict:

- There is exactly one outermost element, called the **root**.
- Every opening tag needs a closing tag, and they must nest properly.
- Names are case-sensitive.
- Attribute values always have quotes.

In text, `<` must be written `&lt;` and `&` must be written `&amp;`. For a long passage full of these, wrap it in a **CDATA section**, whose contents are read as plain text:

```xml
<script><![CDATA[ if (a < b && b < c) { run(); } ]]></script>
```

## Elements or attributes?

Both of these are fine:

```xml
<item sku="BOOK-1" qty="2" />
```

```xml
<item>
  <sku>BOOK-1</sku>
  <qty>2</qty>
</item>
```

| Use an attribute for | Use an element for |
| --- | --- |
| Short, simple values | Long text |
| IDs and details *about* the element | The main content |
| Something that appears at most once | Something that can repeat or have its own structure |

An attribute can't repeat or contain anything nested. If a value might grow into something bigger, make it an element from the start.

XML can also do something the other formats can't do naturally: mix text and tags. This is called **mixed content**, and it is why XML suits documents:

```xml
<p>Orders ship in <b>two</b> days.</p>
```

## Namespaces

When XML from different sources is combined, names can clash. A `<title>` could be a book title or a job title. A **namespace** is a unique label that tells them apart. It works like a surname: two people called Ada are easy to tell apart as Ada Lovelace and Ada Yonath.

```xml
<catalog xmlns="urn:example:books" xmlns:hr="urn:example:staff">
  <title>Notes on the Engine</title>
  <hr:title>Senior Editor</hr:title>
</catalog>
```

- `xmlns="..."` sets the **default namespace**, which applies to every element without a prefix.
- `xmlns:hr="..."` connects the prefix `hr` to another namespace.
- Namespaces are often written as web addresses, but nothing is downloaded. They are only names.

The default namespace causes one of the most common XML bugs: a search that finds nothing, with no error. See the next section.

## XML in C#

### Query with LINQ to XML

`XDocument` loads the whole document into memory. It is the easiest option for small and medium files:

```csharp
using System.Xml.Linq;

XDocument doc = XDocument.Parse("""
    <order id="1001">
      <customer>Ada Lovelace</customer>
      <item sku="BOOK-1" qty="2" />
      <item sku="PEN-7" qty="5" />
    </order>
    """);

XElement order = doc.Root!;
Console.WriteLine($"{(int)order.Attribute("id")!}: {(string)order.Element("customer")!}");

foreach (XElement item in order.Elements("item"))
    Console.WriteLine($"{(string)item.Attribute("sku")!} x {(int)item.Attribute("qty")!}");

// A missing element gives null when you cast to a nullable type.
Console.WriteLine((decimal?)order.Element("discount") is null);

// Output:
// 1001: Ada Lovelace
// BOOK-1 x 2
// PEN-7 x 5
// True
```

The casts, such as `(int)`, convert the text using XML's own fixed formats, not the computer's regional settings.

### Remember the namespace

```csharp
using System.Xml.Linq;

XDocument doc = XDocument.Parse("""
    <catalog xmlns="urn:example:books"><title>Notes</title></catalog>
    """);

Console.WriteLine(doc.Root!.Elements("title").Count());

XNamespace books = "urn:example:books";
Console.WriteLine(doc.Root!.Elements(books + "title").Count());

// Output:
// 0
// 1
```

The full name of the element is the namespace *and* `title`. Asking for `title` alone means "the `title` that is in no namespace", and there isn't one.

### Create XML

Build it from objects rather than by joining strings. Special characters are then escaped for you:

```csharp
using System.Xml.Linq;

var order = new XElement("order",
    new XAttribute("id", 1001),
    new XElement("customer", "Smith & Sons <Ltd>"));

Console.WriteLine(order);

// Output:
// <order id="1001">
//   <customer>Smith &amp; Sons &lt;Ltd&gt;</customer>
// </order>
```

### Stream a large file

`XmlReader` moves forward through the file one piece at a time. Combining it with `XNode.ReadFrom` keeps memory use low, while still giving you a convenient `XElement` for each record:

```csharp
using System.Xml;
using System.Xml.Linq;

string xml = """<orders><order id="1" total="42.50"/><order id="2" total="18.00"/></orders>""";

decimal sum = 0;
using XmlReader reader = XmlReader.Create(new StringReader(xml));   // or a file path
reader.MoveToContent();
reader.Read();
while (!reader.EOF)
{
    if (reader.NodeType == XmlNodeType.Element && reader.Name == "order")
    {
        // ReadFrom also moves the reader past the element, so don't call Read() here.
        var order = (XElement)XNode.ReadFrom(reader);
        sum += (decimal)order.Attribute("total")!;
    }
    else
    {
        reader.Read();
    }
}
Console.WriteLine(sum);

// Output:
// 60.50
```

## Validating with XSD

An **XSD** (XML Schema Definition) states which elements are allowed, in what order, how many times, and with what types. It is stricter and older than JSON Schema, and .NET supports it directly:

```csharp
using System.Xml;
using System.Xml.Linq;
using System.Xml.Schema;

string xsd = """
    <xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
      <xs:element name="order">
        <xs:complexType>
          <xs:sequence>
            <xs:element name="customer" type="xs:string" />
            <xs:element name="qty" type="xs:positiveInteger" />
          </xs:sequence>
        </xs:complexType>
      </xs:element>
    </xs:schema>
    """;

var schemas = new XmlSchemaSet();
schemas.Add("", XmlReader.Create(new StringReader(xsd)));

var doc = XDocument.Parse("<order><customer>Ada</customer><qty>0</qty></order>");
doc.Validate(schemas, (_, e) => Console.WriteLine($"{e.Severity}: {e.Message}"));

// Output:
// Error: The 'qty' element is invalid - The value '0' is invalid according to its datatype 'http://www.w3.org/2001/XMLSchema:positiveInteger' - Value '0' was either too large or too small for PositiveInteger.
```

This is a large part of why banks, governments, and healthcare systems still use XML. Two organizations can agree on a schema, and either side can prove whether a message follows it.

## Pros and cons

| Pros | Cons |
| --- | --- |
| Very strong validation with XSD | Verbose, because names appear twice |
| Mixes text and markup naturally | No built-in numbers or lists without a schema |
| Namespaces let vocabularies combine safely | Namespaces confuse people and cause silent empty results |
| Mature tools for searching (XPath) and transforming (XSLT) | Doesn't map neatly to objects (attribute or element?) |
| Comments, and built-in support in .NET and both databases | [DTDs and external entities](11-Security.md#xml-entities) are a security risk |

[← Structured Data File Formats](../README.md) | [Next page: CSV and TSV →](07-CSV-and-TSV.md)
