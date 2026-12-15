<!-- [KK] README standard: public product / distribution repository -->
<!-- Ocean Sunset — Coastal Edition: theme-aware slogan and organization-credit assets. -->
<!-- Add the approved brand banner above the title when it is available. -->

<h1 align="center">Warcraft [KK]</h1>

<p align="center"><strong>Lightweight addons. Endless possibilities.</strong></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/slogan-dark.svg">
    <img src="assets/branding/slogan-light.svg" alt="everything&#x27;s okay 🌴">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/kokonutkrew"><img src="https://img.shields.io/badge/KK-Kokonut%20Krew-805B08?labelColor=805A36" alt="KK: Kokonut Krew"></a>
  <img src="https://img.shields.io/badge/status-in%20development-orange" alt="Status: In development">
  <img src="https://img.shields.io/badge/addons-free-brightgreen" alt="Addons: Free">
  <img src="https://img.shields.io/badge/platform-World%20of%20Warcraft-18242E" alt="Platform: World of Warcraft">
  <img src="https://img.shields.io/badge/architecture-modular-0969B3" alt="Architecture: Modular">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#addon-catalog">Addons</a> ·
  <a href="#client-compatibility">Compatibility</a> ·
  <a href="#getting-started">Get Started</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#contributing">Contribute</a> ·
  <a href="#financial-contributors">Support</a>
</p>

---

## Overview

Warcraft [KK] is an independent software ecosystem for World of Warcraft, designed around small, extensible addons that can work together without requiring users to install features they do not need.

Our goal is to make the game more convenient and enjoyable while keeping resource usage low, respecting player privacy, and supporting multiple game clients. The ecosystem will combine shared in-game services, optional modules, an independent desktop companion, developer tools, and community-created extensions.

All official [KK] addon functionality and updates are intended to remain freely accessible. Financial contributions are voluntary.

> **Project status:** The ecosystem is in its foundation phase. Guildmate is an existing project being prepared for integration; other capabilities described here are planned unless explicitly identified as released. This repository does not yet establish the availability of an installable [KK] suite.

<!-- DEMONSTRATION: Add an actual screenshot or animated GIF once available.
<p align="center">
  <img src="docs/assets/demonstrations/overview.gif" alt="Warcraft [KK] demonstration" width="800">
</p>
-->

---

## Addon Catalog

The following is the initial product direction, not a list of available downloads.

| Product | Purpose | Status |
| --- | --- | --- |
| **Kokonut Core [KK]** | Shared runtime, compatibility interfaces, settings, and module services | Planned |
| **Guildmate [KK]** | Guild management and quality-of-life tools | Existing project; integration planned |
| **Companion [KK]** | Desktop addon discovery, installation, updates, backups, and recovery | Planned |
| **Workshop [KK]** | Public developer tools, API definitions, examples, and module templates | Planned |
| **Community extensions** | Independently developed modules using the public [KK] API | Planned |

Additional modules and integrations will be introduced as the foundation matures. Official modules will be independently installable, with shared dependencies installed only when required.

### Companion [KK]

The planned desktop application will provide a single place to discover and manage [KK] addons across supported World of Warcraft installations. Its initial focus will be reliable package installation, verified updates, backups, and rollback. Account registration will not be required for ordinary local addon management.

<!-- Add the verified Companion download and demonstration here after its first release. -->

---

## Client Compatibility

[KK] is designed for reuse across World of Warcraft clients, with differences handled through a shared compatibility layer where practical. Support will be declared per addon and release rather than assumed across the entire suite.

| Client | Current ecosystem target |
| --- | --- |
| Forever | Initial development and testing target |
| Retail (Mainline) | Planned compatibility target |
| Classic Era and other Classic variants | Future evaluation |

A target listed here does not imply that every module has been tested or released for that client. Consult individual release notes for supported clients and known limitations when packages become available.

---

## Getting Started

No suite-wide installation procedure is available yet. Once the initial distribution infrastructure is ready, official packages and installation instructions will be published through this repository's [Releases](https://github.com/kokonutkrew/kk-warcraft/releases) page.

Planned installation options:

- **Companion [KK]:** Discover, install, and update compatible packages from the official catalog.
- **Manual installation:** Download a compatible release and extract the documented addon folders into the selected client's `Interface/AddOns` directory while the game is closed.
- **CurseForge:** Selected official addons may also be distributed through CurseForge, subject to applicable platform requirements.

Use official release links and consult package-specific requirements before installing. Never share account credentials with an addon manager.

---

## Design Principles

- **Modularity:** Install only the features you need.
- **Performance:** Favor event-driven behavior, lazy initialization, and bounded resource use.
- **Portability:** Reuse shared code across supported game clients without bypassing client restrictions.
- **Reliability:** Verify official releases and preserve user settings through updates.
- **Privacy:** Avoid mandatory telemetry and unnecessary data collection.
- **Accessibility:** Keep official addon functionality and updates free.
- **Extensibility:** Provide documented interfaces for independent community developers.

---

## Documentation

This README is the initial public overview. Detailed installation, troubleshooting, compatibility, and developer documentation will be linked here as it becomes available.

| Resource | Location |
| --- | --- |
| Official downloads and release notes | [GitHub Releases](https://github.com/kokonutkrew/kk-warcraft/releases) |
| Bug reports and feature requests | [GitHub Issues](https://github.com/kokonutkrew/kk-warcraft/issues) (when enabled) |
| Workshop [KK] and API documentation | [kk-warcraft-sdk](https://github.com/kokonutkrew/kk-warcraft-sdk) (SDK in development) |

---

## Roadmap

- [ ] Establish repository standards and the release package specification.
- [ ] Publish the initial verified addon package and update catalog.
- [ ] Build Companion [KK] with installation, updates, and recovery.
- [ ] Establish Kokonut Core [KK] and integrate Guildmate.
- [ ] Validate compatibility across additional WoW clients, beginning with Retail.
- [ ] Publish the initial SDK and developer documentation.
- [ ] Enable curated community module discovery.
- [ ] Explore optional Discord, AI, and connected services.

The roadmap describes intended development, not guaranteed release dates or functionality.

<!-- Add a link to the verified GitHub Project board once it is configured. -->

---

## Related Projects

| Repository | Responsibility |
| --- | --- |
| [kk-warcraft](https://github.com/kokonutkrew/kk-warcraft) | Public ecosystem hub, official releases, and user resources |
| [kk-warcraft-dev](https://github.com/kokonutkrew/kk-warcraft-dev) | Private engineering and release infrastructure |
| [kk-warcraft-sdk](https://github.com/kokonutkrew/kk-warcraft-sdk) | Public SDK repository; developer tools in development |
| [kk](https://github.com/kokonutkrew/kk) | General-purpose development toolkit; access subject to repository visibility |

Independent developers will be able to maintain compatible modules in their own repositories once the SDK is available.

---

## Contributing

We welcome feedback, testing, documentation, translations, accessibility improvements, bug reports, and ideas. Community members will also be able to build independent modules using the planned public SDK.

Please use the public issue tracker when available. Include the affected addon, game client and build, addon version, reproduction steps, and relevant error output. Remove personal or account information before sharing logs.

Formal module submission, contribution, and review guidelines will be published as the ecosystem develops. Community modules will be distinguished from official [KK] products; compatibility does not imply endorsement.

### Security

Please do not post exploitable security vulnerabilities or sensitive information in a public issue. A private reporting channel will be documented before public software distribution begins.

---

## About [KK]

[KK] stands for Kokonut Krew and also reflects `kk`, the familiar online shorthand for okay. We build approachable, reliable software with a community-minded outlook and a subtle island influence. The goal is to make the experience a little easier for players and developers alike.

---

## Contributors

Thank you to everyone who helps build, test, document, translate, and improve the [KK] ecosystem. Contributions extend beyond writing code, and we intend to recognize the people behind them.

<!-- Add a repository-specific contributor gallery and contributors.md link once populated.
<a href="https://github.com/kokonutkrew/kk-warcraft/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=kokonutkrew/kk-warcraft" alt="Warcraft [KK] repository contributors">
</a>
-->

---

## Financial Contributors

Developing and maintaining [KK] takes time, testing, infrastructure, and ongoing care. Voluntary financial support can help sustain that work, including compatibility updates, hosting, security, and community resources.

Official addon downloads, updates, and functionality will not require financial contributions. Supporters do not receive exclusive addon features in exchange for funding.

Funding links and supporter recognition will be added when official funding channels are established. Donations are entirely optional.

<!-- Add verified funding links and .github/FUNDING.yml when configured. Keep solicitation outside the game. -->

---

## License and Acknowledgments

The [KK] ecosystem will use component-specific licensing. Official addons are intended to be free to use with readable source code; the public SDK is intended to use the MIT license. The license and third-party notices accompanying each distributed component will govern its use and redistribution.

This README does not itself grant a software license. Project branding and third-party intellectual property remain subject to their respective owners' rights.

Warcraft [KK] is an independent project and is not affiliated with, endorsed by, or sponsored by Blizzard Entertainment. World of Warcraft and Warcraft are trademarks or registered trademarks of Blizzard Entertainment, Inc., in the United States and/or other countries.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/signature-dark.svg">
    <img src="assets/branding/signature-light.svg" alt="everything&#x27;s kk 🌴 · Built by Kokonut Krew · [KK]">
  </picture>
</p>
