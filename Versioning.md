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

1. `internal/version/version.go` bump according to the table above.
2. Format, lint and test locally the way CI does: `gofumpt -l -extra .`,
   `go vet ./...`, `golangci-lint run ./...`, `govulncheck ./...`,
   `go test -race -count=1 ./...`.
3. Commit and annotated tag `vX.Y.Z`, then `git push origin master --tags`. `origin`
   has three push URLs (own forge, GitHub, GitLab), so one push publishes to all
   of them; check that every remote reports success.
4. Watch the pipeline on the forge (tidy, format, lint, vulncheck, test, build, image).
5. CI publishes `forge.gpl-nas.de/physiobase:vX.Y.Z` and `:latest`.
6. Create a GitHub release with the changelog: `scripts/github-release.sh vX.Y.Z`
   (or `scripts/github-release.sh vX.Y.Z notes.md` for a longer changelog). The
   release notes are in English and name the highlights, the details and the upgrade
   step. Every release from 0.15.0 on gets a changelog; earlier tags have none.
7. `scripts/wiki-sync.sh` mirrors `ROADMAP.md` into the GitHub wiki.
8. Update both running instances from the published image – never build locally:
   `podman-compose pull && systemctl restart physio` and the same in
   `/nvme/container/physio-demo`. Then check `healthz` and the version on the login
   page of both.
