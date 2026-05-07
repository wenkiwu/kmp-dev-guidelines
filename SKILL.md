---
name: kmp-dev-guidelines
description: Kotlin Multiplatform (KMP) coding conventions and best practices, based on JetBrains official documentation. Use when writing, reviewing, or refactoring KMP code — project structure, expect/actual, dependencies, iOS integration, testing, and publishing.
---

# KMP Development Guidelines

Kotlin Multiplatform coding conventions derived from JetBrains official documentation.

## When to use

- Writing or reviewing KMP project code (Gradle config, source sets, expect/actual)
- Structuring a new KMP project or adding platforms to an existing one
- Managing cross-platform dependencies
- Integrating KMP shared modules with iOS (CocoaPods / SwiftPM)
- Writing unit tests for common and platform-specific code
- Publishing KMP libraries or apps

## Project Structure

### Source Set Hierarchy

- `commonMain` — code shared across **all** platforms. Add dependencies here for automatic distribution.
- Intermediate source sets — share code among **similar** platforms (e.g., `nativeMain` for all native targets, `appleMain` for all Apple targets).
- Platform source sets — `androidMain`, `iosMain`, `jvmMain`, etc. for platform-specific implementations.

**Prefer the default hierarchy template** over manual `dependsOn()` configuration. It auto-creates intermediate source sets.

```kotlin
kotlin {
    // Default hierarchy is applied automatically in KGP 1.9.20+
    // Only use manual dependsOn() when you need custom grouping
}
```

### Module Organization

- **Single shared module**: simple starting point; put all shared code in one module.
- **Multiple feature modules**: scalable approach. When targeting iOS, use an **umbrella framework** to combine multiple modules into one XCFramework — iOS frameworks must have a flat structure.
- **Monorepo vs multi-repo**: monorepo is simpler for shared module + apps; multi-repo is better when teams work independently on different artifacts.

## Expect/Actual Pattern

### Declaration Rules

- `expect` declarations go in `commonMain`; `actual` implementations go in platform source sets.
- Supported: functions, properties, classes (Beta), interfaces, enums, annotations.
- Every `expect` **must** have a matching `actual` for each declared target — missing actuals cause compilation errors.

### Prefer Alternatives Over expect/actual Classes

**Interface + factory function** is preferred over expect/actual class:

```kotlin
// Preferred: interface + factory
expect fun getPlatformLogger(): PlatformLogger
interface PlatformLogger { fun log(message: String) }

// Avoid: expect/actual class (unless necessary)
expect class PlatformLogger { fun log(message: String) }
```

**Type alias** for existing platform types:

```kotlin
// commonMain
expect typealias AtomicRef<T>

// iosMain
actual typealias AtomicRef<T> = kotlinx.atomicfu.AtomicRef<T>
```

### Dependency Injection Over expect/actual

When possible, inject platform implementations rather than declaring expect:

```kotlin
// commonMain
class AuthService(private val tokenStorage: TokenStorage)

// androidMain — inject Android impl
val service = AuthService(AndroidTokenStorage())
```

## Dependencies

### Adding Dependencies

- **Common dependencies** → `commonMain`: automatically resolved for all targets.
- **Platform-specific dependencies** → specific source set (e.g., `androidMain` for Android-only libs).
- **Multiplatform libraries** — prefer these in `commonMain` over platform alternatives.

```kotlin
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.9.0")
        }
        androidMain.dependencies {
            implementation("androidx.core:core-ktx:1.12.0")
        }
    }
}
```

### Version Catalog

Centralize all versions in `gradle/libs.versions.toml`:

```toml
[versions]
coroutines = "1.9.0"

[libraries]
kotlinx-coroutines = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-core", version.ref = "coroutines" }
```

## iOS Integration

### Integration Methods

| Method | When to use |
|---|---|
| **Direct integration** | No CocoaPods dependencies in the iOS project |
| **CocoaPods** | iOS project already uses CocoaPods |
| **Swift Package Manager (local)** | Modern project, no CocoaPods |
| **SwiftPM + XCFramework (remote)** | Distributing shared module as a binary |

### Umbrella Framework for Multiple Modules

iOS requires a flat framework structure. When using multiple KMP modules, combine them into a single umbrella framework:

```kotlin
kotlin {
    iosArm64 {
        binaries.framework {
            baseName = "SharedFramework" // umbrella
            // transitiveExport = true to include all dependent modules
        }
    }
}
```

## Testing

- **Common tests**: use `kotlin.test` API in `commonTest`. Do NOT use platform-specific test frameworks (JUnit, XCTest) in common source sets.
- **Platform tests**: use platform frameworks in respective test source sets (`androidUnitTest`, `iosTest`).
- **Only use multiplatform libraries** in common test code — never platform-specific libs.

```kotlin
sourceSets {
    commonTest.dependencies {
        implementation(kotlin("test"))
    }
    androidUnitTest.dependencies {
        implementation(kotlin("test-junit"))
    }
}
```

## Publishing

### Library Publishing

| Platform | Registry |
|---|---|
| Android/JVM | Maven Central or private Maven repo |
| iOS | CocoaPods, SwiftPM, or XCFramework binary |
| JS | npm |
| All | Maven Central (KMP metadata + platform artifacts) |

### Versioning

- Shared module version ≠ app version. Decouple them.
- Use semantic versioning for library modules.
- Local workflow: `publishToMavenLocal` for development; remote workflow: CI publishes to registry.

## Code Style Checklist

When reviewing KMP code, verify:

1. Dependencies are in the **correct source set** (common vs platform-specific)
2. `expect` declarations have matching `actual` for every target
3. Interfaces/factory functions preferred over expect/actual classes
4. Default hierarchy template used instead of manual `dependsOn()`
5. Common test code uses only `kotlin.test` and multiplatform libs
6. iOS integration method matches the project's existing tooling
7. Version catalog used instead of hardcoded version strings
8. Shared module version is independent of app version
