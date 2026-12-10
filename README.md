<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
  <img src="assets/hero-light.svg" alt="Siddharth Pandalai, Senior Android Engineer. Production work at Dice.tech, the Kotlin Multiplatform core extracted from it, the four apps that core carries, and what was published in the open." width="1000"/>
</picture>

Senior Android and Kotlin Multiplatform engineer, five years in Kotlin, now aiming at Lead and Principal roles. Since April 2026 I am Founding Engineer and Tech Lead at **Neev Technologies**, building ERP systems on ERPNext and Frappe. Before that, from June 2023 to October 2026, I was the technical owner and Product Owner of the Android platform at [Dice.tech](https://dice.tech/): ~964k lines, 772k of them Kotlin, serving **50,000+ MAU** and **22,000+ DAU**.

[Portfolio](https://siddharth-pandalai.vercel.app) &nbsp;·&nbsp; [Interactive CV](https://siddharth-pandalai.vercel.app/resume) &nbsp;·&nbsp; [Hire me](https://siddharth-pandalai.vercel.app/hire) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/siddharth-pandalai)

**85%** crash reduction &nbsp;·&nbsp; GPS **50% to 95%** &nbsp;·&nbsp; **~87%** of the UI layer on Compose &nbsp;·&nbsp; AES-256 Keystore, SSL pinning across **9 domains**, built to VAPT readiness

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lanes-dark.svg" />
  <img src="assets/lanes-light.svg" alt="Four lanes of activity by month since 2019: work delivered, open source merged, writing published, chess played" width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/now-dark.svg" />
  <img src="assets/now-light.svg" alt="The most recent push in each of twelve repositories, with commit subjects" width="100%" />
</picture>

---

Everything below is drawn by a generator from a real source, and every generator
has a deadline. If one dies, a job opens itself an issue and the badge goes red.
The three panels after this one are that machinery, in public.

<details>
<summary><b>Live status board</b> &nbsp;·&nbsp; 11 jobs and datasets tracked, each against its own deadline</summary>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/board-dark.svg" />
  <img src="assets/board-light.svg" alt="Live status board of every scheduled job and generated dataset, with state and age against its SLA" width="100%" />
</picture>

This profile has been red three times, and each time the tests stayed green.
That is why the board grades against a deadline rather than a pass or fail, and
why it is published rather than kept in a dashboard only I look at.

A separate board tracks cv-siddharth's own generated datasets against their
SLA: [/ops](https://siddharth-pandalai.vercel.app/ops). The two are not merged; this
board watches the account, that one watches the portfolio repo.

</details>

<details>
<summary><b>Incident ledger</b> &nbsp;·&nbsp; 7 recorded, 0 open, mean time to fix 1.1 days, worst 8</summary>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ledger-dark.svg" />
  <img src="assets/ledger-light.svg" alt="Incident ledger: seven recorded incidents with cause, fix and days to resolution" width="100%" />
</picture>

Including the eight days a daily job was red because a dash sweep silently
killed a regex, and the day this profile was caught reporting nine
of its own merged pull requests when the real figure was twenty four. Publishing the mean time to fix is the only part of a
status page that costs anything to be honest about.

</details>

## The fleet I shipped

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/fleet-dark.svg" />
  <img src="assets/fleet-light.svg" alt="White-label client apps by the year each last shipped: 89 still live and 84 delisted, out of 173 that reached the Play Store" width="100%" />
</picture>

At Jugnoo I built the per-tenant flavour system, one build config and one set of
resource overlays, that let a client app ship without forking the codebase. The
interesting number is not the total, it is the shape: apps launched under that
system are still being updated years later. [See the fleet](https://siddharth-pandalai.vercel.app/shipped),
checked against the Play Store and Internet Archive crawls rather than memory.

## The KMP family

Nothing became a library until a second consumer needed the same logic.

- [**kmp-toolkit**](https://github.com/darkpandawarrior/kmp-toolkit): 52 modules. Typed `Result`, an MVI core, an offline outbox and sync engine, network, security, on-device AI behind one seam, a 20-provider payment abstraction. Apache-2.0. The `field-ops` sample runs the outbox end to end.
- [**kmp-build-logic**](https://github.com/darkpandawarrior/kmp-build-logic): 18 authored convention plugins, vendored by `includeBuild` across five repos, so a version bump happens once.
- [**kmp-app-template**](https://github.com/darkpandawarrior/kmp-app-template): the app shape the toolkit slots into, buildable on day one.

<details>
<summary><b>Dependency graph</b> &nbsp;·&nbsp; 52 modules, 70 internal edges, layered by computed depth</summary>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/modules-dark.svg" />
  <img src="assets/modules-light.svg" alt="kmp-toolkit dependency graph: 52 modules and 70 internal dependencies, laid out by computed dependency depth" width="100%" />
</picture>

Parsed from `settings.gradle.kts` and each module's build file. The columns are
dependency depth computed from the edges, so the layering is a measurement of
the architecture rather than a drawing of it.

</details>

<details>
<summary><b>Writing provenance</b> &nbsp;·&nbsp; 17 lessons, ten of them out of a single project</summary>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/provenance-dark.svg" />
  <img src="assets/provenance-light.svg" alt="Provenance graph: 17 written lessons traced back to the production systems they came from" width="100%" />
</picture>

"Engineer who writes" is a claim anyone can make. The edge is the interesting
part: ten of these came out of Doori alone. That is not a blog, it is one
project that produced ten things worth writing down.

</details>

## Shipped and checkable

Apps with a public store listing: [Dice Employee HQ](https://play.google.com/store/apps/details?id=io.eka.ekav2), where I took the rating from 1.6 stars on 67 reviews to 4.5 on 27,300, and [Jugnoo](https://play.google.com/store/apps/details?id=product.clicklabs.jugnoo), where I worked on the rider and driver apps and the white-label system behind 150+ client apps. The rest of this page is built the same way: a figure you can click and count.

## What I do

One platform, seen at different layers. Depth is behind the links.

| Lane | The proof | The number |
|---|---|---|
| **Android at scale** | Dice platform: GPS pipeline, Compose migration, crash and concurrency work, security hardening | 50k MAU, 85% fewer crashes |
| **Platform ownership** | Jugnoo's white-label estate and the automation that shipped it | 173 apps on Play, 80% less delivery time |
| **Platform and agentic** | ERP systems at Neev Technologies on one ERPNext and Frappe platform forked per client. I wrote the AI assistant layer, and every capability ships off by default with a test that proves it | 502 of 857 PRs merged across six repos |
| **Agent harness** | A private repo that holds the AI layer for three coding CLIs: shared skills, agents, hooks, a swarm bus, cross-lab verification and a claim audit that checks every public line about my work | 484 PRs merged in about five months |
| **Libraries and build** | [kmp-toolkit](https://github.com/darkpandawarrior/kmp-toolkit), [kmp-build-logic](https://github.com/darkpandawarrior/kmp-build-logic), [kmp-app-template](https://github.com/darkpandawarrior/kmp-app-template) | 52 modules, 18 plugins |
| **Tooling** | The generators that draw this page, and the guards that fail when their data ages | every figure machine-checked |
| **Writing and games** | [The Loopdown](https://github.com/darkpandawarrior/the-loopdown), [Gaddi](https://github.com/darkpandawarrior/Gaddi) | one war story, four platforms |

<details>
<summary><b>Everything else I maintain</b> &nbsp;·&nbsp; nine repositories, one line each</summary>

<br/>

| Repo | What it is | Its number |
|---|---|---|
| [Doori](https://github.com/darkpandawarrior/Doori) | Mileage and trip tracking, offline-first, Ktor backend | 54 modules, 5 platforms |
| [Trove](https://github.com/darkpandawarrior/Trove) | Find GitHub repositories, keep the ones you want and read them with no connection. Rebuilt in December 2026 from a 2023 Android prototype | Android, iOS, Desktop, Web |
| [PaymentsLab-KMP](https://github.com/darkpandawarrior/PaymentsLab-KMP) | Every payment gateway behind one abstraction, each transaction's lifecycle visible | 50 modules |
| [Gaddi](https://github.com/darkpandawarrior/Gaddi) | Bluffing card game, ISMCTS and LLM opponents on a byte-for-byte deterministic engine | Android, iOS, Desktop, Web |
| [cv-siddharth](https://github.com/darkpandawarrior/cv-siddharth) | This portfolio: React 19, multi-provider LLM chat, and the generator farm behind every number | test count gated, not hand-typed |
| [cv-siddharth-kmp](https://github.com/darkpandawarrior/cv-siddharth-kmp) | The same portfolio in one Kotlin `commonMain`, rendering to Wasm, Desktop, Android, iOS | near dependency-free |
| **Candidai** [(case study)](https://siddharth-pandalai.vercel.app/project/candidai) | Local-first AI career-intelligence dashboard: resume onboarding, reverse-ATS discovery (167 providers), evidence-based fit scoring. Built on the open-source [career-ops](https://github.com/career-ops-hq/career-ops) engine. Private while v1 lands | case study is public |
| [The Loopdown](https://github.com/darkpandawarrior/the-loopdown) | One war story from a real project, adapted to four platforms | 4 channels |
| [SINC-P](https://github.com/darkpandawarrior/SINC-P) | Statutory student grievance redressal, UGC 2023 compliant, with an SLA clock | compliance-cited |

</details>

## Open source

**34 merged PRs** to [career-ops](https://github.com/career-ops-hq/career-ops) (⭐87k+): two new ATS providers ([BambooHR](https://github.com/career-ops-hq/career-ops/pull/1141), [Breezy HR](https://github.com/career-ops-hq/career-ops/pull/1185)), a [dashboard status-cell fix](https://github.com/career-ops-hq/career-ops/pull/1186) and an [agent-inbox feature](https://github.com/career-ops-hq/career-ops/pull/1472).

Elsewhere: two merged pull requests in the Kotlin Multiplatform project template of the Mifos Initiative (openMF), more work in review there, and two open pull requests in Stably's Orca.

Most of the rest are correctness fixes, each with a reproduction and a regression test, and each the same class of bug: code that reports success while doing the wrong thing. Non-Latin company names [collapsing into one and deleting a tracked application](https://github.com/career-ops-hq/career-ops/pull/2587). `$`-patterns in CV text [splicing the template into the resume](https://github.com/career-ops-hq/career-ops/pull/2588) at exit 0. A date filter [silently ignored in its `--flag=value` form](https://github.com/career-ops-hq/career-ops/pull/2589).

**Stack:** Kotlin · Jetpack Compose · Compose Multiplatform · Coroutines and Flow · Koin and Hilt · Room and DataStore · Ktor · WorkManager · Gradle convention plugins
**Architecture:** MVVM and Clean Architecture · MVI unidirectional state · offline-first · multi-module

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/darkpandawarrior/darkpandawarrior/output/github-contribution-grid-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/darkpandawarrior/darkpandawarrior/output/github-contribution-grid-snake.svg" alt="Contribution snake animation" width="100%" />
</picture>

## Connect

[Interactive CV and resume](https://siddharth-pandalai.vercel.app/resume), [LinkedIn](https://linkedin.com/in/siddharth-pandalai), [email](mailto:siddharthpandalai990@gmail.com), [Medium](https://medium.com/@siddharthpandalai990), [Stack Overflow](https://stackoverflow.com/users/12678663/siddharth-pandalai).

---

<div align="center"><sub>Avid reader, chess player, and connoisseur of puns and coffee.</sub></div>
