# Changelog

## [0.3.0] - 2026-12-21

### Changed

- The node and the credential test call `https://api.hostsherlock.com`. Until
  0.2.3 both called `https://api.emailsherlock.com`, the API's previous host
  name. The old host keeps working until a date announced separately; update
  the node before then. Both now read one constant (`API_BASE_URL`) instead of
  carrying the host twice.
