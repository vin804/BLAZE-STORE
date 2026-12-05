# BLAZE-STORE

**Private release archive for BLAZE.**

This repository is the personal version library for approved, complete BLAZE application releases. It is not the development source repository and is not public.

## Access

- Repository visibility: **Private**
- Intended account: **vin804**
- Do not invite collaborators or change this repository to public visibility.
- Only approved account access should be able to view or download releases.

## Browse and download versions

Use the [Releases page](https://github.com/vin804/BLAZE-STORE/releases) to browse approved versions. Each version will be identified by an immutable tag such as `v4.0.10`, `v4.0.11`, or `v4.0.12`.

Each official release should include:

1. The complete Windows installer, named with its version.
2. A SHA-256 checksum file.
3. Release notes describing the changes.
4. The exact source commit used to build the installer.

Old releases are retained. Do not replace or overwrite an existing release asset; publish a new version instead.

## Release rules

- Publish only complete, tested builds that Vin has approved.
- Build each installer from an identified source commit and verify the package before publishing it.
- Do not publish partial development snapshots or unfinished TEST work.
- Never store business databases, customer records, uploads, backups, `.env` files, passwords, API tokens, recovery keys, or other secrets here.
- Keep business-data backups separate from application releases.

## Current status

The private repository was created on 5 December 2026. No official BLAZE releases or installer assets have been published yet. The first release will be added only after its source and installer are verified.

The source/development repository remains separate: [vin804/easystockpro-dev](https://github.com/vin804/easystockpro-dev). The existing `blaze-workshop` branch and the existing `BLAZE-STORE` branch inside that repository are separate from this release archive and are not changed by it.
