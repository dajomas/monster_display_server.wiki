# Scrying Glass Wiki

Welcome to the Scrying Glass documentation hub. Scrying Glass is a self-hosted tabletop encounter manager with a game-master battle interface and a separate live player display.

## Start here

- [Project README](https://github.com/dajomas/scrying-glass#readme) — project overview, requirements, installation, configuration and launch instructions.
- [User Guide](User-Guide) — prepare campaigns and characters, manage battle setups, import monsters and run encounters.
- [User Management](User-Management) — first login, account roles, password changes and account administration.

For a new installation, start with the README, complete account setup using User Management, then follow the User Guide for your first encounter.

## Documentation index

| Documentation | What it covers | Intended audience |
|---|---|---|
| [Project README](https://github.com/dajomas/scrying-glass#readme) | Features, requirements, installation, configuration, launchers and a quick encounter workflow | Everyone |
| [User Guide](User-Guide) | Campaigns, character rosters, battle setups, monster and CSV imports, combat, activity logs and player-display controls | Game masters and players |
| [User Management](User-Management) | Bootstrap credentials, client/admin/superadmin roles, one-time legacy account import, user management, logout and offline account recovery | Administrators |
| [Systemd Deployment](Systemd-Deployment) | Dedicated Linux service account, installation layout, configuration, service unit, first startup, upgrades, backups and troubleshooting | Linux operators |
| [SQLite Migration](SQLite-Migration) | Legacy JSON and SQLite upgrade paths, schema v4, migration backups, validation and rollback | Operators upgrading an installation |
| [Technical Documentation](Technical-Documentation) | Source layout, runtime services, APIs, persistence, transactions, authentication, filtered display state, synchronization and development checks | Developers and technical operators |
| [Database Schema](https://github.com/dajomas/scrying-glass/blob/HEAD/docs/Database-Schema.sql) | SQL reference for the current database tables and triggers; not a manual migration script | Developers and database administrators |

## Installation and operations

### Install a new server

1. Follow the [README installation instructions](https://github.com/dajomas/scrying-glass#readme).
2. Use [User Management](User-Management) to complete first-login setup and create the required accounts.
3. Follow [Systemd Deployment](Systemd-Deployment) if the application should run as a managed Linux service.
4. Open the [User Guide](User-Guide) to prepare your first campaign and encounter.

### Upgrade an existing server

1. Review [SQLite Migration](SQLite-Migration) before starting updated code against existing data.
2. Follow the backup and deployment procedure in [Systemd Deployment](Systemd-Deployment).
3. Check [User Management](User-Management) for one-time account import and role changes.
4. Use the validation steps in [Technical Documentation](Technical-Documentation) and test the encounter workflow in the [User Guide](User-Guide).

## Running encounters

Use the [User Guide](User-Guide) for the complete workflow:

- Create or select a campaign and maintain its character roster.
- Create, save, load, copy or move battle setups.
- Add monsters manually or import compatible files.
- Set initiative, resolve ties and manage battle turns and rounds.
- Apply damage, healing and descriptive buff/debuff actions.
- Customize the player display background and battle-order text size.
- Review, export or clear the activity log.

## Accounts and access

See [User Management](User-Management) for the full permissions and recovery procedures.

- `client`: access to the player display.
- `admin`: access to the battle interface and battle APIs, plus the player display.
- `superadmin`: user management and battle API authorization, plus the player display. The Admin root page redirects this role to `/users`; use an `admin` account for interactive battle administration.

On a fresh installation, bootstrap superadmin credentials are printed once at first account initialization. Current accounts live in SQLite; `security.users` is a one-time legacy migration input, not the ongoing account store.

## Architecture and data

The [Technical Documentation](Technical-Documentation) explains how the Admin and Client applications share runtime state in one Python process, persist structured data in SQLite and deliver filtered player updates over WebSockets.

- Use one application process per storage directory.
- Back up the entire storage directory, including the database and uploaded media, plus configuration, with the application stopped.
- Consult [SQLite Migration](SQLite-Migration) for schema upgrades and rollback limitations.
- Consult the [Database Schema](https://github.com/dajomas/scrying-glass/blob/HEAD/docs/Database-Schema.sql) for table and relationship details.

## Source repository

- [Scrying Glass repository](https://github.com/dajomas/scrying-glass)
- [Project README](https://github.com/dajomas/scrying-glass#readme)
- [Source documentation directory](https://github.com/dajomas/scrying-glass/tree/HEAD/docs)

This wiki index uses wiki-relative links for the five Markdown guides. Publish those files as wiki pages with the names `User-Guide`, `User-Management`, `Systemd-Deployment`, `SQLite-Migration` and `Technical-Documentation`. The README and SQL schema links point to the source repository. Repository links follow its default branch; use revision-specific links when documenting a different deployment revision.
