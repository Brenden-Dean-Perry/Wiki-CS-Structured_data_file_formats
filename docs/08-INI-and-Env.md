[← Structured Data File Formats](../README.md) | [Next page: Comparison →](09-Comparison.md)

# INI and .env

These are the two simplest formats here. Both hold a flat set of names and text values, and neither has an official standard.

- [INI](#ini)
- [INI in C#](#ini-in-c)
- [.env](#env)
- [.env in C#](#env-in-c)
- [Never commit secrets](#never-commit-secrets)
- [Pros and cons](#pros-and-cons)

## INI

INI files were the standard way to configure Windows programs in the 1980s and 1990s. The style lives on in `.gitconfig`, `.editorconfig`, `php.ini`, and `systemd` unit files.

```ini
; A comment
[server]
host = localhost
port = 8080

[logging]
level = Information
```

- `[server]` starts a **section**.
- `port = 8080` is a **key** and its value. The value is always text. The program decides whether it is a number.

Because there is no standard, programs disagree about nearly everything else:

| Question | Varies by program |
| --- | --- |
| Which character starts a comment? | `;`, `#`, or both |
| Can a comment follow a value on the same line? | Sometimes. Otherwise it becomes part of the value |
| Are quotes removed? | Sometimes |
| Are names case-sensitive? | Often not |
| What if a key appears twice? | The first wins, the last wins, both are kept, or it is an error |
| Can sections nest? | Not in the basic form |

Read the documentation of the program that will read the file. "It's an INI file" doesn't tell you enough.

## INI in C#

.NET reads INI through its configuration system:

```csharp
// Package: Microsoft.Extensions.Configuration.Ini
using System.Text;
using Microsoft.Extensions.Configuration;

string ini = """
    ; Server settings
    [server]
    host = localhost
    port = 8080 ; not a comment
    name = "My API"
    """;

IConfiguration config = new ConfigurationBuilder()
    .AddIniStream(new MemoryStream(Encoding.UTF8.GetBytes(ini)))   // or AddIniFile("settings.ini")
    .Build();

Console.WriteLine(config["server:host"]);
Console.WriteLine(config["SERVER:HOST"]);
Console.WriteLine(config["server:name"]);
Console.WriteLine(config["server:port"]);

// Output:
// localhost
// localhost
// My API
// 8080 ; not a comment
```

- The section and key are joined with `:`.
- Names are not case-sensitive.
- Quotes around the whole value are removed.
- **A comment after a value isn't recognized.** It became part of the port. Put comments on their own lines.

In .NET, a repeated key throws a `FormatException` when the file is loaded.

## .env

A `.env` file is a list of **environment variables**, which are named text values that the operating system passes to a program when it starts. The file is a convenience for local development. In production, the hosting platform normally sets the variables itself.

```dotenv
# Local development only
ASPNETCORE_ENVIRONMENT=Development
Server__Port=8080
Greeting="Hello, world"
```

The approach was popularized by the [Twelve-Factor App](https://12factor.net/config) guidelines, which recommend keeping configuration that changes between environments out of the code.

Details vary here too. Support for quotes, `export` before the name, values over several lines, and `${OTHER}` references depends on the tool. For example, Docker's `--env-file` option keeps quotation marks as part of the value, while Docker Compose removes them.

## .env in C#

.NET doesn't read `.env` files by itself, but it does read environment variables. A **double underscore** stands for the `:` that separates sections:

```csharp
// Package: Microsoft.Extensions.Configuration.EnvironmentVariables
using Microsoft.Extensions.Configuration;

// Normally the shell, Docker, or your hosting platform sets this.
Environment.SetEnvironmentVariable("Server__Port", "9090");

IConfiguration config = new ConfigurationBuilder()
    .AddInMemoryCollection(new Dictionary<string, string?> { ["Server:Port"] = "8080" })
    .AddEnvironmentVariables()
    .Build();

Console.WriteLine(config["Server:Port"]);

// Output:
// 9090
```

Sources added later override earlier ones, so the environment variable won. ASP.NET Core uses the same order: `appsettings.json` first, then environment variables. That lets you change a setting on a server without editing a file.

To load a `.env` file, use a package such as [DotNetEnv](https://www.nuget.org/packages/DotNetEnv), or let Docker Compose do it.

## Never commit secrets

`.env` files often hold passwords and API keys. Add the file to `.gitignore`, and commit a `.env.example` that has the names but no real values:

```dotenv
Database__Password=
PaymentApi__Key=
```

If a secret does get committed, deleting the file isn't enough, because it stays in the Git history. Replace the secret with a new one.

For .NET projects, the [Secret Manager](https://learn.microsoft.com/aspnet/core/security/app-secrets) (`dotnet user-secrets`) keeps development secrets outside the project folder.

## Pros and cons

| Format | Pros | Cons |
| --- | --- | --- |
| **INI** | Very easy to read and edit. Comments. Found in many existing tools | No standard, types, lists, or real nesting |
| **.env** | Simple. Works with any language. Keeps settings out of the code | Flat and untyped. Details vary by tool. Easy to leak secrets |

For a new settings file with any structure at all, [TOML](05-TOML.md) has the same friendly look and avoids the uncertainty.

[← Structured Data File Formats](../README.md) | [Next page: Comparison →](09-Comparison.md)
