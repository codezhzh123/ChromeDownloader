# ChromeDownloader

A small JavaFX tool that downloads the **official Google Chrome offline installer** for
Windows and macOS, so a machine can be installed without the online stub installer.

It asks Google's update service for the current packages of the selected channel and
lists the real download URLs, which can be downloaded directly or copied.

## Features

- Chrome **Stable / Beta / Dev / Canary** channels
- Proxy support: **HTTP**, **HTTPS**, **SOCKS5**, with optional username and password
- Progress bar with percentage and transfer speed, cancellation at any time
- Copy one link or all links to the clipboard
- Nine UI languages, pre-selected from the operating system on first start

## Requirements

- **JDK**: [BellSoft Liberica Full JDK](https://bell-sw.com/pages/downloads) 17 or newer.
  The *Full* build is required because it bundles JavaFX; a plain JDK will not compile
  or run the sources.
- **OS**: Windows x64 or macOS (Intel and Apple Silicon). Linux is not supported.
- Network access to `tools.google.com` (or a proxy that can reach it).

## Usage

1. Start the application.
2. Pick a version (Stable, Beta, Dev or Canary).
3. Click **Fetch Download Links** (or press **Enter**) to query the available installers.
4. Select a link and click **Download Selected Link**.
5. When the download finishes, click **Open Folder** to show the saved file.

Notes:

- Files are saved to the `Downloads` folder of the current user. If a file with that
  name already exists, the overwrite has to be confirmed.
- **Esc** or **Cancel Download** asks for confirmation, then stops the running download
  and deletes the partial file.
- **Ctrl/Cmd+C** copies the selected link, **Ctrl/Cmd+Shift+C** copies all links. The
  same actions are in the right-click menu of the link list.
- Only one fetch or download runs at a time. The language can be changed at any time
  from the **Language** menu.

## Build

The commands below are run from the repository root.

### 1. Compile

```bash
javac --add-modules javafx.controls *.java
```

### 2. Create the executable JAR

```bash
jar cfe app/ChromeDownloader.jar Main *.class i18n images
```

This creates `app/ChromeDownloader.jar` with the main class and the language bundles and
icons inside. It can be started directly with `java -jar app/ChromeDownloader.jar`.

### 3. Create a native application

Windows:

```bash
jpackage --type app-image --name "ChromeDownloader" --input app \
  --main-jar ChromeDownloader.jar --main-class Main \
  --icon images/512.ico --java-options "-Xmx256m"
```

macOS:

```bash
jpackage --type dmg --name "ChromeDownloader" --input app \
  --main-jar ChromeDownloader.jar --main-class Main \
  --icon images/512.icns --java-options "-Xmx256m"
```

Pass one icon file, not a wildcard: `jpackage` does not expand shell globs. The result is
written to the current directory (add `--dest out` to change that). `--icon` is optional,
and `--type dmg` needs the macOS packaging tools that ship with the JDK.

## Languages

| Language | Bundle |
| --- | --- |
| English | `i18n/messages-en_US.properties` |
| 简体中文 | `i18n/messages-zh_CN.properties` |
| 繁體中文 | `i18n/messages-zh_TW.properties` |
| Français | `i18n/messages-fr_FR.properties` |
| Deutsch | `i18n/messages-de_DE.properties` |
| 日本語 | `i18n/messages-ja_JP.properties` |
| 한국어 | `i18n/messages-ko_KR.properties` |
| Español | `i18n/messages-es_ES.properties` |
| Русский | `i18n/messages-ru_RU.properties` |

All bundles must keep the same keys as `messages-en_US.properties`; a missing key falls
back to the key name. The files are UTF-8 encoded.

## Limitations

- Downloads over 2 GB are rejected.
- Interrupted downloads start over; there is no resume support.

## See also

- [Chrome++](https://github.com/Bush2021/chrome_plus) — if you need a portable Chrome
  instead of the installer.

## License

[MIT](LICENSE)
