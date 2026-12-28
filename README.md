# StashDB Sync

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/evolite/StashDBSync/badge)](https://scorecard.dev/viewer/?uri=github.com/evolite/StashDBSync) [![Quality gate](https://sonar.slashdir.net/api/project_badges/measure?project=StashDBSync&metric=alert_status&token=sqb_241247354e90b274c668e6606a21a08be8534bf5)](https://sonar.slashdir.net/dashboard?id=StashDBSync) [![Security rating](https://sonar.slashdir.net/api/project_badges/measure?project=StashDBSync&metric=security_rating&token=sqb_241247354e90b274c668e6606a21a08be8534bf5)](https://sonar.slashdir.net/dashboard?id=StashDBSync)

A Stash plugin that keeps your performer and studio favorites in sync with StashDB (and other stash-boxes). There’s some other plugin that does the same, but i don’t think they sync to other stashbox instances or fetch from stashbox instances.

## Use

Once enabled, favoriting a performer or studio in Stash syncs upstream automatically.

Two tasks are available under Settings → Tasks (and in the plugin's settings):

- Sync All Favorites — push all your current Stash favorites up to StashDB. Run once after installing.
- Pull Favorites from StashDB — bring favorites you made on a stash-box website into Stash, where supported (StashDB works; some boxes like ThePornDB don't expose favorites and are skipped). Run it whenever you want; it only adds favorites, never removes them.

## Settings

- Sync Performers / Sync Studios — turn each on or off.
- Verbose Logging — also log items that were skipped (e.g. not linked to StashDB).