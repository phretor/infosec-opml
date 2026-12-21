# Changelog

## 2026-12-21

### Added
- Al Jazeera – Breaking News, World News and Video from Al Jazeera (25 🌍 World, EU & Wires)
- BBC News (25 🌍 World, EU & Wires)
- DER SPIEGEL - International (25 🌍 World, EU & Wires)
- Deutsche Welle (25 🌍 World, EU & Wires)
- EUobserver (25 🌍 World, EU & Wires)
- European Council on Foreign Relations (25 🌍 World, EU & Wires)
- Finance & economics (25 🌍 World, EU & Wires)
- Foreign Policy (25 🌍 World, EU & Wires)
- International homepage (25 🌍 World, EU & Wires)
- Latest News From Euronews | Euronews RSS (25 🌍 World, EU & Wires)
- Le Monde.fr - Actualités et Infos en France et dans le monde (25 🌍 World, EU & Wires)
- NPR Topics: World (25 🌍 World, EU & Wires)
- NYT > World News (25 🌍 World, EU & Wires)
- POLITICO (25 🌍 World, EU & Wires)
- World news | The Guardian (25 🌍 World, EU & Wires)
- Corriere.it - Homepage (26 🇮🇹 Italy)
- Corriere.it - Politica (26 🇮🇹 Italy)
- Il Post (26 🇮🇹 Italy)
- Il Sole 24 ORE - Finanza (26 🇮🇹 Italy)
- Il Sole 24 ORE - Homepage (26 🇮🇹 Italy)
- Il Sole 24 ORE - Italia (26 🇮🇹 Italy)
- Primo piano ANSA - ANSA.it (26 🇮🇹 Italy)
- RSS di Economia  - ANSA.it (26 🇮🇹 Italy)
- RSS di Mondo  - ANSA.it (26 🇮🇹 Italy)
- RSS di Politica  - ANSA.it (26 🇮🇹 Italy)

### Net result
- 840 feeds across 26 nonempty flat folders

## 2026-12-15

### Added
- AWS Machine Learning Blog (22 💻 Tech, AI & Science)
- Ai2 (22 💻 Tech, AI & Science)
- Apple Machine Learning Research (22 💻 Tech, AI & Science)
- Google DeepMind (22 💻 Tech, AI & Science)
- Google Research (22 💻 Tech, AI & Science)
- Microsoft Research (22 💻 Tech, AI & Science)
- Mistral AI (22 💻 Tech, AI & Science)
- NVIDIA Blog (22 💻 Tech, AI & Science)

### Net result
- 815 feeds across 24 nonempty flat folders

## 2026-12-08

### Added
- Zeront - Vulnerability Radar by SecuScan (01 🚨 Alerts & Advisories)

### Net result
- 807 feeds across 24 nonempty flat folders

## 2026-12-07

### Added
- The Elec (22 💻 Tech, AI & Science)

### Net result
- 806 feeds across 24 nonempty flat folders

## 2026-12-06

### Added
- Linux kernel CVE announcements (01 🚨 Alerts & Advisories)
- Matthew Garrett's Blog (03 🔐 Platform, Firmware & RoT)
- Semiconductor Engineering - Security (03 🔐 Platform, Firmware & RoT)
- AI as Normal Technology (22 💻 Tech, AI & Science)
- Ahead of AI (22 💻 Tech, AI & Science)
- Don't Worry About the Vase (22 💻 Tech, AI & Science)
- Dwarkesh Podcast (22 💻 Tech, AI & Science)
- Import AI (22 💻 Tech, AI & Science)
- Interconnects AI (22 💻 Tech, AI & Science)
- Latent Space (22 💻 Tech, AI & Science)
- Marcus on AI (22 💻 Tech, AI & Science)
- One Useful Thing (22 💻 Tech, AI & Science)
- SemiAnalysis (22 💻 Tech, AI & Science)
- Understanding AI (22 💻 Tech, AI & Science)

### Net result
- 805 feeds across 24 nonempty flat folders

## 2026-11-23

### Added
- AI News by Latent Space (22 💻 Tech, AI & Science)

### Net result
- 791 feeds across 24 nonempty flat folders

## 2026-11-23

### Added
- Darktrace Blog (07 🕵️ Threat Intel, Malware & Detection)
- Profero (07 🕵️ Threat Intel, Malware & Detection)
- Apple Security Research (16 🧪 Vendor, Labs & Advisory Feeds)
- Hunterbrook Investigations (17 💼 Business & Markets)

### Net result
- 790 feeds across 24 nonempty flat folders

## 2026-11-14

### Changed
- Replaced the applied one-time Miniflux maintenance plan with repoints for
  feeds that permanently redirect to a working RSS/Atom URL (rechecked
  2026-11-14) and deletions for Fox-IT, Conviso AppSec, and the duplicate
  ZDNet security URL. The surviving ZDNet entry points at the security feed
  rather than the general-news redirect. Dry-run names every entry that blocks
  an all-or-nothing apply. A second recheck added Carnal0wnage Blog (301 to
  the blog.carnal0wnage.com Atom feed; the https form returns 200) and Techmeme
  (301 to feed.xml; the https form returns valid RSS 200). Miniflux sync
  publishes the feed changes; this commit does not edit `feeds.xml`.
- `scripts/lint_opml.py`: duplicate `xmlUrl` detection normalizes scheme (`http`/`https`), host
  case, one leading `www.` host label, and a trailing slash (same comparison as
  `scripts.miniflux_push.url_key`, plus `www.` stripping; push and sync are unchanged). Those
  duplicates are errors. Two www-only aliases already in Miniflux (Claroty Team82,
  MalwareTech) stay warnings while their URL set is unchanged, so structural lint still passes
  `feeds.xml`; a contributor PR cannot delete them. Duplicate normalized `htmlUrl`s and
  cleartext `http://` `xmlUrl`s are warnings and do not change the exit code
- `pyproject.toml`: Ruff also selects E, F, B, UP, I, and SIM. Line length stays 100, including
  E501. `ruff` and `ty` stay advisory in `.github/workflows/pr-linting.yml`
- `.python-version`: 3.14 → 3.12, matching CI and Ruff `target-version = "py312"`

## 2026-11-09

### Removed
- Firmware  Security (03 🔐 Platform, Firmware & RoT)
- R0rt1z2 (08 ◀️ Reverse Engineering & DFIR)

### Net result
- 786 feeds across 24 nonempty flat folders

## 2026-11-09

### Changed
- Feed health probes URLs with bounded retries and validates RSS/Atom responses,
  including Brotli and feeds up to 16 MiB. Runner results are client-specific
  supplementary evidence; both CI checks are report-only. The authoritative
  in-cluster view requires an explicit Miniflux refresh and subsequent read;
  stale counters and unavailable refreshes never produce a verdict.
- Replaced the applied one-time Miniflux maintenance plan with deletions for
  R0rt1z2 (live 404; no replacement) and Firmware Security (domain parked for
  sale; no feed). The Miniflux sync will publish the resulting feed changes.

## 2026-11-01

### Added
- ICHI - Internet Cyber Health Index (07 🕵️ Threat Intel, Malware & Detection), first feed added
  through the merged PR-based feed-suggestion route

### Net result
- 788 feeds across 24 nonempty flat folders

## 2026-11-01

### Added
- Riccardo Ancarani - Red Team Adventures (05 ⚔️ Vulnerability & Exploit Research)
- Cyber-Threat.net (07 🕵️ Threat Intel, Malware & Detection)
- Exatrack (07 🕵️ Threat Intel, Malware & Detection)
- SentinelOne (07 🕵️ Threat Intel, Malware & Detection)
- haxrob (07 🕵️ Threat Intel, Malware & Detection)
- codeneverdies! (08 ◀️ Reverse Engineering & DFIR)
- Search Security Resources and Information from TechTarget (14 🗞️ Security News & Reporting)
- Jorenar --blog (22 💻 Tech, AI & Science)
- The Next Web (22 💻 Tech, AI & Science)

### Removed
- Comsecuris Security Research & Consulting (03 🔐 Platform, Firmware & RoT)
- Hakai (05 ⚔️ Vulnerability & Exploit Research)
- Project Zero (05 ⚔️ Vulnerability & Exploit Research)
- Project Zero (05 ⚔️ Vulnerability & Exploit Research)
- Riccardo Ancarani - Red Team Adventures (05 ⚔️ Vulnerability & Exploit Research)
- The Trail of Bits Blog (05 ⚔️ Vulnerability & Exploit Research)
- Legit Security Blog (06 🔗 Software Supply Chain & AppSec)
- SonarSource Blog (06 🔗 Software Supply Chain & AppSec)
- Wiz Blog | RSS feed (06 🔗 Software Supply Chain & AppSec)
- Exatrack (07 🕵️ Threat Intel, Malware & Detection)
- NVISO Labs (07 🕵️ Threat Intel, Malware & Detection)
- SentinelOne (07 🕵️ Threat Intel, Malware & Detection)
- WeLiveSecurity (07 🕵️ Threat Intel, Malware & Detection)
- haxrob (07 🕵️ Threat Intel, Malware & Detection)
- codeneverdies! (08 ◀️ Reverse Engineering & DFIR)
- Search Security Resources and Information from TechTarget (14 🗞️ Security News & Reporting)
- HADESS (15 ✍️ Independent Blogs & Commentary)
- MIT Technology Review (17 💼 Business & Markets)
- Jorenar --blog (22 💻 Tech, AI & Science)
- Jorenar --blog (22 💻 Tech, AI & Science)
- The Next Web (22 💻 Tech, AI & Science)

### Net result
- 787 feeds across 24 nonempty flat folders

## 2026-11-01

### Added
- Dispatch-only Miniflux feed maintenance with read-only dry run by default and
  two-input apply guard; repairs verified moved URLs, duplicate aliases, and
  defunct feeds only after review of the action list
- Exact-URL, bot-challenge/403-only health exceptions for five independently
  verified feeds Miniflux cannot fetch; all other failures remain actionable

## 2026-10-31

### Added
- `scripts/miniflux_push.py` + `feeds-miniflux-push`: additive repo → Miniflux push. Subscribes
  Miniflux to feeds a merge added to `feeds.xml` (pre- vs post-merge diff) using only
  `GET /v1/categories`, `GET /v1/feeds`, and `POST /v1/feeds`; never removes, moves, renames, or
  edits feeds, never creates categories, skips feeds Miniflux already has, and refuses
  non-public URLs
- `scripts/check_additions.py` + `feeds-check-additions`, and the "Contributor PR only adds feeds"
  job in `pr-checks.yml`: rejects removed, moved, or edited feeds and feeds in new folders on
  every PR except the bot sync PR

### Changed
- `.github/workflows/miniflux-sync.yml`: also runs on pushes to `main` that change `feeds.xml`;
  a new `push` job (skipped for merges of the bot sync PR) runs `scripts.miniflux_push` before
  the sync, and the sync only runs after a successful push. Concurrency moved from the workflow
  to the `sync` job so queued pushes are never cancelled
- `CONTRIBUTING.md`, README, PR template, and issue templates: pull requests that add feeds to
  existing folders are now accepted; removals, moves, and fixes stay issue-driven
- `scripts/check_readme.py`: a `feeds.xml` folder missing from the README folder table is now a
  warning (GitHub annotation in CI) instead of an error; stale README rows and count mismatches
  still fail
- `scripts/check_feeds.py`: feeds over the error threshold whose Miniflux error is a temporary
  reachability failure (network/DNS error, timeout, HTTP 429, HTTP 5xx) are classified
  `unreachable` and no longer fail `--fail-on-dead`; a temporarily unreachable Miniflux API
  (network error, 429, 5xx) skips the check with a warning instead of failing
- `scripts/check_feeds.py`: new `--base-opml`; feeds missing from Miniflux that are new relative
  to that base are `pending`, not `dead`. The PR-checks health job passes the PR base `feeds.xml`

## 2026-10-09

### Added
- `.github/workflows/pr-checks.yml`: automated PR checks on every pull request to `main` —
  `xmllint` validity, `pytest`, OPML structural lint, `actionlint` + `zizmor` on workflow files,
  README-vs-OPML consistency (advisory), and Miniflux-API-backed feed health (advisory, skipped
  on fork PRs). Path-filtered to data/scripts/tests/project/workflow changes; concurrency
  cancels superseded runs; top-level empty permissions with per-job `contents: read`
- `.github/workflows/pr-linting.yml`: advisory `ruff check`, `ruff format --check`, and
  `ty check` on `scripts/` and `tests/`
- `scripts/lint_opml.py` + `feeds-lint-opml`: structural lint for `feeds.xml` enforcing flat
  folders, required leaf attributes (`xmlUrl`, `htmlUrl`, `text`, `title`, `type="rss"`), no
  duplicate `xmlUrl`, folder-name convention (`^NN <emoji> …`), and no feeds at `<body>` root
- `scripts/check_readme.py` + `feeds-check-readme`: verifies `README.md` feed count, folder
  count, and folder-name set match `feeds.xml`

### Changed
- `.github/workflows/miniflux-sync.yml`: scoped permissions per-job (least-privilege),
  documented each `permissions:` block, and annotated repo-level secret references so `zizmor`
  runs clean against the file
- `pyproject.toml`: added `ruff==0.16.10` and `ty==0.0.85` to dev extras; set
  `target-version = "py312"` on `[tool.ruff]`; added placeholder `[tool.ty]` block

## 2026-10-09

### Added
- Team82 Disclosure Dashboard (01 🚨 Alerts & Advisories)
- Daniel Miessler (02 📩 Curated Editions & Podcasts)
- Darknet Diaries (02 📩 Curated Editions & Podcasts)
- LWN.net (02 📩 Curated Editions & Podcasts)
- The CyberWire (02 📩 Curated Editions & Podcasts)
- Three Buddy Problem (02 📩 Curated Editions & Podcasts)
- What's in the SOSS? An OpenSSF Podcast (02 📩 Curated Editions & Podcasts)
- Blogs (03 🔐 Platform, Firmware & RoT)
- Bootlin (03 🔐 Platform, Firmware & RoT)
- ByteRay Blog (03 🔐 Platform, Firmware & RoT)
- CHIPS Alliance (03 🔐 Platform, Firmware & RoT)
- Confidential Computing Consortium (03 🔐 Platform, Firmware & RoT)
- Dark Mentor LLC (03 🔐 Platform, Firmware & RoT)
- Eclypsium | Supply Chain Security for the Modern Enterprise (03 🔐 Platform, Firmware & RoT)
- Impalabs Blog (03 🔐 Platform, Firmware & RoT)
- Low-level adventures (03 🔐 Platform, Firmware & RoT)
- Phoronix (03 🔐 Platform, Firmware & RoT)
- RISC-V International (03 🔐 Platform, Firmware & RoT)
- Resources RSS Feed | ONEKEY (03 🔐 Platform, Firmware & RoT)
- Satoshi’s notes (03 🔐 Platform, Firmware & RoT)
- White Knight Labs (03 🔐 Platform, Firmware & RoT)
- fred's notes (03 🔐 Platform, Firmware & RoT)
- lowRISC (03 🔐 Platform, Firmware & RoT)
- mutur4's GitHub repositories (03 🔐 Platform, Firmware & RoT)
- phi1010's blog (03 🔐 Platform, Firmware & RoT)
- Dale Peterson: ICS Security Catalyst (04 🏭 OT & ICS Security)
- ICS Advisories (04 🏭 OT & ICS Security)
- Kaspersky ICS CERT EN (English) (04 🏭 OT & ICS Security)
- OTbase (04 🏭 OT & ICS Security)
- SANS Internet Storm Center, InfoCON: green (04 🏭 OT & ICS Security)
- f0rw4rd (04 🏭 OT & ICS Security)
- (0x64 ∧ 0x6d) ∨ 0x69 (05 ⚔️ Vulnerability & Exploit Research)
- 8kSec Blog (05 ⚔️ Vulnerability & Exploit Research)
- :: Orange Cyberdefense :: on Orange Cyberdefense (05 ⚔️ Vulnerability & Exploit Research)
- Abdulrah33m's Blog (05 ⚔️ Vulnerability & Exploit Research)
- Access Vector - Vulnerability Research & Software Exploitation (05 ⚔️ Vulnerability & Exploit Research)
- Adam Doupé (05 ⚔️ Vulnerability & Exploit Research)
- Alexander Popov (05 ⚔️ Vulnerability & Exploit Research)
- Allele Security Intelligence (05 ⚔️ Vulnerability & Exploit Research)
- Almond Offensive Security Blog (05 ⚔️ Vulnerability & Exploit Research)
- Almond Offensive Security Blog (05 ⚔️ Vulnerability & Exploit Research)
- Andrey Konovalov (05 ⚔️ Vulnerability & Exploit Research)
- Android Offensive Security Blog (05 ⚔️ Vulnerability & Exploit Research)
- Archives on taszk.io labs (05 ⚔️ Vulnerability & Exploit Research)
- Assetnote (05 ⚔️ Vulnerability & Exploit Research)
- Aura Research Division (05 ⚔️ Vulnerability & Exploit Research)
- BLACKWING INTELLIGENCE on Blackwing Intelligence (05 ⚔️ Vulnerability & Exploit Research)
- BananaMafia (05 ⚔️ Vulnerability & Exploit Research)
- Blog (05 ⚔️ Vulnerability & Exploit Research)
- Blog - Flashback Team (05 ⚔️ Vulnerability & Exploit Research)
- Blog - Somerset Recon (05 ⚔️ Vulnerability & Exploit Research)
- Blog on CODE WHITE | Red Teaming & Attack Surface Management (05 ⚔️ Vulnerability & Exploit Research)
- BoredPentester (05 ⚔️ Vulnerability & Exploit Research)
- Boschko Security Blog (05 ⚔️ Vulnerability & Exploit Research)
- BreakInSecurity (05 ⚔️ Vulnerability & Exploit Research)
- CTFするぞ (05 ⚔️ Vulnerability & Exploit Research)
- Cebola Security (05 ⚔️ Vulnerability & Exploit Research)
- Chocapikk's Cybersecurity Blog (05 ⚔️ Vulnerability & Exploit Research)
- Computer security and related topics (05 ⚔️ Vulnerability & Exploit Research)
- Connor McGarr’s Blog (05 ⚔️ Vulnerability & Exploit Research)
- Cyber Blog (05 ⚔️ Vulnerability & Exploit Research)
- DEVCORE 戴夫寇爾 (05 ⚔️ Vulnerability & Exploit Research)
- David's Blog (05 ⚔️ Vulnerability & Exploit Research)
- Diary of a reverse-engineer (05 ⚔️ Vulnerability & Exploit Research)
- ETenal (05 ⚔️ Vulnerability & Exploit Research)
- Eclectic Koala (05 ⚔️ Vulnerability & Exploit Research)
- Elliot on Security (05 ⚔️ Vulnerability & Exploit Research)
- Elma (05 ⚔️ Vulnerability & Exploit Research)
- Endless Nagging (05 ⚔️ Vulnerability & Exploit Research)
- Exodus Intelligence (05 ⚔️ Vulnerability & Exploit Research)
- Fernweh (05 ⚔️ Vulnerability & Exploit Research)
- Frycos Security Diary (05 ⚔️ Vulnerability & Exploit Research)
- FuzzingLabs (05 ⚔️ Vulnerability & Exploit Research)
- Gabriel Durdiak (05 ⚔️ Vulnerability & Exploit Research)
- Gamozo Labs Blog (05 ⚔️ Vulnerability & Exploit Research)
- Gatsby Starter Blog RSS Feed (05 ⚔️ Vulnerability & Exploit Research)
- Gianluca Pacchiella (05 ⚔️ Vulnerability & Exploit Research)
- Grsecurity Blog RSS Feed (05 ⚔️ Vulnerability & Exploit Research)
- HAXX.IN (05 ⚔️ Vulnerability & Exploit Research)
- Hacking Tube 2.0 (05 ⚔️ Vulnerability & Exploit Research)
- Hacktive Security (05 ⚔️ Vulnerability & Exploit Research)
- Hakai (05 ⚔️ Vulnerability & Exploit Research)
- HexArcana Blog (05 ⚔️ Vulnerability & Exploit Research)
- IOActive (05 ⚔️ Vulnerability & Exploit Research)
- Ido Veltzman :: Security Research (05 ⚔️ Vulnerability & Exploit Research)
- InfoSect Blog (05 ⚔️ Vulnerability & Exploit Research)
- Insecure mode (05 ⚔️ Vulnerability & Exploit Research)
- Insinuator.net - Bold Statements (05 ⚔️ Vulnerability & Exploit Research)
- Itarow (05 ⚔️ Vulnerability & Exploit Research)
- Jack Hacks (05 ⚔️ Vulnerability & Exploit Research)
- Jonathan Becker - Research (05 ⚔️ Vulnerability & Exploit Research)
- Klecko Blog (05 ⚔️ Vulnerability & Exploit Research)
- Knowledge Base (05 ⚔️ Vulnerability & Exploit Research)
- Last Blog Article (05 ⚔️ Vulnerability & Exploit Research)
- Lexfo's security blog (05 ⚔️ Vulnerability & Exploit Research)
- MDSec (05 ⚔️ Vulnerability & Exploit Research)
- Malicious Group (05 ⚔️ Vulnerability & Exploit Research)
- MalwareTech (05 ⚔️ Vulnerability & Exploit Research)
- Margin Research (05 ⚔️ Vulnerability & Exploit Research)
- Markuta (05 ⚔️ Vulnerability & Exploit Research)
- Matt's internet home (05 ⚔️ Vulnerability & Exploit Research)
- Maxwell Dulin's Blog (05 ⚔️ Vulnerability & Exploit Research)
- McCaulay (05 ⚔️ Vulnerability & Exploit Research)
- Mehmet Ince @mdisec – Vulnerability Researcher | Building security products | Security Advisor | Amateur Muay Thai fighter (05 ⚔️ Vulnerability & Exploit Research)
- Memory Corruption (05 ⚔️ Vulnerability & Exploit Research)
- Meta Red Team X (05 ⚔️ Vulnerability & Exploit Research)
- Mickey’s Blogs (05 ⚔️ Vulnerability & Exploit Research)
- Midas's Blog (05 ⚔️ Vulnerability & Exploit Research)
- Moshe Kol (05 ⚔️ Vulnerability & Exploit Research)
- Mystify (05 ⚔️ Vulnerability & Exploit Research)
- Nebula Security (05 ⚔️ Vulnerability & Exploit Research)
- Neodyme’s Blog (05 ⚔️ Vulnerability & Exploit Research)
- Nnubes256's blog (05 ⚔️ Vulnerability & Exploit Research)
- O5wald (05 ⚔️ Vulnerability & Exploit Research)
- Online tukan sanctuary (05 ⚔️ Vulnerability & Exploit Research)
- OtterSec (05 ⚔️ Vulnerability & Exploit Research)
- Posts on Syst3m Failure (05 ⚔️ Vulnerability & Exploit Research)
- Project V4bel (05 ⚔️ Vulnerability & Exploit Research)
- Project Zero (05 ⚔️ Vulnerability & Exploit Research)
- Pwning Tech (05 ⚔️ Vulnerability & Exploit Research)
- QTNKSR (05 ⚔️ Vulnerability & Exploit Research)
- Qrious Secure (05 ⚔️ Vulnerability & Exploit Research)
- RET2 Systems Blog (05 ⚔️ Vulnerability & Exploit Research)
- RaffoX24 (05 ⚔️ Vulnerability & Exploit Research)
- RandoriSec (05 ⚔️ Vulnerability & Exploit Research)
- Research on Out of Bounds (05 ⚔️ Vulnerability & Exploit Research)
- Reversing Engineering for the Soul (05 ⚔️ Vulnerability & Exploit Research)
- Riccardo Ancarani - Red Team Adventures (05 ⚔️ Vulnerability & Exploit Research)
- Ricerca Security (05 ⚔️ Vulnerability & Exploit Research)
- RoundofThree (05 ⚔️ Vulnerability & Exploit Research)
- SP (05 ⚔️ Vulnerability & Exploit Research)
- SeaDragnoL (05 ⚔️ Vulnerability & Exploit Research)
- Sean Heelan's Blog (05 ⚔️ Vulnerability & Exploit Research)
- Security Engineering Blog (05 ⚔️ Vulnerability & Exploit Research)
- Slava Moskvin (05 ⚔️ Vulnerability & Exploit Research)
- Spaceraccoon's Blog (05 ⚔️ Vulnerability & Exploit Research)
- Steflan’s Security Blog (05 ⚔️ Vulnerability & Exploit Research)
- Stig's Lab Notes (05 ⚔️ Vulnerability & Exploit Research)
- Stories by +Ch0pin🕷️ on Medium (05 ⚔️ Vulnerability & Exploit Research)
- StreyPaws (05 ⚔️ Vulnerability & Exploit Research)
- SySS Tech Blog (05 ⚔️ Vulnerability & Exploit Research)
- TSMR.eu (05 ⚔️ Vulnerability & Exploit Research)
- The Human Machine Interface (05 ⚔️ Vulnerability & Exploit Research)
- The Trail of Bits Blog (05 ⚔️ Vulnerability & Exploit Research)
- TheXcellerator (05 ⚔️ Vulnerability & Exploit Research)
- Theori BLOG (05 ⚔️ Vulnerability & Exploit Research)
- V12 (05 ⚔️ Vulnerability & Exploit Research)
- VisionSpace (05 ⚔️ Vulnerability & Exploit Research)
- Vulnerability Research & Exploit Development on TecSecurity Research (05 ⚔️ Vulnerability & Exploit Research)
- Will's Root (05 ⚔️ Vulnerability & Exploit Research)
- XploitBengineer (05 ⚔️ Vulnerability & Exploit Research)
- Yoochan Lee (05 ⚔️ Vulnerability & Exploit Research)
- Zero Day Initiative - Blog (05 ⚔️ Vulnerability & Exploit Research)
- Zeyad Azima (05 ⚔️ Vulnerability & Exploit Research)
- ZwClose (05 ⚔️ Vulnerability & Exploit Research)
- a place of anatomical precision (05 ⚔️ Vulnerability & Exploit Research)
- anvbis (05 ⚔️ Vulnerability & Exploit Research)
- asset-group's GitHub repositories (05 ⚔️ Vulnerability & Exploit Research)
- astro-erudite (05 ⚔️ Vulnerability & Exploit Research)
- cutesmilee’s blog (05 ⚔️ Vulnerability & Exploit Research)
- elttam (05 ⚔️ Vulnerability & Exploit Research)
- erfur's Bits & Pieces (05 ⚔️ Vulnerability & Exploit Research)
- farlow.dev (05 ⚔️ Vulnerability & Exploit Research)
- frereit's blog (05 ⚔️ Vulnerability & Exploit Research)
- gum3t (05 ⚔️ Vulnerability & Exploit Research)
- hacefresko (05 ⚔️ Vulnerability & Exploit Research)
- hackndo (05 ⚔️ Vulnerability & Exploit Research)
- hhj4ck's GitHub repositories (05 ⚔️ Vulnerability & Exploit Research)
- https://www.matteomalvica.com/ (05 ⚔️ Vulnerability & Exploit Research)
- hyprblog (05 ⚔️ Vulnerability & Exploit Research)
- iRISC Research Syndicate (05 ⚔️ Vulnerability & Exploit Research)
- ii4gsp (05 ⚔️ Vulnerability & Exploit Research)
- itm4n's blog (05 ⚔️ Vulnerability & Exploit Research)
- jackfromeast's GitHub repositories (05 ⚔️ Vulnerability & Exploit Research)
- jorgectf (05 ⚔️ Vulnerability & Exploit Research)
- k3170 (05 ⚔️ Vulnerability & Exploit Research)
- k3170 (05 ⚔️ Vulnerability & Exploit Research)
- kernemporium (05 ⚔️ Vulnerability & Exploit Research)
- kiddo-pwn's GitHub repositories (05 ⚔️ Vulnerability & Exploit Research)
- kqx (05 ⚔️ Vulnerability & Exploit Research)
- kylebot's Blog (05 ⚔️ Vulnerability & Exploit Research)
- lander's posts (05 ⚔️ Vulnerability & Exploit Research)
- lolcads tech blog (05 ⚔️ Vulnerability & Exploit Research)
- lukasmaar's GitHub repositories (05 ⚔️ Vulnerability & Exploit Research)
- modexp (05 ⚔️ Vulnerability & Exploit Research)
- modzero / Blog (05 ⚔️ Vulnerability & Exploit Research)
- mrT4ntr4's Blog (05 ⚔️ Vulnerability & Exploit Research)
- nasm.re (05 ⚔️ Vulnerability & Exploit Research)
- null@nothing $ (05 ⚔️ Vulnerability & Exploit Research)
- r0keb (05 ⚔️ Vulnerability & Exploit Research)
- r0ny (05 ⚔️ Vulnerability & Exploit Research)
- ret2.me (05 ⚔️ Vulnerability & Exploit Research)
- retr0blog (05 ⚔️ Vulnerability & Exploit Research)
- reveng007’s Blog (05 ⚔️ Vulnerability & Exploit Research)
- sam4k (05 ⚔️ Vulnerability & Exploit Research)
- santaclz’s blog (05 ⚔️ Vulnerability & Exploit Research)
- scoding.de (05 ⚔️ Vulnerability & Exploit Research)
- stdnoerr (05 ⚔️ Vulnerability & Exploit Research)
- stdnoerr's blog (05 ⚔️ Vulnerability & Exploit Research)
- stulle123's Blog (05 ⚔️ Vulnerability & Exploit Research)
- tortel.li (05 ⚔️ Vulnerability & Exploit Research)
- zolutal’s blog (05 ⚔️ Vulnerability & Exploit Research)
- 0xInfection's Blog — Ramblings of an Infected Geek (06 🔗 Software Supply Chain & AppSec)
- 0xPat blog (06 🔗 Software Supply Chain & AppSec)
- All Things Security (06 🔗 Software Supply Chain & AppSec)
- Appknox Blog (06 🔗 Software Supply Chain & AppSec)
- Articles (06 🔗 Software Supply Chain & AppSec)
- Blog RSS Feed | Snyk (06 🔗 Software Supply Chain & AppSec)
- Chainguard: Unchained (06 🔗 Software Supply Chain & AppSec)
- Conviso AppSec (06 🔗 Software Supply Chain & AppSec)
- Critical Thinking - Bug Bounty Podcast (06 🔗 Software Supply Chain & AppSec)
- From the Frog's mouth - JFrog Blog (06 🔗 Software Supply Chain & AppSec)
- Include Security Research Blog (06 🔗 Software Supply Chain & AppSec)
- NVISO Labs (06 🔗 Software Supply Chain & AppSec)
- Open Source Security Foundation (06 🔗 Software Supply Chain & AppSec)
- PortSwigger Blog (06 🔗 Software Supply Chain & AppSec)
- Rafa's Security Researches (06 🔗 Software Supply Chain & AppSec)
- Sicuranext Blog (06 🔗 Software Supply Chain & AppSec)
- Sigstore Blog on Sigstore Blog (06 🔗 Software Supply Chain & AppSec)
- Socket (06 🔗 Software Supply Chain & AppSec)
- SonarSource Blog (06 🔗 Software Supply Chain & AppSec)
- The Offensive Perspective (06 🔗 Software Supply Chain & AppSec)
- 360 Netlab Blog - Network Security Research Lab at 360 (07 🕵️ Threat Intel, Malware & Detection)
- 5pider (07 🕵️ Threat Intel, Malware & Detection)
- ATTL4S (07 🕵️ Threat Intel, Malware & Detection)
- Check Point Research (07 🕵️ Threat Intel, Malware & Detection)
- Cyble (07 🕵️ Threat Intel, Malware & Detection)
- Elastic Security Labs (07 🕵️ Threat Intel, Malware & Detection)
- Embee Research (07 🕵️ Threat Intel, Malware & Detection)
- Exatrack (07 🕵️ Threat Intel, Malware & Detection)
- G3tSyst3m’s Infosec Blog (07 🕵️ Threat Intel, Malware & Detection)
- Graham Helton (07 🕵️ Threat Intel, Malware & Detection)
- Home on gatari's blog (07 🕵️ Threat Intel, Malware & Detection)
- Kyntra Blog (07 🕵️ Threat Intel, Malware & Detection)
- Legacyy (07 🕵️ Threat Intel, Malware & Detection)
- LevelBlue SpiderLabs Blog (07 🕵️ Threat Intel, Malware & Detection)
- Nigerald's blog (07 🕵️ Threat Intel, Malware & Detection)
- Red Canary (07 🕵️ Threat Intel, Malware & Detection)
- SCRT Team Blog (07 🕵️ Threat Intel, Malware & Detection)
- Sandfly Security Blog RSS Feed (07 🕵️ Threat Intel, Malware & Detection)
- SpecterOps (07 🕵️ Threat Intel, Malware & Detection)
- Sysdig Blog (07 🕵️ Threat Intel, Malware & Detection)
- Uptycs Blog (07 🕵️ Threat Intel, Malware & Detection)
- WeLiveSecurity (07 🕵️ Threat Intel, Malware & Detection)
- WithSecure™ (07 🕵️ Threat Intel, Malware & Detection)
- XPN Infosec Blog (07 🕵️ Threat Intel, Malware & Detection)
- ZephrSec - Adventures In Information Security (07 🕵️ Threat Intel, Malware & Detection)
- bohops (07 🕵️ Threat Intel, Malware & Detection)
- haxrob (07 🕵️ Threat Intel, Malware & Detection)
- jm33_ng (07 🕵️ Threat Intel, Malware & Detection)
- klezVirus (07 🕵️ Threat Intel, Malware & Detection)
- pepe berba (07 🕵️ Threat Intel, Malware & Detection)
- 0ffset Training Solutions (08 ◀️ Reverse Engineering & DFIR)
- 0x44.cc (08 ◀️ Reverse Engineering & DFIR)
- 0xRick’s Blog (08 ◀️ Reverse Engineering & DFIR)
- Archie’s reversing diary (08 ◀️ Reverse Engineering & DFIR)
- Blog (08 ◀️ Reverse Engineering & DFIR)
- Blog Posts on Aftermath Labs (08 ◀️ Reverse Engineering & DFIR)
- DFSEC Research (08 ◀️ Reverse Engineering & DFIR)
- Daniel Plohmann (08 ◀️ Reverse Engineering & DFIR)
- Dino Hacks (08 ◀️ Reverse Engineering & DFIR)
- GoggleHeadedHacker (08 ◀️ Reverse Engineering & DFIR)
- Keowu's Blog (08 ◀️ Reverse Engineering & DFIR)
- Naci’s blog (08 ◀️ Reverse Engineering & DFIR)
- Nicolò Altamura on (08 ◀️ Reverse Engineering & DFIR)
- Quarkslab's blog (08 ◀️ Reverse Engineering & DFIR)
- R0rt1z2 (08 ◀️ Reverse Engineering & DFIR)
- Reverse Engineering Blog (08 ◀️ Reverse Engineering & DFIR)
- Sud0Ru (08 ◀️ Reverse Engineering & DFIR)
- THALIUM (08 ◀️ Reverse Engineering & DFIR)
- Tim Leonard's Website (08 ◀️ Reverse Engineering & DFIR)
- Washi (08 ◀️ Reverse Engineering & DFIR)
- Wrongbaud's Blog (08 ◀️ Reverse Engineering & DFIR)
- Xyrem Engineering (08 ◀️ Reverse Engineering & DFIR)
- ZENA FORENSICS (08 ◀️ Reverse Engineering & DFIR)
- airbus-seclab's GitHub repositories (08 ◀️ Reverse Engineering & DFIR)
- byte.how (08 ◀️ Reverse Engineering & DFIR)
- clearbluejar (08 ◀️ Reverse Engineering & DFIR)
- codeneverdies! (08 ◀️ Reverse Engineering & DFIR)
- dfir.ch (08 ◀️ Reverse Engineering & DFIR)
- es3n1n's blog (08 ◀️ Reverse Engineering & DFIR)
- eta.st (08 ◀️ Reverse Engineering & DFIR)
- jamchamb’s blog (08 ◀️ Reverse Engineering & DFIR)
- n0ps (08 ◀️ Reverse Engineering & DFIR)
- secret club (08 ◀️ Reverse Engineering & DFIR)
- zerotistic (08 ◀️ Reverse Engineering & DFIR)
- Adversa AI — Trusted AI Blog (09 🧠 AI & Agent Security)
- Berryville Institute of Machine Learning (09 🧠 AI & Agent Security)
- Lil'Log (09 🧠 AI & Agent Security)
- Promptfoo Blog (09 🧠 AI & Agent Security)
- Simon Willison's Weblog (09 🧠 AI & Agent Security)
- Balwurk (10 🛡️ Standards & Governance)
- Linux Foundation - Blog (10 🛡️ Standards & Governance)
- Microsoft Security Baselines Blog articles (10 🛡️ Standards & Governance)
- CryptoHack Blog (11 🔏 Privacy, Crypto & Digital Rights)
- Computer Security Group (12 📄 Security Papers & Preprints)
- Daniele Antonioli (12 📄 Security Papers & Preprints)
- Hacking Lab (12 📄 Security Papers & Preprints)
- 1ns0mn1h4ck (13 🔊 Conferences, CFPs & Talks)
- 44CON Information Security Conference (13 🔊 Conferences, CFPs & Talks)
- ACM CCS 2021 (13 🔊 Conferences, CFPs & Talks)
- ACSAC Conference (13 🔊 Conferences, CFPs & Talks)
- BITM Hacklab (13 🔊 Conferences, CFPs & Talks)
- BSidesLV (13 🔊 Conferences, CFPs & Talks)
- Black Hat (13 🔊 Conferences, CFPs & Talks)
- CFPs on Security : WikiCFP (13 🔊 Conferences, CFPs & Talks)
- Cyber Saiyan (13 🔊 Conferences, CFPs & Talks)
- DEFCONConference (13 🔊 Conferences, CFPs & Talks)
- DistrictCon (13 🔊 Conferences, CFPs & Talks)
- ESORICS (13 🔊 Conferences, CFPs & Talks)
- Ekoparty Security Conference (13 🔊 Conferences, CFPs & Talks)
- GNU Radio (13 🔊 Conferences, CFPs & Talks)
- HITCON (13 🔊 Conferences, CFPs & Talks)
- Hack In The Box Security Conference (13 🔊 Conferences, CFPs & Talks)
- HackInBo® Security Conference & Training (13 🔊 Conferences, CFPs & Talks)
- Hexacon (13 🔊 Conferences, CFPs & Talks)
- IACR (13 🔊 Conferences, CFPs & Talks)
- IEEE European Symposium on Security and Privacy (13 🔊 Conferences, CFPs & Talks)
- IEEE Symposium on Security and Privacy (13 🔊 Conferences, CFPs & Talks)
- International Symposium on Research in Attacks, Intrusions and Defenses (RAID) (13 🔊 Conferences, CFPs & Talks)
- LABScon (13 🔊 Conferences, CFPs & Talks)
- NDSS Symposium (13 🔊 Conferences, CFPs & Talks)
- NorthSec (13 🔊 Conferences, CFPs & Talks)
- OWASP Foundation (13 🔊 Conferences, CFPs & Talks)
- OffensiveCon (13 🔊 Conferences, CFPs & Talks)
- Privacy Enhancing Technologies Symposium (13 🔊 Conferences, CFPs & Talks)
- RVAsec (13 🔊 Conferences, CFPs & Talks)
- Recon Conference (13 🔊 Conferences, CFPs & Talks)
- SharkFest Wireshark Developer and User Conference (13 🔊 Conferences, CFPs & Talks)
- TROOPERS IT Security Conference (13 🔊 Conferences, CFPs & Talks)
- USENIX (13 🔊 Conferences, CFPs & Talks)
- USENIX - The Advanced Computing Systems Association (13 🔊 Conferences, CFPs & Talks)
- Virus Bulletin (13 🔊 Conferences, CFPs & Talks)
- ZeroNights (13 🔊 Conferences, CFPs & Talks)
- fwd:cloudsec (13 🔊 Conferences, CFPs & Talks)
- hardwear.io (13 🔊 Conferences, CFPs & Talks)
- media.ccc.de (13 🔊 Conferences, CFPs & Talks)
- nullcon (13 🔊 Conferences, CFPs & Talks)
- ssTIC (13 🔊 Conferences, CFPs & Talks)
- Aravind Machiry @ PurS3 Lab (15 ✍️ Independent Blogs & Commentary)
- Arkadiy Tetelman (15 ✍️ Independent Blogs & Commentary)
- Closure on David Adrian (15 ✍️ Independent Blogs & Commentary)
- Cybersect (15 ✍️ Independent Blogs & Commentary)
- HADESS (15 ✍️ Independent Blogs & Commentary)
- Righteous IT (15 ✍️ Independent Blogs & Commentary)
- Art Resilia (16 🧪 Vendor, Labs & Advisory Feeds)
- Blog Archive (16 🧪 Vendor, Labs & Advisory Feeds)
- Blog RSS Feed (16 🧪 Vendor, Labs & Advisory Feeds)
- Stormshield (16 🧪 Vendor, Labs & Advisory Feeds)
- TrustedSec (16 🧪 Vendor, Labs & Advisory Feeds)
- VMware Security Blog (16 🧪 Vendor, Labs & Advisory Feeds)
- runZero Blog (16 🧪 Vendor, Labs & Advisory Feeds)
- L3Harris Technologies (17 💼 Business & Markets)
- Lobsters: security - Netsec, appsec, and infosec (18 📡 Security Linkstream)
- 0x01 Team blog (19 🔩 Hardware, Maker & IoT)
- Adepts of 0xCC (19 🔩 Hardware, Maker & IoT)
- Al's blog (19 🔩 Hardware, Maker & IoT)
- Aleph Research (19 🔩 Hardware, Maker & IoT)
- Arch Cloud Labs (19 🔩 Hardware, Maker & IoT)
- Blog (19 🔩 Hardware, Maker & IoT)
- CIRCUITS TO KERNEL (19 🔩 Hardware, Maker & IoT)
- Courk's Blog (19 🔩 Hardware, Maker & IoT)
- Dangerous Payload (19 🔩 Hardware, Maker & IoT)
- Daniel Mangum (19 🔩 Hardware, Maker & IoT)
- Dmitry.GR (19 🔩 Hardware, Maker & IoT)
- Electronics etc… (19 🔩 Hardware, Maker & IoT)
- Espressif Systems (19 🔩 Hardware, Maker & IoT)
- Hack The World (19 🔩 Hardware, Maker & IoT)
- Home on River Loop Security (19 🔩 Hardware, Maker & IoT)
- Ken Tindell's blog (19 🔩 Hardware, Maker & IoT)
- Lets Hack It (19 🔩 Hardware, Maker & IoT)
- LimitedResults - Security Research (19 🔩 Hardware, Maker & IoT)
- MCU on Eclipse (19 🔩 Hardware, Maker & IoT)
- Matias Sebastian Soler (19 🔩 Hardware, Maker & IoT)
- Programming With Style (19 🔩 Hardware, Maker & IoT)
- Raelize - Embedded Device Security Testing, Consultancy & Training (19 🔩 Hardware, Maker & IoT)
- RoboCoffee (19 🔩 Hardware, Maker & IoT)
- Stefan Gloor's Blog (19 🔩 Hardware, Maker & IoT)
- The Cave (19 🔩 Hardware, Maker & IoT)
- VoidStar Security Blog (19 🔩 Hardware, Maker & IoT)
- ZeroMips: a journey to the past on ZeroMips (19 🔩 Hardware, Maker & IoT)
- blog.zapb.de (19 🔩 Hardware, Maker & IoT)
- goncalomb.com (blog) (19 🔩 Hardware, Maker & IoT)
- jerinsunny's GitHub repositories (19 🔩 Hardware, Maker & IoT)
- less on sec (19 🔩 Hardware, Maker & IoT)
- sergioprado.blog (19 🔩 Hardware, Maker & IoT)
- MSRC Security Update Guide (20 ☁️ Hyperscalers)
- NVIDIA Technical Blog (20 ☁️ Hyperscalers)
- Wiz Blog | RSS feed (20 ☁️ Hyperscalers)
- Hyperstack - Blog (21 🌩️ Neo-clouds)
- OVHcloud Blog (21 🌩️ Neo-clouds)
- Replicate's blog (21 🌩️ Neo-clouds)
- Runpod Blog. (21 🌩️ Neo-clouds)
- Scaleway Blog (21 🌩️ Neo-clouds)
- Voltage Park Blog (21 🌩️ Neo-clouds)
- Vultr Blogs (21 🌩️ Neo-clouds)
- !important (22 💻 Tech, AI & Science)
- BD103's Blog (22 💻 Tech, AI & Science)
- Chao-tic's Blog (22 💻 Tech, AI & Science)
- Clark Kromenaker (22 💻 Tech, AI & Science)
- Den Delimarsky (22 💻 Tech, AI & Science)
- Electronics (22 💻 Tech, AI & Science)
- Eli Bendersky's website (22 💻 Tech, AI & Science)
- Jorenar --blog (22 💻 Tech, AI & Science)
- Jorenar --blog (22 💻 Tech, AI & Science)
- Level Up Coding - Medium (22 💻 Tech, AI & Science)
- Luca Cavallin (22 💻 Tech, AI & Science)
- MakeLinux (22 💻 Tech, AI & Science)
- Mara's Blog (22 💻 Tech, AI & Science)
- MaskRay (22 💻 Tech, AI & Science)
- Melatoni (22 💻 Tech, AI & Science)
- Ori's blog (22 💻 Tech, AI & Science)
- Personal blog by Magnus Groß (22 💻 Tech, AI & Science)
- Reilly Tucker Siemens (22 💻 Tech, AI & Science)
- Richard Palethorpe's software engineering articles (22 💻 Tech, AI & Science)
- SonicTK (22 💻 Tech, AI & Science)
- The Good Penguin (22 💻 Tech, AI & Science)
- TimDbg (22 💻 Tech, AI & Science)
- Tristan Hume (22 💻 Tech, AI & Science)
- Welcome to the Mike’s homepage! (22 💻 Tech, AI & Science)
- What every SRE should know on Viacheslav Biriukov (22 💻 Tech, AI & Science)
- grack.com (22 💻 Tech, AI & Science)
- lupyuen (22 💻 Tech, AI & Science)
- oddlama's blog (22 💻 Tech, AI & Science)
- offlinemark (22 💻 Tech, AI & Science)
- tbhaxor's Blog (22 💻 Tech, AI & Science)
- Educated Guesswork (23 📌 Personal & Misc)
- Erin Avllazagaj (23 📌 Personal & Misc)
- Flaviu Popescu (23 📌 Personal & Misc)
- Mario Kart Wii Gecko Codes, Cheats, & Hacks - All Forums (23 📌 Personal & Misc)
- Personal Site of Andrei N. Ciobanu (23 📌 Personal & Misc)
- REMY HAX (23 📌 Personal & Misc)
- domi's weblog (23 📌 Personal & Misc)
- op-co.de blog (23 📌 Personal & Misc)
- shomy (23 📌 Personal & Misc)
- wes4m (23 📌 Personal & Misc)
- NBC 7 San Diego (24 🌴 Local News)

### Removed
- Blog (07 🕵️ Threat Intel, Malware & Detection)
- Reverse Engineering (08 ◀️ Reverse Engineering & DFIR)
- HackerNoon (14 🗞️ Security News & Commentary)
- security-incidents.de – Datenpannen, Cyber-Atacken und andere Sicherheitsvorfälle (14 🗞️ Security News & Commentary)

### Net result
- 799 feeds across 24 nonempty flat folders

## 2026-10-09

### Changed
- `scripts.check_feeds` now classifies feed health from Miniflux's `/v1/feeds` API rather than
  probing each URL from the GitHub runner. The runner's egress IP produced false positives
  (4xx/429/connection errors on feeds Miniflux fetches cleanly), so Miniflux's own
  `parsing_error_count` and `disabled` are now the source of truth
- Dead = `disabled`, `parsing_error_count >= --min-error-count` (default 3), or missing from
  Miniflux; transient = `1 <= count < threshold`
- Removed the `--remove`, `--remove-all`, and `--retry-pause-seconds` flags: removal belongs in
  Miniflux now (the next sync will carry it into `feeds.xml`), and Miniflux's own fetch cycle
  obsoletes the one-shot retry

## 2026-10-08

### Added
- `.github/workflows/miniflux-sync.yml`: weekly + on-demand sync of `feeds.xml` from Miniflux via a
  single long-lived PR on `bot/miniflux-sync`, with a feed-health gate (`--fail-on-dead`) running
  on the resulting file in the same workflow run
- `scripts/miniflux_sync.py` and `feeds-miniflux-sync` entry point: pure `sync_pipeline`, OPML
  normalizer (2-space indent, fixed attribute order, empty folders dropped), README/CHANGELOG
  patchers
- `scripts/check_feeds.py`: `--fail-on-dead` flag and a one-shot retry pass that promotes
  initially-dead URLs out of the dead set on recovery
- `tests/` tree with pytest fixtures covering the sync pipeline and the health classifier/CLI

## 2026-08-18

### Changed
- Exported the reconciled live Miniflux inventory into `feeds.xml`
- Expanded the action-oriented taxonomy with dedicated OT/ICS Security, Business & Markets,
  Hyperscalers, and Neo-clouds folders
- Reordered the remaining folders so numeric prefixes preserve the intended triage-to-context workflow
- Moved Forescout and Industrial Cyber into OT/ICS Security and consolidated technology-business
  reporting in Business & Markets
- Cleared the Review Queue by placing MIT Technology Review and IOT Insights, and removing three
  redundant or unavailable subscriptions

### Added
- 11 feeds across the four new subject areas, including Claroty Team82, SecurityWeek ICS/OT,
  Waterfall Security, Sifted, AWS, Google Cloud, Microsoft Azure, CoreWeave, Lambda, Together AI,
  and Nebius

### Net result
- 366 feeds across 21 nonempty flat folders

## 2026-07-11

### Removed
- 9 dead vulnerability/advisory feeds (404/DNS failures)
- 12 more dead feeds across all folders; updated Sophos feed URL

### Added
- 45 new feeds sourced from personal Obsidian vault bookmarks

### Net result
- 461 feeds across 14 folders (was 438)

## 2026-04-24

### Changed
- Restructured folder taxonomy from 33 source-type folders to 14 topic-oriented folders
- Folder assignment now driven by content topic, not org type
- High-frequency sources quarantined into `Alerts & Advisories` and `News & Media`

### Added
- `scripts/classify_feeds.py`, improved `check_feeds.py`
- New feeds: Calif, Joe T. Sylve Ph.D., devansh

### Net result
- 438 feeds across 14 folders (was 435 across 33)

## 2026-03-21

Major cleanup and expansion of the feed collection.

### Removed
- Entire "All Infosec | Relevant" folder (140 duplicate entries mirroring other folders)
- 83 dead feeds returning 4xx/5xx/DNS failures (FireEye, Vice, Motherboard, Threatpost, ToolsWatch, etc.)
- All Twitter and Telegram feeds (platforms killed RSS support)
- All kill-the-newsletter.com feeds (ephemeral bridges, expired)
- 5 empty folders: Reporters, Malware, Telegram, Tools, All Infosec | Relevant
- ~19 cross-folder duplicates (kept each feed in its most specific folder)

### Added
- 196 new feeds from [talkback.sh](https://talkback.sh) and [allinfosecnews](https://github.com/foorilla/allinfosecnews_sources), all verified reachable
- Notable additions: The Hacker News, SecurityWeek, Dark Reading, 404 Media, Unit 42, Rapid7, NIST, FortiGuard, Help Net Security, DFIR Report, GreyNoise, Red Canary, Datadog Security Labs, watchTowr Labs, and many more
- Python maintenance scripts (`scripts/`): `check_feeds.py`, `add_feeds.py`, `stats.py`
- uv project setup (`pyproject.toml`) for dependency and script management

### Fixed
- Security Affairs URL updated from `securityaffairs.co/wordpress/feed` to `securityaffairs.com/feed`
- `r/zeroday` htmlUrl corrected (was pointing to RSS URL instead of subreddit page)

### Net result
- 492 -> 443 feeds across 33 folders, all verified reachable
