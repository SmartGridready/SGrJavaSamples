# AGENTS.md

This file provides guidance to AI agents when working with code in this repository.

## What this repo is

Sample "communicator" applications showing how to use the SmartGridready (SGr) Communication Handler library (`com.smartgridready:sgr-commhandler`) to talk to devices (heat pumps, meters, chargers, ...) through the SGr generic interface. There is no library code here, only runnable examples. The single Gradle module is `SampleCommunicator/`.

## Build and run

Run all Gradle commands from `SampleCommunicator/`. That is where the wrapper lives; the root `settings.gradle` has no wrapper of its own.

```sh
cd SampleCommunicator
./gradlew clean build                      # what CI runs (JDK 11, .github/workflows/on-push.yaml)
./gradlew runBasicSampleCommunicator       # each sample has a run<ClassName> JavaExec task
./gradlew runEnumAndBitmapSampleCommunicator
./gradlew runMqttSampleCommunicator
./gradlew runRestSampleCommunicator
./gradlew runBasicSampleCommunicatorClassic
./gradlew runWagoSmartMeterCommunicator    # needs a real WAGO smart meter; all the others use mocks
```

- The target is Java 11 (`sourceCompatibility`/`targetCompatibility`), so don't use language features newer than 11.
- There is no `src/test` source set. `AsynchronousSampleCommunicatorTest` is a JUnit 5 + Mockito test placed in `src/main/java` on purpose (it is a sample). `./gradlew test` does **not** pick it up, so run it from an IDE JUnit runner. For the same reason JUnit, Mockito and Awaitility are `implementation` dependencies, not `testImplementation`.
- Dependency locking is on for all configurations (`gradle.lockfile`), so the version ranges that `sgr-commhandler` declares (e.g. `sgr-specification`, `sgr-driver-api`) stay pinned until the locks are updated. After changing dependency versions in `build.gradle`, or to pick up newly published versions within a range, run `./gradlew dependencies --write-locks --refresh-dependencies`. Gradle caches the list of versions available for a range for 24h, so without `--refresh-dependencies` you can re-lock stale versions.
- Repositories are resolved in this order: `mavenLocal()`, Maven Central, then the SGr Nexus (`nexus.library.smartgridready.ch`, separate release and snapshot repos). A locally installed commhandler build in `~/.m2` takes precedence.

## Architecture

All samples live in `com.smartgridready.communicator.example` and follow the same lifecycle:

1. **Build a device** with `SGrDeviceBuilder` (the recommended API). Give it an EID, the XML device description, loaded from the classpath via `helper/EidLoader`. Give it a `Properties` object that fills placeholders in the EID, such as `serial_port`. Optionally inject a transport factory. `build()` returns a `GenDeviceApi`.
2. `connect()`, then read and write via `getVal`/`setVal(functionalProfile, dataPoint, ...)`, `getValues()`, `getDeviceInfo()`, and so on. Functional profile and data point names must exist in the EID XML.
3. `disconnect()` in a `finally` block.

`BasicSampleCommunicatorClassic` shows the deprecated pre-builder API (`DeviceDescriptionLoader` + `SGrModbusDevice`) and is kept only for reference.

**Transports are pluggable through factories, and the mocks depend on that.** The samples run without hardware because each one injects a fake factory into the builder:
- Modbus: `.useModbusClientFactory(new MockModbusClientFactory(...))`, which returns `helper/GenDriverAPI4ModbusMock` with canned register values.
- REST: `.useRestServiceClientFactory(...)` with a fake `GenHttpClientFactory` defined inline in `RestSampleCommunicator.java`.
- MQTT: `.useMessagingClientFactory(..., MessagingPlatformType.MQTT5)` with a fake `GenMessagingClientFactory` defined inline in `MqttSampleCommunicator.java`.

If no factory is injected, the commhandler discovers the real drivers at runtime. These are the `runtimeOnly` dependencies `sgr-driver-j2mod` (Modbus), `sgr-driver-apachehttp` (REST) and `sgr-driver-hivemq` (MQTT).

**EID XML files** live in `src/main/resources/`, and each sample references one by file name. The data point names in the Java code must match these files, so when you bump a commhandler version or replace an EID, check the names in both places.

Logging uses SLF4J → Log4j2, configured in `src/main/resources/log4j2.properties`.
