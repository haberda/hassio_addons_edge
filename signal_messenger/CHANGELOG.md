# Changelog since 0.102.1
- Merge pull request #274 from haberda/dependabot/github_actions/peter-evans/repository-dispatch-4.0.2

build(deps): bump peter-evans/repository-dispatch from 4.0.1 to 4.0.2 
- build(deps): bump peter-evans/repository-dispatch from 4.0.1 to 4.0.2

Bumps [peter-evans/repository-dispatch](https://github.com/peter-evans/repository-dispatch) from 4.0.1 to 4.0.2.
- [Release notes](https://github.com/peter-evans/repository-dispatch/releases)
- [Commits](https://github.com/peter-evans/repository-dispatch/compare/v4.0.1...v4.0.2)

---
updated-dependencies:
- dependency-name: peter-evans/repository-dispatch
  dependency-version: 4.0.2
  dependency-type: direct:production
  update-type: version-update:semver-patch
...

Signed-off-by: dependabot[bot] <support@github.com> 
- fix: survive an invalid SIGNAL_CLI_CMD_TIMEOUT option

A stale non-numeric value made the numeric test in options.sh fail under set -e, so cont-init died before writing options.env and every service crash-looped with no clue about the cause. Validate the option instead: warn, fall back to the upstream default, and keep starting. The script paths are now overridable via environment variables (same pattern as healthcheck.sh) so the timeout handling is covered by tests. 
