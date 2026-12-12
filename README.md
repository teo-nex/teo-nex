# Teo | Nexcore

I build tools for coding agents and AI automation for business workflows.

**[Sky](https://github.com/teo-nex/Sky)** lets your coding agent hand off a task over MCP and get back a patch with check results. Your main agent stays in control.

**[Download Sky 4.9.2](https://github.com/teo-nex/Sky/releases/tag/v0.1.0-beta.4.9.2)** · [Установка Sky](https://github.com/teo-nex/Sky/blob/main/docs/QUICKSTART.ru.md) · **[Work with me](#work-with-me)** · [Русский](#русский)

- **CanvasTTY:** [Added agent control on Even G2](https://github.com/howdeploy/CanvasTTY/pull/50). Read agent output on the glasses and dictate requests. [22 merged PRs](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ateo-nex+repo%3Ahowdeploy%2FCanvasTTY).
- **Hermes Agent:** [My safe rollback fix shipped via a maintainer PR](https://github.com/NousResearch/hermes-agent/pull/161837). It keeps unrelated edits intact during rollback.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/animations/pixel-noir-poster.png" />
  <img src="assets/animations/pixel-noir.gif" alt="Пиксельный нуар: дождь за окном тёмного кабинета" width="100%" />
</picture>

## Work with me

At [NEXCORE AI](https://nexcoreai.ru/), I build AI workflows for teams that compare supplier quotes, check incoming documents, or qualify leads before they reach the CRM. Each workflow leaves a result your team can review.

[See a supplier-quote demo](https://nexcoreai.pro/systems/tender-proposal-analysis) · [Tell me what you'd like to automate](https://t.me/NexcoreAi)

[Selected Projects](#selected-projects) · [Open Source](#open-source-contributions) · [English](#english) · [Русский](#русский)

<p>
  <a href="https://nexcoreai.ru"><img src="assets/buttons/nexcore-ru.svg" height="32" alt="NEXCORE · RU" /></a>
  <a href="https://nexcoreai.pro"><img src="assets/buttons/nexcore-en.svg" height="32" alt="NEXCORE · EN" /></a>
  <a href="https://t.me/Teo_Nex"><img src="assets/buttons/telegram.svg" height="32" alt="Telegram · @Teo_Nex" /></a>
  <a href="https://x.com/TeoNexcore"><img src="assets/buttons/x.svg" height="32" alt="X · @TeoNexcore" /></a>
</p>

## Selected Projects

| Project | What I work on | Role / stage |
| --- | --- | --- |
| [**Sky**](https://github.com/teo-nex/Sky) | Coding agents delegate tasks to isolated workers over MCP and receive proposed changes with check results. | Open source · [Beta 4.9.2 released](https://github.com/teo-nex/Sky/releases/tag/v0.1.0-beta.4.9.2) |
| [**CanvasTTY**](https://github.com/howdeploy/CanvasTTY) | Even G2 smart-glasses integration, CanvasLink Android LAN control and native Codex orchestration for an AI-agent desktop. | Contributor · Merged upstream |
| [**TeoBench**](https://github.com/teo-nex/TeoBench) | Open model-reasoning benchmark with a 30-task Easy tier, [regraded community studies](https://github.com/teo-nex/TeoBench/tree/main/Easy-Bench/studies) and [isolated inference trials](https://github.com/teo-nex/TeoBench/blob/main/docs/ISOLATED_INFERENCE.md), including [subscription runs independent of Codex CLI and Pi](https://github.com/teo-nex/TeoBench/pull/15), and a [separately graded event-timeline task](https://github.com/teo-nex/TeoBench/pull/18). | Maintainer · Open source |
| [**Jev**](https://github.com/teo-nex/jev-codex-harness) | [Per-model reasoning profiles](https://github.com/teo-nex/jev-codex-harness/pull/4) for Codex, [coding workers on macOS, Linux and Windows](https://github.com/teo-nex/jev-codex-harness/pull/6) and [model-independent idle compaction](https://github.com/teo-nex/jev-codex-harness/pull/10). | Maintainer · Public alpha |
| [**TeoGravity**](https://github.com/teo-nex/TeoGravity) | Installs and launches the official Google Antigravity CLI on macOS and Linux through a user-owned VPS, with instructions for agent-assisted setup. | Maintainer · Open source |
| **SkySaaS** | | In development |

<details>
<summary>More projects · Even G2 apps & CanvasTTY tools</summary>

- [**NEXCORE Focus**](https://github.com/teo-nex/nexcore-focus) — tasks, focus timers and local Russian/English dictation for Even G2 and its phone companion. Source beta; installed-device dictation checks remain open. Based in part on [My Pomodoro](https://github.com/tarumzu/my-pomodoro-even-g2).
- [**NEXCORE Ticker**](https://github.com/teo-nex/NEXCORE-Markets) — shared crypto/US-stock watchlists and charts for phone and Even G2. Local beta, built on [Crypto Ticker](https://github.com/ARNLTony/even-g2-crypto-ticker) with original attribution preserved.
- [**Canvas Player**](https://github.com/teo-nex/canvastty-plugin-player) — a CanvasTTY integration of the existing music.deploychan.webcam player, opened as a canvas card beside terminals. Original player and media credits are preserved.
- [**CanvasTTY design kit**](https://github.com/teo-nex/CanvasTTY-design-for-agents) — an agent-readable guide and reference kit for creating installable pixel themes.

</details>

**Sky in numbers:** In a [published 4.8.9 study](https://github.com/teo-nex/Sky/tree/v0.1.0-beta.4.9.2#skybench-results-for-489), Sky passed 45/49 attempts vs 44/49 for clean Codex across 19 tasks. Modeled API cost was about $0.80 vs $1.81, including failed attempts. This is a benchmark, not a production savings estimate.

## Open-source contributions

As of 12 Dec 2026, I have submitted [**93 public PRs to repositories outside my account**](https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3Ateo-nex+-user%3Ateo-nex). **52 are open and 29 were directly merged**, including one merge in a Hermes Agent contributor fork. **12 were closed without a direct merge.** Changes incorporated through maintainer PRs or releases are not counted as direct merges; examples include the [CanvasTTY macOS fixes in 1.8.5-beta2](https://github.com/howdeploy/CanvasTTY/pull/170) and the [Hermes checkpoint rollback fix](https://github.com/NousResearch/hermes-agent/pull/161837).

### CanvasTTY

[**22 merged PRs**](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ateo-nex+repo%3Ahowdeploy%2FCanvasTTY) spanning agent control, smart glasses, Android, desktop reliability and collaboration.

- **Canvas 2.0** — built the Living Forge animated theme, Home customization and file previews, and added shared Duo workspaces with connection diagnostics. [Merged #207](https://github.com/howdeploy/CanvasTTY/pull/207). Expanded the bundled collection to six animated themes: Living Forge, Kisa Nocturne, Teo Kurohane, Steampunk Airship, Brutalist Monolith and Cyberpunk Noodle Bar. Each has nine terminal variants across three detail levels and three activity states. Added full-profile previews and a compact Duo dialog. [Merged #208](https://github.com/howdeploy/CanvasTTY/pull/208). Follow-up merges refined the Noodle Bar lantern animation and added Duo guest access to host folders, terminal ownership labels and shared theme assets. [#210](https://github.com/howdeploy/CanvasTTY/pull/210) · [#211](https://github.com/howdeploy/CanvasTTY/pull/211).
- **Even G2** — terminal output and AI-agent control through the glasses HUD, local voice dictation, session creation and local pairing. [Merged #50](https://github.com/howdeploy/CanvasTTY/pull/50).
- **CanvasLink** — the original Android/desktop integration for streamed window video, touch control, terminal input and encrypted local pairing. [Merged #166](https://github.com/howdeploy/CanvasTTY/pull/166); the maintainer's [integration #168](https://github.com/howdeploy/CanvasTTY/pull/168) credits that work and documents subsequent UI, networking and release changes. [Earlier community alpha](https://github.com/teo-nex/CanvasLink).
- **Agent workflow & reliability** — [Codex orchestration #32](https://github.com/howdeploy/CanvasTTY/pull/32), [conversation restore #80](https://github.com/howdeploy/CanvasTTY/pull/80), [pixel themes #98](https://github.com/howdeploy/CanvasTTY/pull/98), [macOS PTY fixes #140](https://github.com/howdeploy/CanvasTTY/pull/140) and [terminal lifecycle #171](https://github.com/howdeploy/CanvasTTY/pull/171).

<details>
<summary>CanvasTTY · all 22 merged PRs</summary>

- **Agent control:** [Codex orchestration CLI and skill #32](https://github.com/howdeploy/CanvasTTY/pull/32); [per-card Codex conversation restore #80](https://github.com/howdeploy/CanvasTTY/pull/80).
- **Even G2:** [full glasses integration #50](https://github.com/howdeploy/CanvasTTY/pull/50); [device-scoped transport keys #54](https://github.com/howdeploy/CanvasTTY/pull/54); [explicit answer-capture grant #55](https://github.com/howdeploy/CanvasTTY/pull/55); [local-network settings layout #56](https://github.com/howdeploy/CanvasTTY/pull/56).
- **Desktop reliability:** [browser viewport errors #33](https://github.com/howdeploy/CanvasTTY/pull/33); [settings write safety #58](https://github.com/howdeploy/CanvasTTY/pull/58); [sticky-note scrolling #59](https://github.com/howdeploy/CanvasTTY/pull/59); [near-Home terminal placement #76](https://github.com/howdeploy/CanvasTTY/pull/76).
- **Terminal presentation:** [pixel terminal skins and agent theme packs #98](https://github.com/howdeploy/CanvasTTY/pull/98).
- **Browser zoom:** [native viewport and input coordinates at non-default UI zoom #165](https://github.com/howdeploy/CanvasTTY/pull/165).
- **macOS:** [PTY descriptor leak fix #140](https://github.com/howdeploy/CanvasTTY/pull/140); [terminal lifecycle, resilient shutdown, compressed usage history and report layout #171](https://github.com/howdeploy/CanvasTTY/pull/171).
- **Android:** [CanvasLink LAN window control #166](https://github.com/howdeploy/CanvasTTY/pull/166).
- **Canvas 2.0:** [Living Forge, Home tools and shared Duo #207](https://github.com/howdeploy/CanvasTTY/pull/207); [theme profiles and compact Duo dialog #208](https://github.com/howdeploy/CanvasTTY/pull/208); [Noodle Bar lantern animation #210](https://github.com/howdeploy/CanvasTTY/pull/210); [Duo guest workspace and shared themes #211](https://github.com/howdeploy/CanvasTTY/pull/211).
- **December follow-ups:** [CanvasLink settings and tablet controls #227](https://github.com/howdeploy/CanvasTTY/pull/227); [trailing spaces in project paths #228](https://github.com/howdeploy/CanvasTTY/pull/228); [private state, isolated launches, Duo and file previews #237](https://github.com/howdeploy/CanvasTTY/pull/237).

</details>

The maintainer confirmed that all ten commits from the [#216 audit fixes](https://github.com/howdeploy/CanvasTTY/pull/216) [shipped in v2.0.0-beta](https://github.com/howdeploy/CanvasTTY/pull/216#issuecomment-7398178544). The PR itself was closed, not merged. An [open follow-up (#241)](https://github.com/howdeploy/CanvasTTY/pull/241) enables embedded animated PNGs in Markdown file previews.

### Hermes Agent

[**21 submitted PRs**](https://github.com/pulls?q=is%3Apr+author%3Ateo-nex+repo%3ANousResearch%2Fhermes-agent) covering CLI behavior, file tools, MCP, schema validation, streaming, gateway and Desktop state.

**7 credited commits in `main`** across five fixes incorporated through maintainer PRs:

- **Checkpoint rollback:** preserves user edits when a restored filename contains pattern characters. [Original #139480](https://github.com/NousResearch/hermes-agent/pull/139480) · [Merged #161837](https://github.com/NousResearch/hermes-agent/pull/161837).
- **Desktop:** restores tabs and chat when switching backends and scopes tab deletion to the active connection. [Merged #126182](https://github.com/NousResearch/hermes-agent/pull/126182).
- **Mixture of Agents:** handles non-finite fan-out cadence and temperature settings. [Merged #111355](https://github.com/NousResearch/hermes-agent/pull/111355).
- **Cron:** compares due times correctly when clocks go back. [Merged #120314](https://github.com/NousResearch/hermes-agent/pull/120314).
- **Slack:** preserves allowed bot posts and Canvas mentions. [Merged in a contributor fork #13](https://github.com/liuhao1024/hermes-agent/pull/13). [Merged #111411](https://github.com/NousResearch/hermes-agent/pull/111411).

Open draft: [profile-scoped plugin discovery #139484](https://github.com/NousResearch/hermes-agent/pull/139484).

### DSH Hermes Memory

[**Merged #3**](https://github.com/isheng-eqi/dsh-hermes-memory/pull/3) — prevented stale memory-panel edits and deletions from changing a different entry. Added regression coverage for static and dynamic modes. [**Merged #32**](https://github.com/isheng-eqi/dsh-hermes-memory/pull/32) — rejects impossible cutoff dates such as February 30 instead of silently compacting records against a later date.

### Antigravity (community project)

[**Open PR #73**](https://github.com/confeden/Antigravity/pull/73) for proxy configuration, secret-file handling and macOS package signing.

### Firecrawl

Two open drafts improve Markdown conversion: [#6186](https://github.com/firecrawl/firecrawl/pull/6186) preserves superscript text, [#6187](https://github.com/firecrawl/firecrawl/pull/6187) adds an opt-in bilingual paragraph layout. Two further open PRs fix local conversion: [#6258](https://github.com/firecrawl/firecrawl/pull/6258) keeps literal backtick fences inside code blocks, and [#6260](https://github.com/firecrawl/firecrawl/pull/6260) preserves literal list markers in local Markdown output.

### Paperclip

Open drafts improve issue filtering and sorting: [#23483](https://github.com/paperclipai/paperclip/pull/23483) keeps the active-filter badge accurate when a custom date range is empty; [#23484](https://github.com/paperclipai/paperclip/pull/23484) lets callers sort tied issues by a second key with its own direction. New open PRs address Markdown parsing: [#24070](https://github.com/paperclipai/paperclip/pull/24070) respects tab stops after list markers, and [#24087](https://github.com/paperclipai/paperclip/pull/24087) fixes blockquote recovery after a fence inside a list item.

### OpenClaw

Two open Markdown drafts: [#210692](https://github.com/openclaw/openclaw/pull/210692) preserves the trailing backslash in a bold table-row label, and [#210693](https://github.com/openclaw/openclaw/pull/210693) adds a helper to preview Discord message chunks using the caller’s rendering and splitting rules. A separate open PR, [#214601](https://github.com/openclaw/openclaw/pull/214601), uses one-based column numbers for unnamed Markdown table headers.

### Storytold

| Project | Merged into upstream | Open PRs |
| --- | --- | --- |
| SoundCraft | | [Nearest surround layer for point sources #2024](https://github.com/storytold/soundcraft/pull/2024) · [Audio as MIDI pitch range #2116](https://github.com/storytold/soundcraft/pull/2116) · [Peak meter release timing #2117](https://github.com/storytold/soundcraft/pull/2117) · [YIN pitch detection at lag boundaries #2260](https://github.com/storytold/soundcraft/pull/2260) |
| LightCraft | [HDR histogram counts, percentile ranks and resampling #5010](https://github.com/storytold/lightcraft/pull/5010) · [Validate cull-bench size before desktop connection #5195](https://github.com/storytold/lightcraft/pull/5195) · [Fix locked crop edge drags #5196](https://github.com/storytold/lightcraft/pull/5196) | |
| FilmCraft | [Align timeline hit and locate at clip edges #5622](https://github.com/storytold/filmcraft/pull/5622) | [Source timecode display and mono web playback #5445](https://github.com/storytold/filmcraft/pull/5445) · [Keep active transcript word during overlap #5613](https://github.com/storytold/filmcraft/pull/5613) |
| EffectCraft | | [Zero-width YUV input and mono playback downmix #4356](https://github.com/storytold/effectcraft/pull/4356) · [Use destination path closure at interpolation endpoint #4512](https://github.com/storytold/effectcraft/pull/4512) |
| VectorCraft | | [Fix shortest decimal ties in numeric script keys #11142](https://github.com/storytold/vectorcraft/pull/11142) · [Original arc-length tangent PR #11138](https://github.com/storytold/vectorcraft/pull/11138), now tracked in craft-libs |
| craft-libs | | [Use curve derivatives for arc-length tangents #7330](https://github.com/storytold/craft-libs/pull/7330) |
| PhotoCraft | | [Preserve collinear overshoot in warped paths #21608](https://github.com/storytold/photocraft/pull/21608) |

<details>
<summary>Earlier Storytold drafts</summary>

[Vectorcraft #10556](https://github.com/storytold/vectorcraft/pull/10556) · [#10557](https://github.com/storytold/vectorcraft/pull/10557); [Filmcraft #5446](https://github.com/storytold/filmcraft/pull/5446) · [#5447](https://github.com/storytold/filmcraft/pull/5447); [Lightcraft #5011](https://github.com/storytold/lightcraft/pull/5011) · [#5012](https://github.com/storytold/lightcraft/pull/5012); [Photocraft #19067](https://github.com/storytold/photocraft/pull/19067) · [#19068](https://github.com/storytold/photocraft/pull/19068); [Effectcraft #4357](https://github.com/storytold/effectcraft/pull/4357) · [#4358](https://github.com/storytold/effectcraft/pull/4358).

</details>

<sub>PR counts checked on 12 Dec 2026. Directly merged PRs, submitted PRs and commits incorporated through maintainer PRs are counted separately.</sub>

## English

I maintain **Sky** and **TeoBench**, and contribute to tools like **CanvasTTY** and **Hermes Agent**. My work spans model routing, reproducible benchmarks, and interfaces for coding agents, including **Even G2**.

## Русский

Делаю инструменты для кодинг-агентов и автоматизирую рабочие процессы бизнеса.

- **[Sky](https://github.com/teo-nex/Sky)** отдаёт отдельную задачу воркеру по MCP и возвращает патч с результатами проверок. Главный агент остаётся на месте. [Установка на русском](https://github.com/teo-nex/Sky/blob/main/docs/QUICKSTART.ru.md).
- **CanvasTTY и Hermes Agent:** [добавил управление агентами с Even G2](https://github.com/howdeploy/CanvasTTY/pull/50), а мой [фикс безопасного отката](https://github.com/NousResearch/hermes-agent/pull/161837) вошёл в релиз Hermes через PR мейнтейнера.
- **[NEXCORE AI](https://nexcoreai.ru/):** сравнение КП, проверка документов и квалификация заявок с передачей в CRM. [Посмотреть демо сравнения КП](https://nexcoreai.ru/sistemy/analiz-tenderov-i-kp) · [Обсудить задачу в Telegram](https://t.me/NexcoreAi).

## Stack & tools

<p>
  <a href="https://github.com/microsoft/TypeScript"><img src="assets/stack/typescript.svg" height="32" alt="TypeScript" /></a>
  <a href="https://github.com/python/cpython"><img src="assets/stack/python.svg" height="32" alt="Python" /></a>
  <a href="https://react.dev/"><img src="assets/stack/react.svg" height="32" alt="React" /></a>
  <a href="https://github.com/nodejs/node"><img src="assets/stack/node.svg" height="32" alt="Node.js" /></a>
  <a href="https://github.com/electron/electron"><img src="assets/stack/electron.svg" height="32" alt="Electron" /></a>
</p>

<p>
  <a href="https://github.com/openai/codex"><img src="assets/stack/codex.svg" height="32" alt="Codex" /></a>
  <a href="https://github.com/earendil-works/pi"><img src="assets/stack/pi.svg" height="32" alt="Pi" /></a>
  <a href="https://github.com/NousResearch/hermes-agent"><img src="assets/stack/hermes.svg" height="32" alt="Hermes" /></a>
  <a href="https://github.com/howdeploy/CanvasTTY"><img src="assets/stack/canvastty.svg" height="32" alt="CanvasTTY" /></a>
</p>

<br />

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/animations/pixel-noir-footer-poster.png" />
  <img src="assets/animations/pixel-noir-footer.gif" alt="Pixel noir: рабочий стол с терминалом, очками и шахматами; мигающий курсор и мягкий блик на линзах" width="100%" />
</picture>
