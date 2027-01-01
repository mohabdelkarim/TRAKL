<p align="center">
  <img src="./assets/banner.png" width="880" alt="TRAKL banner: Everything. Tracked. Life Control Dashboard" />
</p>

<div align="center">
  <p>
    Habits, money, sleep, tasks, goals, fitness, mood, water, meditation, and more,<br />
    in one app. There is no account, and your entries stay on your device.<br />
    <small>In the web preview, finance data is encrypted with WebCrypto, but the key is kept in localStorage. PostHog recording can start only when the preview runs inside an iframe that passes it a PostHog key.</small>
  </p>

  <p>
    <a href="https://apps.apple.com/gr/app/trakl/id6800000662">
      <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" alt="Download on the App Store" height="40" />
    </a>
    &nbsp;&nbsp;
    <a href="https://play.google.com/store/apps/details?id=trakl.app">
      <img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Get it on Google Play" height="40" />
    </a>
  </p>

  <p>
    <a href="https://apps.apple.com/gr/app/trakl/id6800000662">App Store</a>
    ·
    <a href="https://play.google.com/store/apps/details?id=trakl.app">Google Play</a>
    ·
    Free · 20 languages · Local first
  </p>
</div>

<hr />

## Why TRAKL

I wanted one app for the things I would otherwise track in several, without an account or a server.

* **One dashboard** for habits, money, sleep, tasks and goals
* **Local first**: tracker entries stay on your phone
* **No signup**: open the app and start logging
* **Charts and reviews**: Life Score, streaks, weekly review and spending charts
* **Custom trackers** when the built-in ones are not enough

> [!TIP]
> Free on [App Store](https://apps.apple.com/gr/app/trakl/id6800000662) and [Google Play](https://play.google.com/store/apps/details?id=trakl.app). Available in **20 languages**, with RTL support (native builds reload after language change; Expo Go needs a manual restart).

Crash reporting via Sentry is optional and opt-in (ADR-007). `@sentry/react-native` is not shipped unless you add it and set `SENTRY_DSN`.

<hr />

## See it in action

<table>
  <tr>
    <td align="center" width="25%">
      <img src="./assets/image/ios_image_1.jpeg" width="160" alt="Home Life Score" />
      <br /><sub>Home</sub>
    </td>
    <td align="center" width="25%">
      <img src="./assets/image/ios_image_2.jpeg" width="160" alt="All trackers" />
      <br /><sub>Trackers</sub>
    </td>
    <td align="center" width="25%">
      <img src="./assets/image/ios_image_3.jpeg" width="160" alt="Life Score analytics" />
      <br /><sub>Analytics</sub>
    </td>
    <td align="center" width="25%">
      <img src="./assets/image/ios_image_4.jpeg" width="160" alt="Finance tracker" />
      <br /><sub>Finance</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img src="./assets/image/ios_image_5.jpeg" width="160" alt="Tasks" />
      <br /><sub>Tasks</sub>
    </td>
    <td align="center" width="25%">
      <img src="./assets/image/ios_image_6.jpeg" width="160" alt="Weekly review" />
      <br /><sub>Weekly review</sub>
    </td>
    <td align="center" width="25%">
      <img src="./assets/image/ios_image_7.jpeg" width="160" alt="Sleep tracker" />
      <br /><sub>Sleep</sub>
    </td>
    <td align="center" width="25%">
      <img src="./assets/image/ios_image_8.jpeg" width="160" alt="Meditation tracker" />
      <br /><sub>Meditation</sub>
    </td>
  </tr>
</table>

<hr />

## Quick tour

Browse the [screen gallery](#see-it-in-action). Start with Home and Trackers. To explore locally after setup, use `npm run web` and enter sample data.

## What you can track

| Tracker | What you get |
| --- | --- |
| **Home & Life Score** | One daily score from your habits, tasks, sleep, goals and budget |
| **Finance** | Income, expenses, budget ring, category charts |
| **Habits** | Streaks, check-ins, consistency over time |
| **Tasks** | List + kanban, due dates, priorities, labels |
| **Goals** | Deadlines, milestones, progress |
| **Planner** | Events for the week |
| **Sleep** | Bedtime, wake time, 7 night trends |
| **Fitness** | Workout log |
| **Mood** | Mood check-ins |
| **Water** | Daily water intake |
| **Weight** | Weight over time |
| **Meditation** | Sessions, streaks, weekly minutes |
| **Custom** | Trackers you define yourself |

There are also local reminders, achievements, a weekly review and CSV/JSON export.

<hr />

## Privacy

Your entries are stored on your device. TRAKL has no server for them.

* **On device storage** with Zustand + AsyncStorage
* **Encrypted finances** via `expo-secure-store` (iOS Keychain / Android Keystore)
* **No account required** to use the core trackers
* **No advertising SDKs** in the app or the open source tree
* **Local backup**: you export and import the file yourself; the app does not upload it

See [SECURITY.md](./SECURITY.md) for disclosure policy and fork configuration.

<hr />

## Download

<p align="center">
  <a href="https://apps.apple.com/gr/app/trakl/id6800000662">
    <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" alt="Download on the App Store" height="40" />
  </a>
  &nbsp;&nbsp;
  <a href="https://play.google.com/store/apps/details?id=trakl.app">
    <img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Get it on Google Play" height="40" />
  </a>
</p>

<p align="center">
  <a href="https://apps.apple.com/gr/app/trakl/id6800000662"><strong>Download for iPhone</strong></a>
  &nbsp;·&nbsp;
  <a href="https://play.google.com/store/apps/details?id=trakl.app"><strong>Download for Android</strong></a>
</p>

<hr />

## For developers

TRAKL is open source (Expo / React Native). Contributions welcome.

| Layer | Choice |
| --- | --- |
| Framework | Expo SDK 58, React Native 0.88, React 19 |
| Language | TypeScript (strict) |
| Navigation | Expo Router |
| State | Zustand + versioned migrations |
| Secure storage | `expo-secure-store` for financial data |
| Styling | Uniwind / Tailwind (NativeWind) |
| i18n | i18next (20 languages, RTL) |
| Tests | Jest + Maestro smoke tests |

```text
app/                    Expo Router screens
components/             Presentation UI
src/
  domain/               Tracker definitions (no I/O)
  application/          Store, stats, backup, achievements
  infrastructure/       i18n, notifications, secure storage
  shared/               Theme, fonts, formatting
assets/                 Logo, splash, store creatives
__tests__/              Jest suite
```

### Quick start

```bash
npm ci
npm start          # Expo Go by default
npm run android
npm run ios
npm run web
```

### Quality checks

```bash
npm run typecheck
npm test
npm run lint
npm run knip
npm run semgrep
```

Copy `.env.example` to `.env` for Expo identifiers. See `docs/adr/` for architecture decisions.

Dev client builds: set `TRAKL_DEV_CLIENT=1` in a local `.env.local` (ignored by git). Store / production builds leave it unset. Default `npm start` uses Expo Go (`expo start --go`).

<hr />

## License

**GNU GPL v3** for open source use. Commercial licensing available at commercial@trakl.app.

Full text: [LICENSE](./LICENSE) · Contribute: [CONTRIBUTING.md](./CONTRIBUTING.md) · Security: [SECURITY.md](./SECURITY.md)
