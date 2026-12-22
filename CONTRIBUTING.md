# Contributing

Thanks for helping. Bug reports, fixes and small features are welcome. For anything bigger, open an issue first so we can agree on the approach.

Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat: …`, `fix: …`, `docs: …`).

## Repo layout

Turborepo + pnpm workspace. Apps live in `apps/*`, shared code in `packages/*`.

- `packages/core` (`@mysticals/core`): platform-free core shared by both apps. Account store, providers (Google, CalDAV), sync engine, the validated API (`createApi`), mock backend and pure view logic. TypeScript source, bundled by each app.
- `apps/desktop` (`@mysticals/desktop`): the Electron app. Its `productName` in `package.json` is `mysticals`. Don't change it lightly: Electron derives the user-data folder with accounts (and the Keychain item) from it.
- `apps/terminal` (npm package `mysticals`): the terminal app (Ink). Every open `mysticals` shares one background daemon that stops a few seconds after the last one closes. Its data lives in a `mysticals-terminal` folder (`~/Library/Application Support` on macOS, `%APPDATA%` on Windows, `$XDG_DATA_HOME` or `~/.local/share` on Linux), separate from the desktop app.
- `apps/landing` (`@mysticals/landing`): the Astro website.

Credentials are always encrypted. The desktop app uses Electron `safeStorage` (Keychain on macOS, DPAPI on Windows, Secret Service on Linux; one file per account) and refuses to store credentials on Linux without a keyring. The terminal app keeps its key in the macOS Keychain or the Linux Secret Service (`secret-tool`), or seals it with Windows DPAPI.

## Setup

Needs Node.js 20.3+ and pnpm 10.

```sh
pnpm i
# if apps/desktop/node_modules/electron/dist is missing afterwards:
node apps/desktop/node_modules/electron/install.js
cp .env.example .env   # Windows (cmd): copy .env.example .env
```

### Google OAuth client (for Google accounts)

CalDAV and mock mode work without this.

1. Open [Google Cloud Console](https://console.cloud.google.com/) and create a project.
2. **APIs & Services → Library**: enable **Google Calendar API**.
3. **APIs & Services → OAuth consent screen**: choose *External*, fill in the app name and your email, and add yourself as a test user.
4. **APIs & Services → Credentials → Create credentials → OAuth client ID**, application type **Desktop app**.
5. Put the values in the repo-root `.env`. Both apps read it and embed the values at build time:

   ```
   MYSTICALS_GOOGLE_CLIENT_ID=...apps.googleusercontent.com
   MYSTICALS_GOOGLE_CLIENT_SECRET=...
   ```

   A Desktop-app client secret isn't really confidential, but keep `.env` out of git anyway.

### PostHog key (optional)

`MYSTICALS_POSTHOG_KEY` in `.env` embeds the PostHog project key for the [anonymous usage stats](README.md#telemetry). Unset means no telemetry. Even with a key, dev (unpackaged) desktop runs and `MYSTICALS_MOCK=1` send nothing. `MYSTICALS_TELEMETRY_HOST` points the apps at another capture server; it's for local testing only.

## Run and test

```sh
pnpm dev                  # all apps in dev mode (desktop with hot reload)
MYSTICALS_MOCK=1 pnpm dev # two fake isolated accounts, no network
pnpm typecheck
pnpm test                 # unit tests
pnpm e2e                  # Playwright smoke tests of the desktop app (mock mode)
pnpm dist                 # installers for the current OS in apps/desktop/dist/ (macOS without a Developer ID cert: pnpm dist -c.mac.identity=-)
                          # (macOS .dmg/.zip, Windows setup .exe, Linux .AppImage/.deb)
```

On Windows, set the mock flag first: `$env:MYSTICALS_MOCK=1` (PowerShell) or `set MYSTICALS_MOCK=1` (cmd).

Desktop UI text lives in `packages/core/src/i18n/en.ts` and `uk.ts`: add a key to both (typecheck fails when `uk.ts` misses one), and use `t('key')` / `fmt(date, pattern)` from `apps/desktop/src/renderer/src/i18n.ts` instead of literals and bare date-fns `format`. Core text functions take an optional `locale` (default `'en'`, which the terminal app uses). Mock runs treat the OS language as English; `MYSTICALS_LANG=uk` forces Ukrainian.

Run a single app with `pnpm --filter <name> <script>`, for example `pnpm --filter @mysticals/desktop dev` or `pnpm --filter @mysticals/landing dev`.

Release macOS builds are signed with a Developer ID certificate, use the hardened runtime and are notarized by CI (see Releasing). Locally, `pnpm dist` signs with a Developer ID cert from your keychain if there is one; otherwise pass `-c.mac.identity=-` for an ad-hoc build (Apple Silicon refuses to run a fully unsigned one). Windows builds are unsigned.

### Terminal app

```sh
pnpm --filter mysticals build                   # apps/terminal/dist/cli.js
MYSTICALS_MOCK=1 node apps/terminal/dist/cli.js
pnpm --filter mysticals dev                     # rebuild on change
pnpm --filter mysticals test
```

## Releasing

A `v*` tag runs `.github/workflows/release.yml`. It builds the desktop app on macOS, Windows and Linux runners, attaches the `.dmg` and `.zip` (arm64 + x64), the Windows `-setup.exe` and the Linux `.AppImage` and `.deb` (x64 + arm64) to one GitHub Release, and publishes the terminal app to npm. Installer names carry no version (`Mysticals-arm64.dmg`, `Mysticals-x64-setup.exe`, …) because the website's download buttons link to `releases/latest/download/<name>`; keep them stable. The `-mac.zip` keeps its version: the in-app updater finds it by the `-<arch>-mac.zip` suffix.

On an up-to-date, clean `main`, run `scripts/release.sh [patch|minor|major|X.Y.Z] ["what changed"]` (patch by default). It shows the new version and commit message and asks for confirmation (`y`); then it bumps `version` in `apps/desktop`, `apps/terminal` and `packages/core` `package.json`, commits `chore: release X.Y.Z (what changed)` to `main`, pushes it, tags `vX.Y.Z` and pushes the tag. Anything but `y` aborts with nothing changed. Passing the current version skips the bump and only tags it.

Required repo secrets: `MYSTICALS_GOOGLE_CLIENT_ID`, `MYSTICALS_GOOGLE_CLIENT_SECRET` (one Desktop-app OAuth client shared by both apps). Optional: `MYSTICALS_POSTHOG_KEY` (no telemetry without it).

npm publishing uses trusted publishing (OIDC), so there is no npm token. On npmjs.com the `mysticals` package has a GitHub Actions trusted publisher for `a1exalexander/mysticals`, workflow `release.yml`, with `npm publish` allowed. If you rename `release.yml` or move the repo, update the trusted publisher too. A new trusted publisher must publish within 48 hours or it expires.

macOS signing and notarization secrets (all required, the macOS job fails without them):

- `CSC_LINK`: base64 of the **Developer ID Application** certificate exported as `.p12` (`base64 -i cert.p12 | pbcopy`), and `CSC_KEY_PASSWORD`, its export password.
- `APPLE_API_KEY_P8`: contents of an App Store Connect API key (`AuthKey_XXXX.p8`, Team key with the Developer role), `APPLE_API_KEY_ID` (its Key ID) and `APPLE_API_ISSUER` (the Issuer ID on the same page).
- `MYSTICALS_APPLE_TEAM_ID`: the 10-character Team ID from developer.apple.com → Membership. The desktop updater refuses any update not signed by this team.

Installed apps pick up the release on their own. On macOS the desktop app downloads the `.zip` for its architecture and updates itself. On Windows and Linux its update button opens the release page. The terminal app shows a hint to run `npm i -g mysticals`.
