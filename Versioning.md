<!-- Generated from ROADMAP.md by scripts/wiki-sync.sh – do not edit here. -->

## Versioning

Semantic versioning, pre-1.0 with a fixed rule so the numbers stay informative:

| Change | Version |
|---|---|
| New feature, new field, new page, database migration | `0.<minor>.0` – 0.10.0, 0.11.0, 0.12.0 … |
| Bug fix only, no new function, no migration | `0.<minor>.<patch>` – 0.10.1, 0.10.2 … |
| First stable release | `1.0.0` |

Rules:

- A migration always means a new minor version, so "do I need a backup before
  updating?" depends only on the second number.
- Patch releases never change the database schema and never remove a feature, so
  they are safe on a running practice.
- Breaking changes are allowed before 1.0.0, but they are called out in the
  release notes.
- Dates in the repository, in releases and in the app: `TT.MM.JJJJ`. Units metric.

### What 1.0.0 requires

- Data model settled: no migration that rewrites patient data, only additive ones.
- Backup and restore in the UI, tested on a real copy of a practice database.
- Reports, handouts and summaries printed without manual fixes.
- Every "Next" item on this roadmap done or moved to a later release on purpose.
- One full release cycle (four weeks) on the live practice instance without a
  data-loss incident.

After 1.0.0 the same table applies with the major digit in front: features bump
`1.<minor>.0`, fixes `1.<minor>.<patch>`, breaking changes `2.0.0`.

## Release process

1. Bump `internal/version/version.go` according to the table above; update the
   release notes and the roadmap's Done section.
2. Run `make check` locally. The Forge pipeline additionally runs fuzz targets and
   scans the release image with Trivy.
3. Commit and create the annotated tag `vX.Y.Z`. Push to the two supported remotes
   explicitly (never use the multi-push `origin`, which also targets GitLab):
   `git push forge-helios:physiobase master vX.Y.Z` and
   `git push github master vX.Y.Z`.
4. Wait for both Forge pipelines (master and tag) to finish successfully. Confirm
   that the tag pipeline published `forge.gpl-nas.de/physiobase:vX.Y.Z` and
   `:latest` and that the image scan completed.
5. Create a GitHub release with the English changelog:
   `scripts/github-release.sh vX.Y.Z [notes.md]`. Include highlights, details and
   upgrade instructions. Every release from 0.15.0 on gets a changelog.
6. Sync the GitHub wiki without targeting GitLab:
   `env WIKI_URL=https://github.com/dobo290/physiobase.wiki.git scripts/wiki-sync.sh`.
7. Deploy only the published tag. On helios use
   the operator's deploy script; verify the version and `healthz` on
   both Live and Demo. Never build a deployment image locally.
