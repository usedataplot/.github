<p>
<a href="https://github.com/usedataplot?tab=repositories">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/hero-dark.svg">
    <img alt="DataPlot: see what people do in your product" src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/hero-light.svg" width="100%">
  </picture>
</a>
</p>

**Product analytics for developers.** Send events from your website, app or server, and see what people do. Privacy rules are built into every SDK.

```ts
import { initialize, track } from '@usedataplot/web'

initialize({ apiKey: 'dp_…', host: 'https://…', pageViews: true })

track('checkout_completed', { total: 49 })
```

### Pick your SDK

| For | Install |
|:--|:--|
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/web.svg" width="16" alt="">&nbsp; [**Web**](https://github.com/usedataplot/dataplot-web)<br>Websites and web apps, with any framework | `npm install @usedataplot/web` |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/server.svg" width="16" alt="">&nbsp; [**Server**](https://github.com/usedataplot/dataplot-server)<br>Node.js and Bun | `npm install @usedataplot/server` |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/react-native.svg" width="16" alt="">&nbsp; [**React Native**](https://github.com/usedataplot/dataplot-react-native)<br>Expo too, with no native code | `npm install @usedataplot/react-native` |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/swift.svg" width="16" alt="">&nbsp; [**Swift**](https://github.com/usedataplot/dataplot-swift)<br>iPhone, iPad, Mac, TV, Watch and Vision | `github.com/usedataplot/dataplot-swift` |
| <img src="https://raw.githubusercontent.com/usedataplot/.github/main/profile/assets/android.svg" width="16" alt="">&nbsp; [**Kotlin**](https://github.com/usedataplot/dataplot-kotlin)<br>Android, with Compose or views | `io.github.usedataplot:dataplot-android` |

### What they all do

- **Ask before they collect.** On websites and in apps, they check what your project allows before they read or store anything. On a server, consent is yours to check.
- **Count once.** Failed requests are retried, and no event is counted twice.
- **Stay out of the way.** Nothing they do throws an error into your app.
- **Stay open.** Every SDK is MIT licensed.

> [!NOTE]
> **Early days.** DataPlot is in development and not open to everybody yet. The SDKs are public so you can read them, try them and [tell us what is missing](https://github.com/usedataplot/dataplot-web/issues/new/choose).
