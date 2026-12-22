# Privacy · Sophia (索菲亚)

Sophia (索菲亚) is a personal customized build of Metasequoia IME for Windows. It converts keystrokes, composition text and candidates locally, using the shared C++ engine and the SQLite dictionaries installed under `%LOCALAPPDATA%\metasequoiaime\`. Local conversion never contacts the network. This document describes the optional online features that do, exactly what each one sends, and how to turn each one off.

> **Provenance**: Sophia is derived from [Metasequoia IME (MSIME-Windows)](https://github.com/metasequoiaime/MSIME-Windows) under GPL-3.0. This privacy notice is adapted from the upstream `PRIVACY.md` with product-specific changes for this personal build. The original author's attribution is retained.

## Network features

**Cloud candidates are disabled in this build.** The upstream project ships cloud candidates on by default; in Sophia this feature is disabled, so typed spelling is not sent to any input-tools service during composition.

**AI candidate suggestions need a token you supply, except for Ollama and custom endpoints.** `[ai_assistant] enabled` ships as `false`. When enabled and configured with a real token, the segmented spelling and the surrounding composition context are sent to the provider's Chat Completions endpoint (per `[ai_assistant] provider`). That provider's own privacy terms then apply. Ollama and custom endpoints may be used without a token; when no token is set, the request carries no `Authorization` header. Set `enabled = false` to disable it outright.

**Candidate translation is off in this build.** The upstream project offers optional candidate translation (Bilibili Index-Translate, Tencent, Alibaba, NiuTrans, DeepLX-compatible or AI-provider endpoints). In Sophia this path is disabled: English glosses shown beside candidates come from the local `association.db` dictionaries only. No candidate text is sent to a translation service by this build.

**Voice input requires a token you supply.** The upstream voice-input feature is not exposed in Sophia's settings navigation. If enabled through configuration with a real token, recorded audio would be uploaded to the configured endpoint; without a real token no network request is made.

**Online updates are disabled in this build.** The upstream project offers a manual "Check for Updates" button and a background update-check thread. Both are disabled in this customized build: no update manifest is fetched, no installer is downloaded, and the settings button is shown as unavailable. To get a newer version of this customization, obtain it manually from this repository's releases.

## No telemetry

There is no analytics, telemetry, crash reporting, or usage measurement that leaves this machine. The input method does not record, store or transmit what you type. This is inherited from the upstream project and remains true in this build.

## Local input statistics (built-in, off by default)

The input method can show a local typing summary in 设置 → 统计. This is a built-in capability, not a separately distributed tool: `statistics.enabled` is `false` by default, so a fresh install records nothing, and 设置 → 统计 lets you turn recording on.

While enabled, the input method records only counters in a local SQLite database: per-day and per-hour counts of five character classes (Chinese, Latin, digits, punctuation, other), the time counted as actively typed, and two counters of candidate choices. No text, spelling, candidates, application name or window title is stored. The database is `<DataDir>\stats.db` (default `%LOCALAPPDATA%\metasequoiaime`); it makes no network requests and uploads nothing.

## Local data

Settings live in `%LOCALAPPDATA%\metasequoiaime\config.toml`. Learned word frequencies and user-created words are stored in `%LOCALAPPDATA%\metasequoiaime\msime_user.db`. Diagnostic logs are written to the data directory and record process lifecycle and error conditions, not typed content. Clipboard history is disabled by default.

**API tokens are stored in plain text in `config.toml`.** Anything able to read that file can read the tokens. Use provider tokens scoped to this purpose, and treat the file as a secret when backing up or syncing the profile directory.

All of these files sit in the current user's profile and are protected only by that account's permissions.

## Uninstall

An interactive uninstall asks whether to delete the user data as well and defaults to keeping it. Keeping it leaves the data directory (default `%LOCALAPPDATA%\metasequoiaime`) in place with the user dictionary, statistics, settings, skins and bundled dictionaries. A silent uninstall (`/SILENT` or `/VERYSILENT`) does not ask and deletes the data directory in full; add `/KEEPDATA` to keep it instead. Back up `msime_user.db` before deleting if you want to keep learned words.

## General

Sophia does not sell or share personal data, and installing or using it does not create an account. If a future release adds another network-backed feature, this notice must be updated before that feature ships.

Security or privacy concerns should be reported privately through the repository's issue tracker.

---

**Attribution**: This software is a personal modification of [Metasequoia IME](https://github.com/metasequoiaime/MSIME-Windows), licensed under GPL-3.0. Dictionary data from CC-CEDICT (CC BY-SA 4.0) and ECDICT; UK IPA data from ipa-dict (MIT / GPL-3.0). Original authors are credited; this build does not remove their attribution.
