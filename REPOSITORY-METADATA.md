# Repository metadata standard

This file is the canonical naming and description reference for the Fading Blade GitHub organization.

## Organization description

Independent software organization building practical tools across infrastructure, browser technology, identity, networking, and developer utilities.

## Repository metadata

Use the **Product name** as the README and UI-facing name. All product display names use compact CamelCase with no spaces. The **Suggested repository name** is a GitHub slug (no spaces). Descriptions are intentionally short, consistent, and written to explain the product rather than advertise it.

| Current repository | Product name | Suggested repository name | GitHub description |
|---|---|---|---|
| `BladeChat` | BladeChat | `Blade-Chat` | LAN-based terminal chat with public and private rooms, password protection, and local network discovery. |
| `BladeList` | BladeList | `Blade-List` | Offline-first terminal task manager with priorities, due dates, tags, search, statistics, and export. |
| `BladeNotes` | BladeNotes | `Blade-Notes` | Local terminal notes manager with editing, tags, search, and export; works offline after installation. |
| `BladeStats` | BladeStats | `Blade-Stats` | Cross-platform terminal system monitor for CPU, memory, storage, swap, and network activity. |
| `BladeCNet` | BladeNetworkConsole | `Blade-Network-Console` | Terminal network diagnostics for local device discovery, interfaces, bandwidth, IP information, and listening ports. |
| `BladeOS` | BladeOS | `BladeOS` | Ubuntu-based XFCE live Linux image with Fading Blade utilities and hardened first-boot account defaults. |
| `BladeWeb` | FadingBladeWebsite | `FadingBlade-Website` | Static public website for Fading Blade, featuring the organization overview and project directory. |
| `BladeWeb-ACCS-` | FadingBladeAccountPortal | `Blade-Account-Portal` | Branded web wrapper for the Fading Blade account and identity service. |
| `BP1` | BladeProtocolOne (BP1) | `Blade-Protocol-One` | Browser-side encrypted website packaging and runtime protocol with authenticated objects, integrity checks, and Service Worker delivery. |
| `BP1P` | BladeProtocolOneProxy (BP1P) | `Blade-Protocol-One-Proxy` | Portable client and trusted-node proxy system for publishing approved web applications through signed directory manifests. |
| `BAC` | BladeAccountCard (BAC) | `Blade-Account-Card` | File-based cryptographic identity system with encrypted credentials, browser-side challenge signing, and a Cloudflare Pages/D1 backend. |
| `BladeControl` | BladeControl | `Blade-Control` | Self-hosted infrastructure monitoring portal with lightweight device agents, secure enrollment, and real-time inventory. |
| `BladeWiper` | BladeWiper | `Blade-Wiper` | GitHub repository maintenance tool for rewriting default-branch history and optionally removing non-default refs. |
| `BladeCore` | BladeCore | `Blade-Core` | Locally bundled foundation for Chromium extensions: shared UI, storage, messaging, APIs, diagnostics, and packaging tools. |
| `.github` | FadingBladeOrganizationDefaults | Keep `.github` | Organization-wide GitHub community health files and public profile defaults. GitHub reserves this repository name for organization defaults. |

## Naming rules

- Use the compact no-space product name in page titles, README headings, project cards, and user-facing UI.
- Keep short identifiers such as BP1, BP1P, and BAC where they are protocol names, file formats, command names, or established technical identifiers.
- Use one clear sentence for each GitHub description. Avoid slogans, vague claims, and implementation detail that belongs in the README.
- Do not imply that a project is open source unless its actual license permits that. BAC is source-available under its own license; BladeCore currently has no selected license.
- A repository rename changes its URL slug. Before applying the suggested slugs, update hard-coded clone URLs, raw GitHub URLs, badges, deployment integrations, and references in other repositories. GitHub redirects help with many links, but they should not replace checking those dependencies.

## Application status

The README titles, opening summaries, organization profile, and duplicate footer cleanup have been applied. Suggested repository slugs and GitHub description text are documented here; GitHub repository settings and the organization bio still need to be updated through GitHub's repository/organization settings.
