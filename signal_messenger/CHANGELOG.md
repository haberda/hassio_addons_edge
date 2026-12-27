# Changelog since 0.102.0
- Merge pull request #272 from haberda/feat/attachment-retention

feat: add optional attachment retention 
- feat: add optional attachment retention

- Add ATTACHMENT_RETENTION_DAYS, off by default. When set, a new s6 service
  deletes older files in /config/attachments at startup and then daily.
- Log only the file count and space freed, never file names.
- Note in the web UI and docs that deleting an account's local data leaves
  its attachments behind.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com> 
- Merge pull request #271 from haberda/feat/account-removal

feat: add account unlinking and local data deletion 
- feat: add account unlinking and local data deletion

- Web UI: add Unlink account and Delete local data to Account & devices.
  Both need the account typed out, which the gateway also checks.
- Keep deletion of the Signal account itself unavailable.
- Tests: replace browser waits that the UI's CSP could block at random.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com> 
- Merge pull request #270 from haberda/fix/health-schedule-status

fix: detect hung signal-cli and reject invalid schedules 
- fix: detect hung signal-cli and reject invalid schedules

- Health check: in JSON-RPC modes, also check that signal-cli answers.
- Options: replace an invalid AUTO_RECEIVE_SCHEDULE with the default so it
  no longer stops the REST API from starting.
- Web UI: clear the old status when a refresh fails, renew the session
  token on refresh, and keep the default device name after linking.

Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com> 
- Merge pull request #268 from haberda/dependabot/github_actions/frenck/action-addon-linter-2.21.3

build(deps): bump frenck/action-addon-linter from 2.21.2 to 2.21.3 
- build(deps): bump frenck/action-addon-linter from 2.21.2 to 2.21.3

Bumps [frenck/action-addon-linter](https://github.com/frenck/action-addon-linter) from 2.21.2 to 2.21.3.
- [Release notes](https://github.com/frenck/action-addon-linter/releases)
- [Commits](https://github.com/frenck/action-addon-linter/compare/v2.21.2...v2.21.3)

---
updated-dependencies:
- dependency-name: frenck/action-addon-linter
  dependency-version: 2.21.3
  dependency-type: direct:production
  update-type: version-update:semver-patch
...

Signed-off-by: dependabot[bot] <support@github.com> 
