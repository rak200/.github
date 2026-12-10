# Roadmap

Pending work, ordered. Released history lives in [CHANGELOG.md](CHANGELOG.md); a delivered entry
is **removed** by the pull request that delivers it, not annotated as done.

## Planned

1. **`php.yml` runs a database job beside the matrix** (#185), behind a `databases` input that
   only the `php-database` variant passes, as rak200/workflow's
   [RFC 0001](https://github.com/rak200/workflow/blob/master/docs/proposals/0001-databases-in-the-pipeline.md)
   decided. The variant waits on this release.
