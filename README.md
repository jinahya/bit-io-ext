# bit-io-ext

[![Java CI with Maven](https://github.com/jinahya/bit-io-ext/actions/workflows/maven.yml/badge.svg)](https://github.com/jinahya/bit-io-ext/actions/workflows/maven.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=jinahya_bit-io-ext&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=jinahya_bit-io-ext)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.jinahya/bit-io-ext)](https://central.sonatype.com/artifact/io.github.jinahya/bit-io-ext)
[![javadoc](https://javadoc.io/badge2/io.github.jinahya/bit-io-ext/javadoc.svg)](https://javadoc.io/doc/io.github.jinahya/bit-io-ext)

Codecs for standardized wire formats, and other conveniences, on top of [bit-io](https://github.com/jinahya/bit-io).
Requires **Java 17** or later.

- `ExtendedFilterBitReader` / `ExtendedFilterBitWriter`: reader/writer filters with `mapping(...)` helpers.
- Codecs, grouped by the organization that publishes each specification:

  | Package                              | Codecs                                                                        |
  |--------------------------------------|-------------------------------------------------------------------------------|
  | `io.github.jinahya.bit.io.ext.ieee`      | IEEE 754 decimal32/64/128 (DPD)                                               |
  | `io.github.jinahya.bit.io.ext.ietf`      | CBOR integers and simple values, HPACK prefix integers, FLAC Rice, RFC 9562 UUID |
  | `io.github.jinahya.bit.io.ext.itu`       | ASN.1 BER/DER (boolean, integer, length, OID, tag number), Exp-Golomb, JPEG-LS Golomb |
  | `io.github.jinahya.bit.io.ext.microsoft` | Microsoft GUID, SQL Server `hierarchyid`                                      |
  | `io.github.jinahya.bit.io.ext.mongodb`   | BSON Decimal128                                                               |
  | `io.github.jinahya.bit.io.ext.sqlite`    | SQLite varint                                                                 |
  | `io.github.jinahya.bit.io.ext.w3c`       | LEB128 (signed and unsigned)                                                  |

### Upgrading from bit-io 5.x

These codecs were part of bit-io 5.x under `com.github.jinahya.bit.io.miscellaneous.*`. bit-io 6.0 removes them; add
this module and change the imports from `com.github.jinahya.bit.io.miscellaneous.<org>` to
`io.github.jinahya.bit.io.ext.<org>`. Class names and wire formats are unchanged.

The 4.x classes in `io.github.jinahya.bit.io.ext.miscellaneous` (`UuidRfc9562`, `MicrosoftGuid`, `MicrosoftGuidBytes`)
are now in `io.github.jinahya.bit.io.ext.ietf` and `io.github.jinahya.bit.io.ext.microsoft`.

## How to use?

Add this module as a dependency. Check the [central](https://search.maven.org/search?q=g:io.github.jinahya%20a:bit-io-ext) for the current version.

```xml
<dependency>
  <groupId>io.github.jinahya</groupId>
  <artifactId>bit-io-ext</artifactId>
  <version>${bit-io-ext.version}</version>
</dependency>
```

See [bit-io](https://github.com/jinahya/bit-io) for the core reading/writing API, and the
[Specifications](https://github.com/jinahya/bit-io-ext/wiki/Specifications) and
[Recipes](https://github.com/jinahya/bit-io-ext/wiki/Recipes) wiki pages for more information.

## Building

Build with JDK 25 and Maven 3.9+ (or `./mvnw`). The jar targets Java 17; the tests compile with `--release 25`:

```sh
mvn verify                    # unit + integration tests; no access to external sites needed
mvn -Plive-sources verify     # also checks test vectors against the live standards documents
```
