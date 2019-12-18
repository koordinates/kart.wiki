_ℹ️ A reminder that compatibility for Sno 0.x releases (software or repositories) isn't guaranteed, Sno is evolving quickly and things will change. However, we aim to provide the means to upgrade existing repositories between 0.x versions and to 1.0._

## v0.2

Repositories created with older Snowdrop preview versions are not compatible with v0.2.
Some command names and argument syntax have changed. See the documentation for more information.

1. Commit any outstanding changes to the old repositories
1. Uninstall the old Snowdrop software: `brew uninstall --force snowdrop; brew untap koordinates/snowdrop`
1. Install Sno v0.2 — see the [README](../blob/master/README.md).
1. Make an empty directory for each upgraded repository (`mkdir /path/to/new`)
1. Run `sno upgrade 00-02 /path/to/old-repo.sno /path/to/new {layer}` where `{layer}` is the name of the layer in your old repository.
1. Your data, changes, and branch/tag/commit histories will be preserved, along with commit dates/times/authors. **Commit hashes will change.**
