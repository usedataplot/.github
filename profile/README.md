<p>
<a href="https://github.com/usedataplot?tab=repositories">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/hero-dark.svg">
    <img alt="DataPlot: see what people do in your product" src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/hero-light.svg" width="100%">
  </picture>
</a>
</p>

**Product analytics for developers.** Send events from your website, app, game or server, and see what people do in your product. Every SDK is open source, with privacy rules built in.

```ts
import { initialize, track } from '@usedataplot/web'

initialize({ apiKey: 'dp_…', host: 'https://…', pageViews: true })

track('checkout_completed', { total: 49 })
```

## SDKs

### Websites and apps

| SDK | Works with | Install from |
|:--|:--|:--|
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/web.svg" width="16" alt="">&nbsp;&nbsp;[**Web**](https://github.com/usedataplot/dataplot-web) | Websites and web apps, with any framework | [npm](https://www.npmjs.com/package/@usedataplot/web) |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/react-native.svg" width="16" alt="">&nbsp;&nbsp;[**React Native**](https://github.com/usedataplot/dataplot-react-native) | iOS and Android, Expo too | [npm](https://www.npmjs.com/package/@usedataplot/react-native) |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/swift.svg" width="16" alt="">&nbsp;&nbsp;[**Swift**](https://github.com/usedataplot/dataplot-swift) | iPhone, iPad, Mac, Apple TV, Watch and Vision | [Swift Package Manager](https://github.com/usedataplot/dataplot-swift#install) |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/android.svg" width="16" alt="">&nbsp;&nbsp;[**Kotlin**](https://github.com/usedataplot/dataplot-kotlin) | Android, with Compose or views | [Maven Central](https://central.sonatype.com/artifact/io.github.usedataplot/dataplot-android) |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/flutter.svg" width="16" alt="">&nbsp;&nbsp;[**Flutter**](https://github.com/usedataplot/dataplot-flutter) | iOS, Android, web and desktop | [GitHub](https://github.com/usedataplot/dataplot-flutter#install) |

### Servers

| SDK | Works with | Install from |
|:--|:--|:--|
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/server.svg" width="16" alt="">&nbsp;&nbsp;[**Node.js**](https://github.com/usedataplot/dataplot-server) | Node.js and Bun | [npm](https://www.npmjs.com/package/@usedataplot/server) |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/python.svg" width="16" alt="">&nbsp;&nbsp;[**Python**](https://github.com/usedataplot/dataplot-python) | Django, FastAPI, Flask and any other Python | [GitHub](https://github.com/usedataplot/dataplot-python#install) |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/go.svg" width="16" alt="">&nbsp;&nbsp;[**Go**](https://github.com/usedataplot/dataplot-go) | Go 1.22 or later, with no dependencies | [Go modules](https://pkg.go.dev/github.com/usedataplot/dataplot-go) |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/php.svg" width="16" alt="">&nbsp;&nbsp;[**PHP**](https://github.com/usedataplot/dataplot-php) | Laravel, Symfony, WordPress and any other PHP | [Composer](https://github.com/usedataplot/dataplot-php#install) |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/ruby.svg" width="16" alt="">&nbsp;&nbsp;[**Ruby**](https://github.com/usedataplot/dataplot-ruby) | Rails and any other Ruby | [Bundler](https://github.com/usedataplot/dataplot-ruby#install) |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/java.svg" width="16" alt="">&nbsp;&nbsp;[**Java**](https://github.com/usedataplot/dataplot-java) | Spring and anything else on the JVM | [JitPack](https://jitpack.io/#usedataplot/dataplot-java) |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/dotnet.svg" width="16" alt="">&nbsp;&nbsp;[**.NET**](https://github.com/usedataplot/dataplot-dotnet) | ASP.NET Core and any other .NET, in C# or F# | [GitHub](https://github.com/usedataplot/dataplot-dotnet#install) |

### Games

| SDK | Works with | Install from |
|:--|:--|:--|
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/unity.svg" width="16" alt="">&nbsp;&nbsp;[**Unity**](https://github.com/usedataplot/dataplot-unity) | Unity 2021.3 or later · **Preview** | [Package Manager](https://github.com/usedataplot/dataplot-unity#install) |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/unreal.svg" width="16" alt="">&nbsp;&nbsp;[**Unreal Engine**](https://github.com/usedataplot/dataplot-unreal) | Unreal Engine 5, C++ and Blueprints · **Preview** | [GitHub](https://github.com/usedataplot/dataplot-unreal#install) |

The previews are tested outside the engines, and not yet inside them.

## What to expect from all of them

- **Privacy comes first.** On websites, in apps and in games, they check what your project may collect before they read or store anything, and wait for consent where it is needed. On a server, consent is yours to check.
- **Every event counts once.** Failed requests are retried, and no event is counted twice.
- **Your product comes first.** Events are sent in batches, out of the way of your code, and nothing throws an error into it.
- **They behave the same.** Every SDK has to pass the same test cases, in every language.

## Status

DataPlot is in development, and not open to everybody yet. The SDKs are public so you can read them and try them. Until 1.0, a new minor version may change an API: each changelog says what to do then.

## Take part

Found a bug, or missing something? Open an issue in the repository of the SDK it is about. Pull requests are welcome, and each repository has a guide for contributors. Please report vulnerabilities privately, under **Security** in the repository.

Every SDK has the [MIT license](https://github.com/usedataplot/dataplot-web/blob/main/LICENSE).
