# MiaoCalendar

MiaoCalendar is a desktop calendar for macOS, Windows and Linux. It brings schedules, Chinese lunar dates and weather into an adjustable desktop widget, with glass themes and an optional cat companion.

[Website](https://benben-miao.github.io/MiaoCalendarApp/) · [Downloads](https://github.com/benben-miao/MiaoCalendarApp/releases) · [License](./LICENSE)

## Features

- **Desktop layouts:** Choose one of four presets, adjust the widget size and position, and show event titles or compact indicators. The schedule panel can be collapsed.
- **Appearance:** Choose Liquid Glass or Frosted Crystal and adjust opacity, blur, corner radius, accent color, font size and weight. Nordic Frost is the default skin.
- **Calendar and events:** Browse months, create local events and reminders, and optionally show dates from adjacent months.
- **Chinese calendar:** Show lunar dates, solar terms, festivals and almanac information. Built-in Chinese holiday and workday badges cover 2025–2027.
- **Weather and seasons:** Use automatic location or search for a city to show current conditions on the widget. Weather services require a network connection.
- **Calendar sources:** Enable supported public-holiday calendars, subscribe to HTTPS or Webcal ICS feeds, and import or export local ICS files.
- **Personalization:** Choose an interactive cat, set window layering and screen margins, switch between English and Chinese, and control launch at login.

## Screenshots

### Desktop Widget
![00 · Desktop Widget](./docs/screenshots/00.png)

### Settings Studio
- **01 · Desktop Widget**
  ![01 · Desktop Widget](./docs/screenshots/01.png)
- **02 · Theme Effects**
  ![02 · Theme Effects](./docs/screenshots/02.png)
- **03 · Calendars**
  ![03 · Calendars](./docs/screenshots/03.png)
- **04 · Chinese Calendar**
  ![04 · Chinese Calendar](./docs/screenshots/04.png)
- **05 · Events**
  ![05 · Events](./docs/screenshots/05.png)
- **06 · World Weather**
  ![06 · World Weather](./docs/screenshots/06.png)
- **07 · Pet Companion**
  ![07 · Pet Companion](./docs/screenshots/07.png)
- **08 · What’s New**
  ![08 · What’s New](./docs/screenshots/08.png)
- **09 · System**
  ![09 · System](./docs/screenshots/09.png)

## Installation

Download the latest published installer from [GitHub Releases](https://github.com/benben-miao/MiaoCalendarApp/releases/latest). Available formats depend on the published release:

- **macOS:** universal DMG for Apple Silicon and Intel.
- **Windows:** NSIS EXE and MSI; WebView2 is required.
- **Linux:** DEB, RPM and AppImage packages.

Open MiaoCalendar, choose a desktop layout, and adjust its appearance and position in settings. Closing the settings window leaves the application running in the system tray; use the tray menu or **System → Quit** to exit.

## Development

MiaoCalendar uses Tauri 2, React, TypeScript and Rust. Install Node.js 20 or newer, a stable Rust toolchain and the platform prerequisites for [Tauri development](https://v2.tauri.app/start/prerequisites/).

On Ubuntu/Debian, install the native dependencies:

```bash
sudo apt-get update
sudo apt-get install -y libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf
```

Install dependencies and run the application:

```bash
npm ci
npm run tauri dev
```

To check the frontend and Rust code:

```bash
npm run build
cargo check --locked --manifest-path src-tauri/Cargo.toml
```

Build an installer for the current platform:

```bash
npm run tauri build
```

The canonical source for the application icon is [src-tauri/app-icon.png](./src-tauri/app-icon.png). To regenerate platform icon assets:

```bash
npm run tauri icon -- src-tauri/app-icon.png
```

## Website, Web App, and GitHub Pages

- **Public website ([`docs/`](./docs/)):** Static landing page, CSS, JavaScript, and screenshots (`00.png`–`09.png`). Used for GitHub Pages (`/docs` folder).
- **Interactive web app (`MiaoCalendarApp`):** Browser build of MiaoCalendar with the `Split | Studio | Widget` live view, zoom, and drag controls, hosted directly on GitHub Pages (`https://benben-miao.github.io/MiaoCalendarApp/`). Rebuild locally with:

```bash
npm run build:webapp
```

To check TypeScript and rebuild both the Tauri frontend (`dist/`, ignored by Git) and `../MiaoCalendarApp` together:

```bash
npm run build:all
```

## GitHub Actions

[Build and release MiaoCalendar](./.github/workflows/release.yml) checks the frontend and Rust code on pull requests, including a Windows build check. A manual workflow run builds Windows, universal macOS and Linux packages as workflow artifacts. Pushing a version tag builds the packages, syncs the web app, and publishes the installers to [MiaoCalendarApp Releases](https://github.com/benben-miao/MiaoCalendarApp/releases).

Before tagging, keep the versions in `package.json`, `package-lock.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock` and `src-tauri/tauri.conf.json` consistent. The tag must match the configured version, for example `v1.8.0`.

## License

[MIT](./LICENSE)
