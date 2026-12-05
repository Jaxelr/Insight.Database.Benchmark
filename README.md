# Insight.Database.Benchmarks

[![.NET](https://github.com/Jaxelr/Insight.Database.Benchmark/actions/workflows/ci.yml/badge.svg)](https://github.com/Jaxelr/Insight.Database.Benchmark/actions/workflows/ci.yml)

These are benchmark scenarios for the ORM library [Insight.Database](https://github.com/jonwagner/Insight.Database) under various providers

- [Sql Server benchmarks](benchmarks/Insight.Database.Benchmarks.SqlServer/README.md)
- [Postgres benchmarks](benchmarks/Insight.Database.Benchmarks.Postgres/README.md)
- [MySql benchmarks](benchmarks/Insight.Database.Benchmarks.MySql/README.md)
- [Sqlite benchmarks](benchmarks/Insight.Database.Benchmarks.Sqlite/README.md)

## Transitive dependency security

Central transitive pinning overrides the vulnerable security dependencies selected
by Insight.Database 8.0.6 and its providers:

| Dependency | Override |
| --- | --- |
| Azure.Identity | 1.21.0 |
| Microsoft.Identity.Client | 4.93.0 |
| BouncyCastle.Cryptography | 2.7.0 |
| System.Security.Permissions | 11.0.0 |

System.Security.Permissions 11.0.0 selects System.Windows.Extensions 11.0.0,
which does not depend on System.Drawing.Common for net11.0. This removes the
critical System.Drawing.Common 4.7.0 dependency rather than retaining a vulnerable
version or suppressing audit warnings.

The net11.0 target framework and the providers' existing database client major
versions are retained. These targeted security overrides do not require a database
driver migration. Published benchmark results remain historical measurements.

Validation includes a Release solution build, a NuGet.org audit including
transitive dependencies, and synchronous/asynchronous parameterized Insight queries
against isolated SQL Server, MySQL, PostgreSQL, and in-memory SQLite databases.
These checks do not exercise Azure or Microsoft Entra token acquisition.

## Contributing

Check the [guidelines](.github/CONTRIBUTING.md) for details on how you could contribute.
