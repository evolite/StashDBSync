# StashDB Sync

[![CodeQL](https://github.com/evolite/StashDBSync/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/evolite/StashDBSync/actions/workflows/github-code-scanning/codeql) [![Dependabot enabled](https://img.shields.io/badge/Dependabot-enabled-brightgreen?logo=dependabot)](https://github.com/evolite/StashDBSync/security) [![License](https://img.shields.io/github/license/evolite/StashDBSync)](https://github.com/evolite/StashDBSync/blob/master/LICENSE)

A Stash plugin that keeps your performer and studio favorites in sync with StashDB (and other stash-boxes). There’s some other plugin that does the same, but i don’t think they sync to other stashbox instances or fetch from stashbox instances.

## Use

Once enabled, favoriting a performer or studio in Stash syncs upstream automatically.

Two tasks are available under Settings → Tasks (and in the plugin's settings):

- Sync All Favorites — push all your current Stash favorites up to StashDB. Run once after installing.
- Pull Favorites from StashDB — bring favorites you made on a stash-box website into Stash, where supported (StashDB works; some boxes like ThePornDB don't expose favorites and are skipped). Run it whenever you want; it only adds favorites, never removes them.

## Settings

- Sync Performers / Sync Studios — turn each on or off.
- Verbose Logging — also log items that were skipped (e.g. not linked to StashDB).