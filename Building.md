# Building

This page is for working on bit-io itself. To *use* the library, see [[Getting Started]].

## Requirements

- **JDK 25.** Main sources compile with `--release 17` (the jar runs on Java 17+), which also checks every reference against the Java 17 API; tests compile with `--release 25`. The enforcer requires JDK 25 to build.
- **Multi-release jar.** `src/main/java22` (the `MemorySegment` adapters) compiles with `--release 22` into `META-INF/versions/22`. The tests compile those sources too, because they run from `target/classes`, where the versioned classes aren't visible. Because the two adapters are public classes with no Java 17 counterpart, `jar --validate` reports them ("contains a new public class not found in base entries") and exits with 1. That is intentional: their API takes `MemorySegment`, which Java 17 doesn't have, and the JVM, build tools, and OSGi don't apply the check. On Java 17–21 the classes are simply absent.
- **Module.** `src/main/java/module-info.java` declares `io.github.jinahya.bit.io`. Surefire runs the unit tests on the module path; Failsafe runs the ITs on the classpath, because JUnit's `@TempDir` would need test-only packages opened.
- **Maven 3.9+** (enforced by the parent POM).

```sh
mvn verify                    # or ./mvnw verify
mvn -Pjapicmp package         # compares the public API with the previous release
```

`verify` runs the unit tests (Surefire) and the integration tests (Failsafe, `*IT`). `WireFormatBaselineTest` pins every codec's bytes to those written by the released 4.2.1.

## Integration tests and live standards documents

The integration tests in the `com.github.jinahya.bit.io.miscellaneous` subpackages check the codecs against vectors from official documents — RFCs (CBOR, HPACK/QPACK, FLAC, UUID), ITU-T recommendations (ASN.1 X.690, H.264/H.265, JPEG-LS T.87) and the WebAssembly spec. The vectors are **checked in** with references to their sources, so the default `verify` needs no network access to those sites.

Two reference suites can't be redistributed with the project: the General Decimal Arithmetic testcases (`dectest.zip`; "All rights reserved") and the BSON Corpus (CC BY-NC-SA). The unit tests cite selected vectors from them, while `DecimalDpdIT` and `BsonDecimal128IT` download and run the **complete** suites — so those two ITs run only with the `live-sources` profile and are reported as skipped otherwise.

To also check the vectors against the live documents, enable the `live-sources` profile:

```sh
mvn -Plive-sources verify
```

This sets the `bit-io.it.live-sources` system property for Failsafe; each IT then downloads its source document and asserts it still contains what the test expects (e.g. that RFC 9562 Appendix A still lists exactly the six UUIDs the test checks in).

## Kotlin compatibility profiles

A profile compiles and runs Kotlin tests (`src/test/kotlin-compat-2.4.20-Beta1`) against the Java API, to catch changes that break Kotlin callers (overload resolution, SAM conversion, nullability):

```sh
mvn -Pkotlin-compat-2.4.20-Beta1 test
```

Run `mvn clean` before switching back to a build without a Kotlin profile; otherwise the compiled Kotlin test classes remain in `target/test-classes` and fail for lack of the Kotlin runtime.

## Continuous integration

| Workflow | Trigger | What it runs |
|----------|---------|--------------|
| **Java CI** (`maven.yml`) — `build` | push, pull request | `mvn verify` on Java 25 |
| **Java CI** (`maven.yml`) — `kotlin-compat` | push, pull request | `mvn -P<profile> test` per Kotlin profile: 2.4.20-Beta1 on Java 25; fails if any `Kotlin*CompatibilityTest` didn't run; uploads `surefire-reports-<profile>` |
| **Live Sources** (`live-sources.yml`) | manual, weekly (Monday 00:00 UTC) | `mvn -Plive-sources verify` on Java 25 |
