Repositories created with older Sno preview versions are not compatible with v0.2. See the upgrade guide below.
Some command names and argument syntax have changed. See the documentation for more information.

_ℹ️ A reminder that compatibility for 0.x releases (software or repositories) isn't guaranteed, Sno is evolving quickly and things will change. However, we aim to provide the means to upgrade existing repositories between 0.x versions and to 1.0._

## v0.2: To upgrade a v0.0/v0.1 repository

1. Commit any outstanding changes to the repository
1. Install Sno v0.2 — see the [README](../blob/master/README)
1. Make an empty directory for your upgraded repository (`mkdir /path/to/new`)
1. Run `sno upgrade 00-02 /path/to/old-repo.sno /path/to/new {layer}` where `{layer}` is the name of the layer in your old repository.
1. Your data, changes, and branch/tag/commit histories will be preserved, along with commit dates/times/authors. **Commit hashes will change.**
