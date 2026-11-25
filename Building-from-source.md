# Building from source

Kybl is [Tauri 2](https://tauri.app) with a React frontend (`src/`) and a Rust backend
(`src-tauri/src/`). You need **Rust** (stable), **Node** (LTS) and **pnpm**. On Linux, also the
WebKitGTK build dependencies listed in `.github/workflows/ci.yml`.

```bash
git clone https://github.com/erikkubica/kybl.git
cd kybl
pnpm install
pnpm tauri dev      # the desktop app
pnpm tauri build    # a release bundle
```

## The UI in a browser

```bash
pnpm dev
```

Runs the interface alone with demo data (`src/dev/devMock.ts`): the quickest way to work on the
UI. Add to the URL:

| Parameter | Shows |
| --- | --- |
| `?mobile` | the phone layout |
| `?os=win` / `?os=linux` | another system's layout |

## Checks

CI runs the same ones; run them before a pull request:

```bash
npx tsc --noEmit -p .              # typecheck
pnpm test                          # frontend unit tests (tests/)
cd src-tauri && cargo test --lib   # Rust tests
```

The S3 end-to-end tests (folder sync and more) run only when `KYBL_TEST_ENDPOINT` points at a
throwaway S3 server. With rclone:

```bash
mkdir -p /tmp/s3root/testbucket
rclone serve s3 --auth-key testkey,testsecret --addr 127.0.0.1:9123 /tmp/s3root &
cd src-tauri && KYBL_TEST_ENDPOINT=http://127.0.0.1:9123 cargo test --lib sync::tests
```

## iPhone and Android

The same Rust backend runs on phones, with its own touch UI in `src/mobile/`.

```bash
pnpm tauri ios dev                  # simulator or a connected iPhone (Xcode, xcodegen)
pnpm tauri ios build --debug --target aarch64-sim
pnpm tauri android dev              # emulator or a device (Android SDK + NDK, JDK 17/21)
pnpm tauri android build --apk --target aarch64
```

Set `ANDROID_HOME`, `NDK_HOME` and `JAVA_HOME` for Android. The native projects live in
`src-tauri/gen/apple` and `src-tauri/gen/android`.

## Signing

Local macOS builds are ad-hoc signed; set `APPLE_SIGNING_IDENTITY` to sign with your own identity.

## Where things are

| Path | What |
| --- | --- |
| `src/browser` | file panes |
| `src/shell` | the window around them: sidebar, workspaces, dialogs |
| `src/transfers`, `src/sync`, `src/mirror` | transfers, folder sync, mirror |
| `src/terminal` | terminal panes |
| `src/mobile` | the phone app |
| `src-tauri/src/storage` | one backend per connection type (see `BACKENDS.md`) |
| `docs/FEATURES.md` | every feature, menu, shortcut and setting |
| `website/` | kybl.app and the manual |

Icons come from one drawing: `python3 scripts/build-icons.py` (needs `rsvg-convert`).

Ready to contribute? Read the [contributing guide](https://github.com/erikkubica/kybl/blob/main/.github/CONTRIBUTING.md).
