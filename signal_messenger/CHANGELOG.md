# Changelog since 0.102.1
- fix: survive an invalid SIGNAL_CLI_CMD_TIMEOUT option

A stale non-numeric value made the numeric test in options.sh fail under set -e, so cont-init died before writing options.env and every service crash-looped with no clue about the cause. Validate the option instead: warn, fall back to the upstream default, and keep starting. The script paths are now overridable via environment variables (same pattern as healthcheck.sh) so the timeout handling is covered by tests. 
