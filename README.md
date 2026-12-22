# Hacknora for Windows

Desktop app for [Hacknora](https://hacknora.web.app), the team room for hackathons. It’s an Electron window around the live site, so site updates arrive without a new app version. It adds `hacknora://` links (`overnight://` still works), Windows notifications, one-click connection of Claude Code and Codex to the room, and automatic updates from GitHub Releases.

## Develop

```sh
npm install
npm start
```

Useful environment variables (the former `OVERNIGHT_*` names still work):

- `HACKNORA_URL`: loads another address, for example `http://127.0.0.1:5055/?emu=8080:9099` (Firebase emulators; the bridge then gets `HACKNORA_EMULATOR=1`). With the emulators, `127.0.0.1` plays the former address and `localhost` the new one, as on the site.
- `HACKNORA_PROFILE_DIR`: tests only. Replaces the profile folder used to detect Claude Code (`.claude`, `.claude.json`) and Codex (`.codex`), and turns off the `where` search in the PATH.
- `HACKNORA_NO_PROTOCOL=1`: doesn’t register `hacknora://` and `overnight://` (useful to run a test copy).
- `HACKNORA_NO_UPDATE=1`: turns off update checks.

For a test copy that leaves your own profile alone, add `--user-data-dir=<folder>`: `npx electron . --user-data-dir=%TEMP%\hacknora-test`.

## Profile and address

- Profile: `%APPDATA%\Hacknora` (room sessions, theme, window size, `hacknora.log`, `update.log`). Apps up to 0.7 used `%APPDATA%\Overnight`: 0.8 renames it on its first start, and keeps using it if the rename fails.
- Address: the site moved from overnight-hack.web.app to hacknora.web.app. The window starts on the former address until it has landed once on hacknora.web.app (the former address hands the rooms over first), then `moved.json` in the profile makes it start on hacknora.web.app. Both addresses open in the window; any other link opens in the default browser.

## Build the installer

```sh
npm run dist
```

Builds `dist/Hacknora-Setup.exe` (per-user install, no admin rights, English-only installer), its `.blockmap` and `latest.yml`. The `predist` script refreshes the bundled copy of the bridge (`resources/hacknora.mjs`) from the live site and keeps the existing copy if the site can’t be reached. Nothing is published.

Icon: `npm run icon` regenerates `build/icon.png` and `build/icon.ico`.

## Publish

```sh
node tools/publish-release.js "Release notes"
```

Creates the `Dastinio28/hacknora-desktop` repository if it doesn’t exist (formerly `overnight-desktop`: old links redirect), then the `v<version>` release with the installer, the blockmap and `latest.yml`. The token is the one Git already holds for github.com. For an update: bump `version` in `package.json`, run `npm run dist`, then publish.
