# Teo | Nexcore

I build AI agent infrastructure, open-source developer tools and automation for business workflows.

**[Sky](https://github.com/teo-nex/Sky)** lets your coding agent hand off a task over MCP and get back a patch with check results. Your main agent stays in control.

**[Download Sky 5.0.10](https://github.com/teo-nex/Sky/releases/latest)** · [Установка Sky](https://github.com/teo-nex/Sky/blob/main/docs/QUICKSTART.ru.md) · **[Work with me](#work-with-me)** · [Русский](#русский)

- **CanvasTTY:** Core contributor to terminal customization, [native Codex orchestration](https://github.com/howdeploy/CanvasTTY/pull/32), [Even G2 agent control](https://github.com/howdeploy/CanvasTTY/pull/50) and [CanvasLink Android](https://github.com/howdeploy/CanvasTTY/pull/166). [23 directly merged PRs](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ateo-nex+repo%3Ahowdeploy%2FCanvasTTY).
- **Hermes Agent:** [My safe rollback fix shipped via a maintainer PR](https://github.com/NousResearch/hermes-agent/pull/161837). It keeps unrelated edits intact during rollback.
- **Storytold:** Contributions to shared geometry, photo warping, animation interpolation, audio metering and video editing. [See the upstream changes](#storytold).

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
| [**Sky**](https://github.com/teo-nex/Sky) | Rust harness for scoped MCP delegation, isolated worker sessions, model routing, check results, cancellation and repeated-verification failure handling. | Creator · Open source · [Beta 5.0.10](https://github.com/teo-nex/Sky/releases/latest) |
| [**CanvasTTY**](https://github.com/howdeploy/CanvasTTY) | Customization and animated terminal profiles, native Codex orchestration, CanvasLink Android and Even G2 on an AI-agent desktop. | Core contributor · [v2.2.2](https://github.com/howdeploy/CanvasTTY/releases/tag/v2.2.2) |
| [**TeoBench**](https://github.com/teo-nex/TeoBench) | Open model-reasoning benchmark with a 30-task Easy tier, [regraded community studies](https://github.com/teo-nex/TeoBench/tree/main/Easy-Bench/studies) and [isolated inference trials](https://github.com/teo-nex/TeoBench/blob/main/docs/ISOLATED_INFERENCE.md), including [subscription runs independent of Codex CLI and Pi](https://github.com/teo-nex/TeoBench/pull/15), and a [separately graded event-timeline task](https://github.com/teo-nex/TeoBench/pull/18). | Maintainer · Open source |
| [**Jev**](https://github.com/teo-nex/jev-codex-harness) | [Per-model reasoning profiles](https://github.com/teo-nex/jev-codex-harness/pull/4) for Codex, [coding workers on macOS, Linux and Windows](https://github.com/teo-nex/jev-codex-harness/pull/6) and [model-independent idle compaction](https://github.com/teo-nex/jev-codex-harness/pull/10). | Maintainer · Public alpha |
| [**TeoGravity**](https://github.com/teo-nex/TeoGravity) | Installs and launches the official Google Antigravity CLI on macOS and Linux through a user-owned VPS, with instructions for agent-assisted setup. | Maintainer · Open source |
| **Sky SaaS** | A larger multi-agent orchestration system built around Sky, with a parent harness coordinating workers. | Creator · In development |

<details>
<summary>More projects · Even G2 apps & CanvasTTY tools</summary>

- [**NEXCORE Focus**](https://github.com/teo-nex/nexcore-focus) — tasks, focus timers and local Russian/English dictation for Even G2 and its phone companion. Source beta; installed-device dictation checks remain open. Based in part on [My Pomodoro](https://github.com/tarumzu/my-pomodoro-even-g2).
- [**NEXCORE Ticker**](https://github.com/teo-nex/NEXCORE-Markets) — shared crypto/US-stock watchlists and charts for phone and Even G2. Local beta, built on [Crypto Ticker](https://github.com/ARNLTony/even-g2-crypto-ticker) with original attribution preserved.
- [**Canvas Player**](https://github.com/teo-nex/canvastty-plugin-player) — a CanvasTTY integration of the existing music.deploychan.webcam player, opened as a canvas card beside terminals. Original player and media credits are preserved.
- [**CanvasTTY design kit**](https://github.com/teo-nex/CanvasTTY-design-for-agents) — an agent-readable guide and reference kit for creating installable pixel themes.

</details>

**Sky in numbers:** In the [5.0.8 RC4 prepared benchmark](https://github.com/teo-nex/Sky/blob/v0.1.0-beta.5.0.8/docs/RESULTS.md), both solo Codex and Sky passed 48/48 runs. Estimated total API cost fell 74.44% ($1.84 → $0.47, parent and worker included), while summed elapsed time rose 18.51%. The tasks were familiar synthetic regression cases; these are benchmark estimates, not production savings or a 5.0.10 measurement. The [5.0.10 release](https://github.com/teo-nex/Sky/releases/tag/v0.1.0-beta.5.0.10) adds optional source-prefix reuse and stops repetitive failing checks.

## Open-source contributions

As of 28 Dec 2026, I’ve submitted [**105 public pull requests**](https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3Ateo-nex+-user%3Ateo-nex) to 20 repositories outside my account. [**41 merged**](https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3Ateo-nex+-user%3Ateo-nex+is%3Amerged), [**44 are open**](https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3Ateo-nex+-user%3Ateo-nex+is%3Aopen) and 20 closed without a direct merge. The 41 include one PR to a Hermes Agent contributor fork. I track work adopted through other authors’ PRs separately.

### CanvasTTY

[**23 directly merged PRs**](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Ateo-nex+repo%3Ahowdeploy%2FCanvasTTY) spanning agent control, smart glasses, Android, desktop reliability and collaboration.

- **Canvas 2.0** — built the Living Forge animated theme, Home customization and file previews, and added shared Duo workspaces with connection diagnostics. [Merged #207](https://github.com/howdeploy/CanvasTTY/pull/207). Expanded the bundled collection to six animated themes: Living Forge, Kisa Nocturne, Teo Kurohane, Steampunk Airship, Brutalist Monolith and Cyberpunk Noodle Bar. Each has nine terminal variants across three detail levels and three activity states. Added full-profile previews and a compact Duo dialog. [Merged #208](https://github.com/howdeploy/CanvasTTY/pull/208). Follow-up merges refined the Noodle Bar lantern animation and added Duo guest access to host folders, terminal ownership labels and shared theme assets. [#210](https://github.com/howdeploy/CanvasTTY/pull/210) · [#211](https://github.com/howdeploy/CanvasTTY/pull/211).
- **Even G2** — terminal output and AI-agent control through the glasses HUD, local voice dictation, session creation and local pairing. [Merged #50](https://github.com/howdeploy/CanvasTTY/pull/50).
- **CanvasLink** — the original Android/desktop integration for streamed window video, touch control, terminal input and encrypted local pairing. [Merged #166](https://github.com/howdeploy/CanvasTTY/pull/166); the maintainer's [integration #168](https://github.com/howdeploy/CanvasTTY/pull/168) credits that work and documents subsequent UI, networking and release changes. [Earlier community alpha](https://github.com/teo-nex/CanvasLink) · [Current CanvasTTY release](https://github.com/howdeploy/CanvasTTY/releases/tag/v2.2.2).
- **Agent workflow & reliability** — [Codex orchestration #32](https://github.com/howdeploy/CanvasTTY/pull/32), [conversation restore #80](https://github.com/howdeploy/CanvasTTY/pull/80), [pixel themes #98](https://github.com/howdeploy/CanvasTTY/pull/98), [macOS PTY fixes #140](https://github.com/howdeploy/CanvasTTY/pull/140) and [terminal lifecycle #171](https://github.com/howdeploy/CanvasTTY/pull/171).

<details>
<summary>CanvasTTY · all 23 directly merged PRs</summary>

- **Agent control:** [Codex orchestration CLI and skill #32](https://github.com/howdeploy/CanvasTTY/pull/32); [per-card Codex conversation restore #80](https://github.com/howdeploy/CanvasTTY/pull/80).
- **Even G2:** [full glasses integration #50](https://github.com/howdeploy/CanvasTTY/pull/50); [device-scoped transport keys #54](https://github.com/howdeploy/CanvasTTY/pull/54); [explicit answer-capture grant #55](https://github.com/howdeploy/CanvasTTY/pull/55); [local-network settings layout #56](https://github.com/howdeploy/CanvasTTY/pull/56).
- **Desktop reliability:** [browser viewport errors #33](https://github.com/howdeploy/CanvasTTY/pull/33); [settings write safety #58](https://github.com/howdeploy/CanvasTTY/pull/58); [sticky-note scrolling #59](https://github.com/howdeploy/CanvasTTY/pull/59); [near-Home terminal placement #76](https://github.com/howdeploy/CanvasTTY/pull/76).
- **Terminal presentation:** [pixel terminal skins and agent theme packs #98](https://github.com/howdeploy/CanvasTTY/pull/98).
- **Browser zoom:** [native viewport and input coordinates at non-default UI zoom #165](https://github.com/howdeploy/CanvasTTY/pull/165).
- **macOS:** [PTY descriptor leak fix #140](https://github.com/howdeploy/CanvasTTY/pull/140); [terminal lifecycle, resilient shutdown, compressed usage history and report layout #171](https://github.com/howdeploy/CanvasTTY/pull/171).
- **Android:** [CanvasLink LAN window control #166](https://github.com/howdeploy/CanvasTTY/pull/166).
- **Canvas 2.0:** [Living Forge, Home tools and shared Duo #207](https://github.com/howdeploy/CanvasTTY/pull/207); [theme profiles and compact Duo dialog #208](https://github.com/howdeploy/CanvasTTY/pull/208); [Noodle Bar lantern animation #210](https://github.com/howdeploy/CanvasTTY/pull/210); [Duo guest workspace and shared themes #211](https://github.com/howdeploy/CanvasTTY/pull/211).
- **December follow-ups:** [CanvasLink settings and tablet controls #227](https://github.com/howdeploy/CanvasTTY/pull/227); [trailing spaces in project paths #228](https://github.com/howdeploy/CanvasTTY/pull/228); [private state, isolated launches, Duo and file previews #237](https://github.com/howdeploy/CanvasTTY/pull/237); [embedded APNG in Markdown previews #241](https://github.com/howdeploy/CanvasTTY/pull/241).

</details>

The maintainer confirmed that all ten commits from the [#216 audit fixes](https://github.com/howdeploy/CanvasTTY/pull/216) [shipped in v2.0.0-beta](https://github.com/howdeploy/CanvasTTY/pull/216#issuecomment-7398178544). The PR itself was closed, not merged. [CanvasTTY v2.2.2](https://github.com/howdeploy/CanvasTTY/releases/tag/v2.2.2) credits four recent contributions: #227 (Android controls), #228 (project-path whitespace), #237 (security boundaries), and #241 (APNG previews).

### Hermes Agent

[**21 submitted PRs**](https://github.com/pulls?q=is%3Apr+author%3Ateo-nex+repo%3ANousResearch%2Fhermes-agent) covering CLI behavior, file tools, MCP, schema validation, streaming, gateway and Desktop state.

**7 credited commits in `main`** across five fixes incorporated through maintainer PRs:

- **Checkpoint rollback:** preserves user edits when a restored filename contains pattern characters. [Original #139480](https://github.com/NousResearch/hermes-agent/pull/139480) · [Merged #161837](https://github.com/NousResearch/hermes-agent/pull/161837).
- **Desktop:** separates saved session tabs by backend connection and profile, restoring the correct tab set when switching between local and remote backends. [Adopted from #121983 through #126182](https://github.com/NousResearch/hermes-agent/pull/126182).
- **Mixture of Agents:** handles non-finite fan-out cadence and temperature settings. [Merged #111355](https://github.com/NousResearch/hermes-agent/pull/111355).
- **Cron:** compares due times correctly when clocks go back. [Merged #120314](https://github.com/NousResearch/hermes-agent/pull/120314).
- **Slack:** preserves allowed bot posts and Canvas mentions. [Merged in a contributor fork #13](https://github.com/liuhao1024/hermes-agent/pull/13). [Merged #111411](https://github.com/NousResearch/hermes-agent/pull/111411).

[15 PRs are open](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3Ateo-nex+repo%3ANousResearch%2Fhermes-agent), including fixes for [profile-scoped plugin discovery](https://github.com/NousResearch/hermes-agent/pull/139484), [literal backslashes in file edits](https://github.com/NousResearch/hermes-agent/pull/119709) and [code blocks in speech output](https://github.com/NousResearch/hermes-agent/pull/112329).

### DSH Hermes Memory

[**Merged #3**](https://github.com/isheng-eqi/dsh-hermes-memory/pull/3) — prevented stale memory-panel edits and deletions from changing a different entry. Added regression coverage for static and dynamic modes. [**Merged #32**](https://github.com/isheng-eqi/dsh-hermes-memory/pull/32) — rejects impossible cutoff dates such as February 30 instead of silently compacting records against a later date.

### AI-Unlocker (community project)

[Open PR #73](https://github.com/confeden/AI-Unlocker/pull/73) protects local settings files and rejects HTTPS proxy URLs when the connection would use plain TCP.

### Firecrawl

Four PRs are open. [#6186](https://github.com/firecrawl/firecrawl/pull/6186) keeps superscripts distinct from ordinary digits. [#6187](https://github.com/firecrawl/firecrawl/pull/6187) adds a bilingual paragraph layout to the HTML renderer. [#6258](https://github.com/firecrawl/firecrawl/pull/6258) preserves literal backticks inside code blocks and [#6260](https://github.com/firecrawl/firecrawl/pull/6260) keeps list markers literal in Markdown output.

### Paperclip

Two open PRs improve issue lists. [#23483](https://github.com/paperclipai/paperclip/pull/23483) keeps empty date ranges out of the filter count and [#23484](https://github.com/paperclipai/paperclip/pull/23484) lets each sort key use its own direction. Two more address Markdown parsing, covering [tab stops after list markers](https://github.com/paperclipai/paperclip/pull/24070) and [blockquotes after fenced code in lists](https://github.com/paperclipai/paperclip/pull/24087).

### OpenClaw

My four open PRs cover [trailing backslashes in bold labels](https://github.com/openclaw/openclaw/pull/210692), [a helper for previewing Discord message chunks](https://github.com/openclaw/openclaw/pull/210693), [one-based numbering for unnamed table columns](https://github.com/openclaw/openclaw/pull/214601) and [rounding compact token counts to 1B instead of 1000M](https://github.com/openclaw/openclaw/pull/233690).

### Storytold

[**15 of my PRs merged**](https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3Ateo-nex+-user%3Ateo-nex+is%3Amerged+org%3Astorytold) across nine projects. [**16 remain open**](https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3Ateo-nex+-user%3Ateo-nex+is%3Aopen+org%3Astorytold).

| Project | Merged into upstream | Open PRs |
| --- | --- | --- |
| SoundCraft | [Peak meter release timing #2117](https://github.com/storytold/soundcraft/pull/2117) · [High notes in Audio as MIDI #2116](https://github.com/storytold/soundcraft/pull/2116) · [MIDI routing documentation #4102](https://github.com/storytold/soundcraft/pull/4102) | [YIN pitch detection at lag boundaries #2260](https://github.com/storytold/soundcraft/pull/2260) |
| LightCraft | [HDR histogram counts and resampling #5010](https://github.com/storytold/lightcraft/pull/5010) · [Cull benchmark size validation #5195](https://github.com/storytold/lightcraft/pull/5195) · [Locked crop drags #5196](https://github.com/storytold/lightcraft/pull/5196) · [Trailing spaces in ICC profile filenames #7086](https://github.com/storytold/lightcraft/pull/7086) | [Empty mask groups #5011](https://github.com/storytold/lightcraft/pull/5011) · [Preset field selection #5012](https://github.com/storytold/lightcraft/pull/5012) · [Black borders in HDR exposure estimates #7075](https://github.com/storytold/lightcraft/pull/7075) |
| FilmCraft | [Timeline hits at clip edges #5622](https://github.com/storytold/filmcraft/pull/5622) · [Overlapping transcript words #6151](https://github.com/storytold/filmcraft/pull/6151) (carried from [#5613](https://github.com/storytold/filmcraft/pull/5613)) | [Source timecode and sample counts #5445](https://github.com/storytold/filmcraft/pull/5445) · [Empty source monitor #5446](https://github.com/storytold/filmcraft/pull/5446) · [Edit duration targets #5447](https://github.com/storytold/filmcraft/pull/5447) · [Resampled audio tails #7237](https://github.com/storytold/filmcraft/pull/7237) |
| EffectCraft | [Path interpolation during easing overshoot #4512](https://github.com/storytold/effectcraft/pull/4512) | [Zero-width YUV and mono downmix #4356](https://github.com/storytold/effectcraft/pull/4356) · [Duplicate vertices at trim boundaries #5779](https://github.com/storytold/effectcraft/pull/5779) |
| LoopCraft | [Inverse FFT scaling in reused buffers #607](https://github.com/storytold/loopcraft/pull/607) | — |
| AutoCraft | [Moved lines in automatic merge limits #2278](https://github.com/storytold/autocraft/pull/2278) · [Avoiding duplicate worker wakeups #2279](https://github.com/storytold/autocraft/pull/2279) | — |
| DeckCraft | [Exact end times for repeated animations #3301](https://github.com/storytold/deckcraft/pull/3301) | — |
| PhotoCraft | [Collinear overshoot in warped paths #21608](https://github.com/storytold/photocraft/pull/21608) | [Short gradient handles #19067](https://github.com/storytold/photocraft/pull/19067) · [Gradient geometry across frames #19068](https://github.com/storytold/photocraft/pull/19068) |
| craft-libs | [Curve derivatives for arc-length tangents #7330](https://github.com/storytold/craft-libs/pull/7330) | — |
| VectorCraft | — | [Artboard spacing between locked anchors #10557](https://github.com/storytold/vectorcraft/pull/10557) · [Shortest decimal ties in script keys #11142](https://github.com/storytold/vectorcraft/pull/11142) |
| ArtCraft | — | [Unknown image references in prompts #3235](https://github.com/storytold/artcraft/pull/3235) |
| GridCraft | — | [Active cell in a shrinking selection #6012](https://github.com/storytold/gridcraft/pull/6012) |

<details>
<summary>Related and closed proposals</summary>

- The VectorCraft tangent fix [#11138](https://github.com/storytold/vectorcraft/pull/11138) landed in the shared library through [craft-libs #7330](https://github.com/storytold/craft-libs/pull/7330). The guide alignment proposal [#10556](https://github.com/storytold/vectorcraft/pull/10556) was superseded by [#13017](https://github.com/storytold/vectorcraft/pull/13017).
- I closed the SoundCraft [surround panner proposal #2024](https://github.com/storytold/soundcraft/pull/2024) after the project [moved the panner into a shared library](https://github.com/storytold/soundcraft/pull/3897).
- EffectCraft proposals [#4357](https://github.com/storytold/effectcraft/pull/4357) and [#4358](https://github.com/storytold/effectcraft/pull/4358) closed without merging.

</details>

<sub>PR counts checked on 28 Dec 2026. Each direct merge counts once.</sub>

## English

I created **Sky** and **Jev Codex Harness**, maintain **TeoBench**, and contribute to **CanvasTTY**, **Hermes Agent** and **Storytold**. I focus on model routing, reliable agent runtimes, scoped tool access, reproducible benchmarks and developer interfaces.

## Русский

Разрабатываю инфраструктуру ИИ-агентов, инструменты для разработчиков и автоматизацию бизнес-процессов.

- **[Sky](https://github.com/teo-nex/Sky)** отдаёт отдельную задачу воркеру по MCP и возвращает патч с результатами проверок. Главный агент остаётся на месте. [Установка на русском](https://github.com/teo-nex/Sky/blob/main/docs/QUICKSTART.ru.md).
- **CanvasTTY:** 23 напрямую смерженных PR, включая систему кастомизации терминалов, [оркестрацию Codex](https://github.com/howdeploy/CanvasTTY/pull/32), [CanvasLink](https://github.com/howdeploy/CanvasTTY/pull/166) и [Even G2](https://github.com/howdeploy/CanvasTTY/pull/50).
- В **Hermes Agent** мой [патч для безопасного отката](https://github.com/NousResearch/hermes-agent/pull/161837) вошёл в PR мейнтейнера. В **Storytold** приняли [15 моих PR](#storytold), включая исправления [высоких нот при конвертации аудио в MIDI](https://github.com/storytold/soundcraft/pull/2116) и [времени завершения повторяющихся анимаций](https://github.com/storytold/deckcraft/pull/3301).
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
