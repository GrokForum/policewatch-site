# RFC-010: Back secondary archive citations with news sources

**Status:** Draft pull request, DEV.
**Environment:** DEV (branch fix/archive-only-sources).
**Pre-change commit:** dff718a5fc729ac72ee93badcf5a130f72e01eb5 (main).
**Source build:** policewatch-sa e73e3a252171d74f18fb8736c21afaee4c051d2f.

## Changes

Updates leadership/index.html, oversight/index.html and manifest.json from a separate build of policewatch-sa. Six items that previously cited only an unofficial hearing archive now also cite news reports. Domain, workflow, configuration, existing change and licence files remain unchanged.

## Rollback

A forward revert through a new pull request, restoring the content of dff718a5fc729ac72ee93badcf5a130f72e01eb5.
