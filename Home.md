# Scrying Glass Wiki

Welcome to the Scrying Glass documentation hub. Use this index to reach every documentation file in the supplied source snapshot, including the encounter-feature guides and SQL reference.

Documentation baseline: `features/development`, commit `4f401b4adfca92e9c9599aea8924c14efb49aea4`. Application version labels and SQLite schema versions are separate; the current source initializes schema v6.

## Start here

1. Read [Project overview and installation](ReadMe) for requirements, configuration and startup.
2. Complete first-login setup using [User Management](User-Management).
3. Follow the [User Guide](User-Guide) to prepare and run an encounter.
4. For a managed Linux installation, follow [Systemd Deployment](Systemd-Deployment).

## Core guides

These pages are included in this wiki archive. Links use the exact wiki page names, including `ReadMe`.

| Documentation | Coverage |
|---|---|
| [Project overview and installation](ReadMe) | Requirements, configuration, launchers and quick start |
| [User Guide](User-Guide) | Campaigns, rosters, setups, imports, battle actions and reactions |
| [User Management](User-Management) | First login, roles, accounts, logout and recovery |
| [Systemd Deployment](Systemd-Deployment) | Linux service installation, upgrades, backups and troubleshooting |
| [SQLite Migration](SQLite-Migration) | Schema upgrades, normalized storage, migration backups and rollback |
| [Technical Documentation](Technical-Documentation) | Architecture, services, APIs, transactions, security and development checks |

## Encounter, interface and reference documentation

These files are not included as pages in the supplied wiki archive. The links therefore open their source-repository counterparts on `features/development`, rather than pointing to nonexistent wiki pages.

| Documentation | Coverage |
|---|---|
| [Encounter Features](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Encounter-Features.md) | Temporary HP, health states, effects, concentration, undo, checkpoints and campaign bundles |
| [Damage and Death Saves](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Corrected-Damage-Logic.md) | Damage resolution, critical hits, death saves, capped healing and turn eligibility |
| [Lair Actions](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Lair-Actions.md) | Initiative-20 lairs, batched damage and conditions, ordering and persistence |
| [Display Connection Stability](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Display-Connection-Stability.md) | Heartbeats, revisions, acknowledgements and in-place reconnection |
| [Encounter Activity Logging](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Encounter-Logging-Fix.md) | Readable event details, concentration/effect logging and exports |
| [Encounter Tools Layout](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Encounter-Tools-Layout.md) | Health, conditions and checkpoint panels and responsive layout |
| [Encounter Tools Visibility and Client Campaign Label](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Encounter-Visibility-and-Client-Campaign.md) | Automatic battle visibility, manual toggles and player campaign labels |
| [Bulk Selection Shortcuts](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Bulk-Select-All-Buttons.md) | Select all, Unselect all and Select dead behavior |
| [Campaign Backups Placement](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Campaign-Backups-Placement.md) | Campaign Setup backup panel, export/import and visibility |
| [Database Schema](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Database-Schema.sql) | SQL table and trigger reference; not a manual migration script |

## Find documentation by task

### Installation, upgrades and recovery

- Installation and configuration: [Project overview](ReadMe).
- Accounts and role-specific access: [User Management](User-Management).
- Service deployment and full-instance backups: [Systemd Deployment](Systemd-Deployment).
- Database upgrades and rollback: [SQLite Migration](SQLite-Migration).
- Encounter undo, checkpoints and portable campaign backups: [Encounter Features](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Encounter-Features.md).

A portable campaign bundle is not a full-instance backup. For disaster recovery, preserve matching code, configuration, the database and uploaded media. Follow the shutdown and backup procedure in the operations guides.

### Running encounters

- Campaigns, characters, monster imports, setup switching and combat: [User Guide](User-Guide).
- Temporary HP, life states, conditions and concentration: [Encounter Features](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Encounter-Features.md).
- Damage, critical hits, death saves and healing: [Damage and Death Saves](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Corrected-Damage-Logic.md).
- Environmental turns and lair actions: [Lair Actions](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Lair-Actions.md).
- Bulk selection: [Bulk Selection Shortcuts](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Bulk-Select-All-Buttons.md).
- Audit details and exports: [Encounter Activity Logging](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Encounter-Logging-Fix.md).

### Player display and interface

- Connection status and reconnect troubleshooting: [Display Connection Stability](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Display-Connection-Stability.md).
- Encounter tools panels: [Encounter Tools Layout](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Encounter-Tools-Layout.md).
- Battle-driven visibility and campaign labels: [Encounter Visibility](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Encounter-Visibility-and-Client-Campaign.md).
- Campaign export/import panel location: [Campaign Backups Placement](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Campaign-Backups-Placement.md).

### Development and database reference

- Modules, route contracts, persistence, security and checks: [Technical Documentation](Technical-Documentation).
- Table and trigger definitions: [Database Schema](https://github.com/dajomas/scrying-glass/blob/features/development/docs/Database-Schema.sql).

## Source repository and publishing notes

- [Scrying Glass repository](https://github.com/dajomas/scrying-glass).
- [Development-branch README](https://github.com/dajomas/scrying-glass/blob/features/development/README.md).
- [Development-branch documentation directory](https://github.com/dajomas/scrying-glass/tree/features/development/docs).

The six core Markdown guides use wiki-relative links. The remaining nine Markdown guides and SQL reference use development-branch repository links. These branch links follow later commits; the baseline above identifies the snapshot reviewed for this index. Updated repository documentation must be committed to that branch before its links show those revisions. Existing wiki guide contents must be updated separately; changing Home does not replace them.

To publish the additional Markdown guides in the wiki, copy each file to the wiki root with its existing filename and replace its repository URL above with the extensionless wiki page name (for example, `Encounter-Features`). Keep the SQL reference linked to the source repository unless a separate readable wiki reference page is created.
