# ZenSecurity

[![Build](https://github.com/zenstudios-dev/ZenSecurity/actions/workflows/build.yml/badge.svg)](https://github.com/zenstudios-dev/ZenSecurity/actions/workflows/build.yml) [![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE) [![Java](https://img.shields.io/badge/Java-21%2B-orange.svg)](https://adoptium.net/)

A comprehensive Minecraft server security, auditing, and monitoring platform for **Paper, Purpur, and Folia** servers.

> **Status:** Phase 0 — Project Foundation (`0.1.0-SNAPSHOT`). Only the Gradle project scaffold, `ZenLib` runtime verification, and plugin lifecycle shell are implemented. Auditing, detection rules, alerting, and retention systems are planned.

---

## Project Overview

ZenSecurity provides structured audit logging, administrative activity tracking, explainable security detection rules, and incident alerting for Minecraft servers. Its architecture prioritizes privacy-conscious data collection, strict avoidance of credential/secret logging, configurable retention policies, low-false-positive detection rules, and optional (never mandatory) automated enforcement.

---

## Feature Overview: Implemented vs. Planned

### Implemented (Phase 0 Foundation)

- Gradle 9.9.4 Kotlin DSL project targeting Java 21 bytecode and Paper 1.21 API (`paper-plugin.yml`).
- Required runtime dependency declaration on `ZenLib` (`load: BEFORE`, `required: true`, `join-classpath: true`) with startup API compatibility verification (`ZenSecurityPlugin`).
- JUnit 5 test harness, Spotless formatting, `-Xlint:all -Werror`, and GitHub Actions CI workflow.

### Planned Functionality (Not Yet Implemented)

- **Structured Auditing:** Structured audit event logging, administrative command auditing (with secret/argument redaction for authentication commands), staff activity tracking, and permission/group change monitoring.
- **Detection & Incident Management:** Suspicious login detection, configurable and explainable security detection rules, alert severity levels, searchable audit history, event filtering, incident management, administrative reports, and configurable log retention policies.
- **Alerting & Integrations:** Asynchronous Discord webhook notifications (rate-limited and sanitized), optional external monitoring integrations, and a developer API for registering custom security events.
- **Long-Term Extensions:** Dedicated self-hosted administrative web dashboard, centralized multi-server network security monitoring, external API access, advanced event correlation, and analytics.

---

## Compatibility

### Minecraft & Server Platform Compatibility Matrix

ZenSecurity targets **Minecraft 1.21 through 26.4.1** on **Paper, Purpur, and Folia** (wherever published server builds exist). Spigot and CraftBukkit are unsupported.

| Minecraft Version | Required Server Java | Paper | Purpur | Folia | Testing Status |
|---|---|---|---|---|---|
| 1.21 – 26.3 | Java 21 (1.21.x) / Java 25 (26.x) | Intended | Intended | Intended (where Folia builds exist) | Unverified on live servers |
| 26.4 | Java 25 | Experimental (alpha) | Experimental | Unavailable | Unverified on live servers |
| 26.4.1 (Primary Target) | Java 25 | Experimental (`26.4.1.build.93-beta`) | Experimental | Unavailable (latest Folia is `26.3`) | Unverified on live servers |

- `folia-supported: true` is **intentionally omitted** from `paper-plugin.yml` until concurrent event capture, async audit persistence, and webhook delivery are implemented and verified on live Folia servers.
- Single-JAR builds emit Java 21 bytecode (`--release 21`) compiled against `paper-api:1.21-R0.1-SNAPSHOT`.

### Java Requirements

- **Runtime:** Java 21 (Minecraft 1.21.x) or Java 25 (Minecraft 26.x)
- **Build Toolchain:** JDK 21 (default) or JDK 25 (`-PbuildJava=25`)

---

## Dependencies & Optional Integrations

- **Required Runtime Dependency:** **ZenLib** (`>= 0.1.0`, installed separately in `plugins/`).
- **Planned Optional Integrations (Not Yet Implemented):**
  - **LuckPerms** (listening for permission, track, and group mutations)
  - Discord webhooks (non-blocking async HTTP alerts)
  - Future Zen Studios plugins (submitting structured audit events through ZenSecurity's developer API)

---

## Installation

> No releases have been published yet. To run the Phase 0 foundation snapshot:

1. Build `ZenLib` and `ZenSecurity` from source.
2. Place both `ZenLib-0.1.0-SNAPSHOT.jar` and `ZenSecurity-0.1.0-SNAPSHOT.jar` in your server's `plugins/` folder.
3. Start the server; ZenSecurity will verify `ZenLib` availability and log startup.

---

## Configuration

No configuration files are generated in Phase 0. Future phases will introduce validated YAML configuration for audit event categories, sensitive-command redaction lists, detection rule thresholds, alert severity routing, retention periods, and privacy controls.

---

## Commands and Permissions

No commands or permissions are implemented in Phase 0.

---

## Building from Source & Development Setup

ZenSecurity resolves `ZenLib` automatically via a Gradle composite build when `ZenLib` is located at `../ZenLib`:

```bash
./gradlew clean check build --no-daemon
./gradlew clean check build --no-daemon -PbuildJava=25
```

Override the ZenLib path with `-PzenLibDir=/path/to/ZenLib`, or run `./gradlew publishToMavenLocal` in `ZenLib`.

Output artifact: `build/libs/ZenSecurity-0.1.0-SNAPSHOT.jar`.

---

## Developer API

A public developer API (`com.zenstudios.zensecurity.api`) for emitting custom audit events and registering detection rules is **planned** for future phases. None is published in Phase 0.

---

## Development Roadmap

- **Phase 0 — Project Foundation & Documentation (Current):** Gradle Kotlin DSL scaffold, `ZenLib` dependency wiring, unit tests, CI workflow, and documentation.
- **Phase 1 — Structured Audit Pipeline & Storage:** Immutable audit event schema, sensitive-command/secret redaction filters, bounded async ingestion queue, async SQLite storage with retention pruning via ZenLib, and pure-Java unit tests.
- **Phase 2 — Core Auditing & Query Tools:** Admin command auditing, staff activity logs, searchable history, event filtering, and administrative reports.
- **Phase 3 — Detection Rules, Incidents & Alerting:** Explainable rule engine (e.g., suspicious logins, rapid privilege escalations), severity levels, incident workflow, and rate-limited async Discord webhook alerting.
- **Phase 4 — External Integrations & Developer API:** LuckPerms permission-change monitoring, optional external monitoring sinks, and public `com.zenstudios.zensecurity.api`.
- **Phase 5 — Privacy/Security Review, Multi-Version & Folia Verification:** Redaction verification, bounded-queue stress testing across Paper/Purpur/Folia (1.21–26.4.1), and `1.0.0` release preparation (with multi-server/web dashboard deferred to post-1.0).

---

## Known Limitations

- Phase 0 contains only the plugin foundation and `ZenLib` verification; no audit logging, detection rules, or webhook alerting exist yet.
- Not yet tested on live Paper, Purpur, or Folia servers.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and pull request guidelines.

---

## License

ZenSecurity is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE).
