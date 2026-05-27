> **Package** [`SwiftBindings.Apple.AppIntents`](https://www.nuget.org/packages/SwiftBindings.Apple.AppIntents) · **Version** `26.2.3`
> _Auto-published from [`apple-frameworks/AppIntents/APPINTENTS-GUIDE.md`](https://github.com/justinwojo/swift-dotnet-packages/blob/main/apple-frameworks/AppIntents/APPINTENTS-GUIDE.md)._

---

# AppIntents for .NET — Usage Guide

`SwiftBindings.Apple.AppIntents` exposes Apple's [AppIntents](https://developer.apple.com/documentation/appintents) framework — the API behind Siri, Shortcuts, Spotlight, and other system experiences — to C# through .NET 10's native Swift interop. These are direct Swift calls, not Objective-C proxy wrappers.

This guide is deliberately honest about scope. AppIntents is built almost entirely around Swift **protocol conformances** and **compiler macros** (`@Parameter`, `AppIntent.perform()`, `@AssistantIntent`, etc.). Those are the parts the system actually *discovers and runs* — and they are the parts that do **not** project to a usable form in C#. What the binding gives you is the framework's large surface of supporting **value types, builders, descriptions, resolvers, and runtime managers**. Read [Known limitations](#known-limitations) before you plan around this package.

## Contents

- [Requirements & install](#requirements--install)
- [Naming conventions](#naming-conventions)
- [Quick start](#quick-start)
- [What you can build](#what-you-can-build)
- [Display representations](#display-representations)
- [System intents (OpenURLIntent)](#system-intents-openurlintent)
- [Runtime managers](#runtime-managers)
- [Enums you'll touch](#enums-youll-touch)
- [Known limitations](#known-limitations)
- [Memory & threading](#memory--threading)
- [Reference links](#reference-links)

## Requirements & install

- .NET 10.0+
- iOS 26.2+, macOS 26.2+, Mac Catalyst 26.2+, tvOS 26.2+
- macOS host for development

```
dotnet add package SwiftBindings.Apple.AppIntents
```

```csharp
using AppIntents;
```

> There is no test app co-located with this package. Unlike most bindings in this repo, the AppIntents surface has not been exercised end to end on device/simulator — the central authoring path is not reachable from C# (see [Known limitations](#known-limitations)), so treat the runtime behavior of these types as unverified.

## Naming conventions

The generator applies the same consistent transforms it uses across all the bindings:

| Swift | C# | Rule |
|---|---|---|
| `func donate(...) async` | `DonateAsync(...)` | `async` methods gain an `Async` suffix and return `Task`/`Task<T>` |
| `obj.url` | `obj.Url` | properties are PascalCase |
| nested Swift `enum`/`struct` type named like a property (e.g. `Image`) | `ImageType` | nested types that would collide with a member get a `Type` suffix |
| `static var shared` | `static … Shared { get; }` | Swift type-level singletons become static C# properties |
| `protocol AppIntent` | `interface IAppIntent<TSelf>` | Swift protocols project to C# interfaces with an `I` prefix; self-requirements become a `<TSelf>` type parameter |

Most concrete value types (`DisplayRepresentation`, `IntentDialog`, `IntentDescription`, `TypeDisplayRepresentation`) expose a single `(string value)` constructor mirroring Swift's `ExpressibleByStringLiteral` conformance.

## Quick start

The one thing that reliably works is constructing the framework's value types. Here is a real, compiling example that builds a display representation and a system open-URL intent:

```csharp
using AppIntents;
using Foundation;

// A display representation — the title/icon the system shows for an entity or intent.
using var display = new DisplayRepresentation("My Document");

// A built-in system intent that opens a URL.
using var open = new OpenURLIntent(new NSUrl("https://example.com"));
NSUrl target = open.Url;   // round-trips the URL back out
```

Both types are `IDisposable` Swift struct wrappers — see [Memory & threading](#memory--threading).

## What you can build

The binding emits the AppIntents *supporting* types as concrete, constructible C# classes. The genuinely useful, self-contained ones:

| Type | Constructor | Role |
|---|---|---|
| `DisplayRepresentation` | `new DisplayRepresentation(string)` | title/icon metadata; exposes `Image` (`DisplayRepresentation.ImageType?`) |
| `TypeDisplayRepresentation` | `new TypeDisplayRepresentation(string)` | type-level display name |
| `IntentDescription` | `new IntentDescription(string)` | localized intent description |
| `IntentDialog` | `new IntentDialog(string)` | spoken/displayed dialog string |
| `OpenURLIntent` | `new OpenURLIntent(NSUrl)` / `new OpenURLIntent()` | system "open URL" intent; `Url` property |
| `IntentCurrencyAmount` | `new IntentCurrencyAmount(NSDecimalNumber amount, string currencyCode)` | currency value |
| `IntentPerson` | several overloads (identifier/name/handle/aliases) | a person reference |
| `IntentModes` | `new IntentModes(nint rawValue)` | option-set of supported intent modes |

There is also a deep catalog of generic builder/value types — parameter summaries (`IntentParameterSummary<TIntent>`, `ParameterSummaryWhenCondition<…>`, `ParameterSummaryCaseCondition<…>`), resolvers (`IntResolver`, `DoubleResolver`, `URLFromStringResolver`, `BoolFromStringResolver`, …), query helpers (`EntityQuerySort<TEntity>`, `EntityQueryProperties<…>`), URL representations (`IntentURLRepresentation<TIntent>`, `EntityURLRepresentation<TEntity>`), and the AssistantSchema family (`AssistantSchema`, `AssistantSchema.IntentSchema`, `.EntitySchema`, `.EnumSchema`). These exist primarily as building blocks for an `AppIntent` you would author in Swift — they are emitted, but on their own they don't let you register a runnable intent (see [Known limitations](#known-limitations)).

## Display representations

`DisplayRepresentation` and `TypeDisplayRepresentation` are the most broadly useful types — they model the title/icon the system shows.

```csharp
using var rep = new DisplayRepresentation("Invoice #42");

// Optional image (nullable nested type)
DisplayRepresentation.ImageType? icon = rep.Image;

using var typeRep = new TypeDisplayRepresentation("Invoice");
```

`DisplayRepresentation` implements value equality (`Equals`, `==`/`!=`, `GetHashCode`).

## System intents (OpenURLIntent)

`OpenURLIntent` is one of the few *built-in* intents that the binding surfaces as a concrete, constructible type (most intents are app-authored Swift types — see limitations).

```csharp
using AppIntents;
using Foundation;

using var intent = new OpenURLIntent(new NSUrl("https://apple.com"));
NSUrl url = intent.Url;

// Static URL representation describing the intent itself
var rep = OpenURLIntent.UrlRepresentation;
```

## Runtime managers

The framework's singletons project as static `Shared` accessors. These are the runtime entry points for donation, dependency injection, and relevance:

| Manager | Accessor |
|---|---|
| `AppDependencyManager` | `AppDependencyManager.Shared` |
| `IntentDonationManager` | `IntentDonationManager.Shared` |
| `RelevantIntentManager` | `RelevantIntentManager.Shared` |

```csharp
var deps = AppDependencyManager.Shared;
var donations = IntentDonationManager.Shared;
var relevant = RelevantIntentManager.Shared;
```

> These managers are designed to register/donate intents and entities authored in Swift. Their generic, intent-typed methods require an `AppIntent` conformance that C# cannot supply, so in practice you can fetch the singleton but have little you can usefully *do* with it from C# alone.

## Enums you'll touch

Plain Swift `enum`s project to ordinary C# enums:

| Enum | Cases |
|---|---|
| `IntentAuthenticationPolicy` | `AlwaysAllowed`, `RequiresAuthentication`, `RequiresLocalDeviceAuthentication` |
| `InputConnectionBehavior` | `Default`, `Never`, `ConnectToPreviousIntentResult` |
| `ShortcutTileColor` | `Red`, `Orange`, `Tangerine`, `Yellow`, `Lime`, `Teal`, `LightBlue`, `Blue`, `Navy`, `Grape`, … |
| `AppShortcutPhraseToken` | phrase-builder tokens |

```csharp
var policy = IntentAuthenticationPolicy.RequiresAuthentication;
var color  = ShortcutTileColor.Blue;
```

## Known limitations

**Authoring a runnable App Intent is not reachable from C#.** This is the headline constraint, and it is structural, not a missing binding:

- **No `perform()`.** The core of every AppIntent is its `func perform() async throws -> some IntentResult`. The `IAppIntent<TSelf>` interface the binding emits has **no `perform` member** — it only carries `static virtual` metadata members (`SupportedModes`, `AuthenticationPolicy`, `IsDiscoverable`, `Description`, `OpenAppWhenRun`), each of which throws `NotSupportedException` when accessed through the interface ("Static protocol members must be accessed on concrete types, not through the protocol interface"). There is no projected hook for the system to call your C# code.
- **Conformances are Swift-compiler-synthesized.** AppIntent discovery, `@Parameter` metadata, `AppEntity`/`AppEnum` conformances, and the Shortcuts/Siri registration all depend on conformance witnesses and macro-expanded metadata that the Swift compiler generates from your `struct`/`enum` declarations. C# can implement the marker interface names, but cannot supply working conformance witnesses for types the Swift compiler never saw. (This is the same class of limitation documented for ActivityKit in this repo.)
- **No test app, no validation.** Because the authoring path isn't reachable, there is no co-located test app exercising these bindings. The value types (above) are constructible, but their runtime integration with the system has not been validated here.

**What this means in practice:** use this package as a C# *interop helper* for AppIntents value types (display/dialog/description strings, `OpenURLIntent`, currency/person values) when working alongside a Swift target that owns the actual intent definitions. It is **not** a path to defining and registering Siri/Shortcuts actions purely in C#. For that, author the intents in a Swift app/extension target.

> This package is currently published, but consider it orientation-grade. If your goal is C#-defined Shortcuts, that requires a Swift source-generator path that does not exist today.

## Memory & threading

Generated types implement `ISwiftObject` / `IDisposable`. Nearly every type here wraps a Swift struct (`ISwiftStruct`); for short-lived locals the finalizer cleans up, but `using var` is the recommended pattern for deterministic cleanup — `Dispose` is safe on every generated type and double-Dispose is a no-op.

```csharp
using var rep = new DisplayRepresentation("Title");
using var dialog = new IntentDialog("Done.");
```

The static `Shared` managers are process singletons; do not dispose them.

## Reference links

- [Apple — App Intents](https://developer.apple.com/documentation/appintents) — upstream documentation
- [Apple — Implementing app intents](https://developer.apple.com/documentation/appintents/app-intents)
- [WWDC — Dive into App Intents](https://developer.apple.com/videos/play/wwdc2022/10032/)
