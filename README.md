# Ontology Playground — HarmonyOS Shell

A minimal HarmonyOS (ArkUI / ArkTS) application that acts as the native container for the Ontology Playground web bundle. Its only job is to present the single-file, offline-built web app inside a full-screen ArkWeb `Web` component so it can run on HarmonyOS devices and the emulator with no network dependency.

## Architecture

- **Framework:** HarmonyOS ArkUI (ArkTS), built with the standard HarmonyOS toolchain (hvigor).
- **Entry module (`entry`):**
  - `pages/Index.ets` — renders a full-screen `Web({ src: $rawfile('index.html'), controller })` with `javaScriptAccess`, `domStorageAccess`, `fileAccess`, and `databaseAccess` all enabled, giving the embedded SPA the runtime capabilities it needs.
  - `entryability/EntryAbility.ets` — standard `UIAbility` that loads `pages/Index` and leaves the system color mode unset.
  - `entrybackupability/EntryBackupAbility.ets` — backup/restore hook.
- **`build-profile.json5`:** targets HarmonyOS SDK **6.1.1 (API 24)**; ships **without** signing configs, so the build pipeline produces an **unsigned** `entry-default-unsigned.hap` (signing is applied downstream / in DevEco).
- **`oh-package.json5`:** HarmonyOS module manifest (modelVersion 6.1.1).

## How the web bundle gets here

This repo is a **submodule** of the `OntologyPlayground-Harmony` superproject. The web application (the `app` submodule) produces a single-file `build/index.html` via `npm run build:harmony`; the superproject's `sync-build.sh` copies that file into `entry/src/main/resources/rawfile/index.html`, and `hvigorw assembleHap` packages it. **Do not edit `rawfile/index.html` by hand** — it is generated.

## Build & Run

Open the project in DevEco Studio (requires HarmonyOS SDK 6.1.1). Ensure `entry/src/main/resources/rawfile/index.html` exists (run the superproject's `sync-build.sh`, or copy the web build manually), then:

```bash
# from this repo root
DEVECO_SDK_HOME=/Applications/DevEco-Studio.app/Contents/sdk \
  /Applications/DevEco-Studio.app/Contents/tools/hvigor/bin/hvigorw assembleHap --no-daemon
```

The resulting HAP appears at `entry/build/default/outputs/default/entry-default-unsigned.hap`.

## Status

Stable native shell. Consumes the offline web build supplied by the web-app submodule; no application logic lives in this repo.
