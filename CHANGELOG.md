# Changelog

## [0.3.1] - 2026-12-22

### Fixed

- Passes n8n's verification scanner (`@n8n/scan-community-package`), which
  rejected 0.3.0 and 0.2.3 under its current rules: the credential shows the
  EmailSherlock icon, inputs and outputs use `NodeConnectionTypes.Main`, the
  operations are listed alphabetically (Verify Email stays the default), and
  errors leave the node as `NodeApiError` or `NodeOperationError`. A network
  failure without any response now arrives as an API error with n8n's own
  message instead of the raw one.

## [0.3.0] - 2026-12-21

### Changed

- The node and the credential test call `https://api.hostsherlock.com`. Until
  0.2.3 both called `https://api.emailsherlock.com`, the API's previous host
  name. The old host keeps working until a date announced separately; update
  the node before then. Both now read one constant (`API_BASE_URL`) instead of
  carrying the host twice.
