<p align="center"><img src="assets/banner.svg" alt="Regan Yates — Homelab: useful systems for everyday life" width="100%"></p>

<p align="center">
  <a href="docs/features.md">Feature tour</a> ·
  <a href="docs/architecture.md">Architecture & decisions</a> ·
  <a href="docs/roadmap.md">What's next</a> ·
  <a href="https://github.com/rjyates">About me</a>
</p>

# A homelab built around everyday life

A personal environment for **systems integration, automation, self-hosting, and interface design**. The project brings household controls and specialized services into a consistent desktop and mobile experience.

Home Assistant is the hub. Around it are connected devices, specialized services, a local Obsidian knowledge system, and ongoing experiments. **Vera is the in-development local AI assistant envisioned to complement this environment**, with curated knowledge access and human approval for consequential actions.

This **public case study** explains the system's capabilities, responsibilities, and design tradeoffs. Implementation source and operational records are maintained privately.

## Explore the work

| Area | What it brings together |
| :--- | :--- |
| **Home dashboard** | Catppuccin styling, Bubble cards, responsive desktop/mobile layouts, room controls, and navigation to focused pages. |
| **Lighting & routines** | Presence-aware lighting, sunset and scheduled behavior, room/device controls, wind-down scenes, and manual overrides. |
| **Planner** | Calendar events, tasks, flexible recurring chores, and a compact daily preview. |
| **Self-hosted calendar** | A custom frontend backed by Radicale/CalDAV, deployed as a Home Assistant local app and connected to the Planner in test mode. |
| **Media & cameras** | Living-room music/TV controls, camera views, and existing event-notification workflows. |
| **Personal information** | Focused email, financial administration, career/learning, and wearable-summary interfaces. Only the feature design is documented here. |
| **Knowledge & recovery** | Selected Obsidian shortcuts, technical documentation, and an encrypted off-device vault backup with an initial verified restore. |
| **Operations & access** | A System Health dashboard, private remote connectivity, service administration, and local voice components. |

**[Read the feature tour →](docs/features.md)**

## System at a glance

```mermaid
flowchart TD
    UI[Desktop and mobile dashboards] --> HA[Home Assistant on a mini PC]
    HA <--> Devices[Lighting and connected devices]
    HA <--> Services[Media, cameras, messaging and integrations]
    HA <--> Calendars[Google Calendar and CalDAV test calendar]
    HA --> Links[Selected knowledge shortcuts]
    Links --> Obsidian[Local Obsidian vault]
    Obsidian --> Backup[Encrypted off-device vault backup]
```

The diagram summarizes responsibilities, not network topology. Obsidian shortcuts open selected notes; they do not give Home Assistant general access to the vault. The backup is a separate workflow.

## Design decisions

- **Separate responsibilities.** Home Assistant coordinates devices and dashboards. Specialized services own their records, and Obsidian holds personal knowledge.
- **Keep controls predictable.** Scheduled actions and presence detection need to work alongside manual overrides.
- **Design for daily use.** Desktop and mobile share useful controls while showing different amounts of information.
- **Verify recovery.** Backup creation, restore testing, service availability, and deployment status are separate checks.

The [architecture](docs/architecture.md) and [feature tour](docs/features.md) explain the boundaries and the evidence behind the documented work.

## Vera: the next assistance layer

Vera is my evolving personal AI assistant project. The long-term direction includes information retrieval, administrative preparation, planning, and scoped Home Assistant interaction. Integration and deployment status belong to the project's current implementation records.

The case study treats AI-assisted workflows and home automation as distinct responsibilities, with human review for consequential actions.

**[Current boundaries and future work →](docs/roadmap.md)**

## Scope and status

Documentation assembled **October 22, 2026**, from existing technical records and recently verified work. This is a dated project overview, not a live availability report or an assertion that every configured integration is healthy.

No private dashboard exports, secrets, personal schedules, account data, or device inventories are included. Planned hardware is deliberately separate from the current mini-PC/Surface setup. Technical implementation lives in its appropriate private projects rather than being copied into this showcase.
