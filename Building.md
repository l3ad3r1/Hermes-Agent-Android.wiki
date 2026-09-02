# Building

## Toolchain

| Component | Version / value |
|---|---|
| Gradle / AGP / Kotlin / KSP | 9.6.1 / 9.1.1 / 2.2.10 / 2.3.5 |
| JDK | 21 — JetBrains Runtime (`JAVA_HOME=<Android Studio>/jbr`) |
| `ANDROID_HOME` | your Android SDK path |
| minSdk / targetSdk | 29 / 36 |

AGP 9 has **built-in Kotlin support** — do **not** apply the `kotlin-android`
plugin. Configure Kotlin through the top-level `kotlin { }` block, not
`android { kotlinOptions }`.

## First checkout

```bash
git submodule update --init      # pins app/src/main/cpp/llama.cpp
```

`agent-core` is consumed by path (`settings.gradle.kts` `projectDir`) and must be
checked out as a sibling directory; `agent-core.ref` records the exact commit
each app build expects.

## Debug

```bash
./gradlew :app:compileDebugKotlin     # fast type-check
./gradlew :app:testDebugUnitTest      # Robolectric unit tests
./gradlew :app:assembleDebug          # ~90 MB APK — compiles the native libs
./gradlew :app:installDebug
```

The debug `applicationId` is `com.hermes.agent.debug`, so it installs alongside a
release build.

## Release

```bash
./gradlew :app:assembleRelease        # → app/build/outputs/apk/release/app-release.apk
```

Signing reads `hermes.signing.*` from the gitignored `hermes.local.properties`
(`storeFile`, `storePassword`, `keyAlias`, `keyPassword`). The keystore
(`hermes-release.jks`) is never committed and must not be moved or regenerated —
the signer SHA-256 begins `99255c31`. Never build a release with
`-PSAGE_SKIP_NATIVE_BUILD=true`.

`versionCode` / `versionName` and the OTA `updateRepo` live in `gradle.properties`
(`hermes.*`), not in the build file.

## CI signing

The release workflow signs only when `RELEASE_KEYSTORE_BASE64`,
`RELEASE_KEYSTORE_PASSWORD`, `RELEASE_KEY_ALIAS` and `RELEASE_KEY_PASSWORD` are
set as repo secrets; without them it fails loudly rather than shipping an
unsigned APK. Until then, releases are built and published by hand.

## KSP cache corruption

If a build dies with `StreamCorruptedException: invalid stream header`, clear the
KSP/Hilt caches:

```bash
rm -rf app/build/kspCaches app/build/generated/ksp app/build/generated/hilt \
       app/build/intermediates/incremental
```
