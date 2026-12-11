# Changelog

## 0.1.8

- Add the optional `require_mount` job option; the job is skipped without
  creating folders unless a mounted disk or share lies between `/media`,
  `/share` or `/backup` and the local folder
- Remember the `nextcloudcmd` sync database (`.sync_*.db`) once it exists and
  skip the job if it disappears later, for example on an empty or wrong disk
- Add a "Reset sync database check" MQTT button per job to intentionally start
  a fresh sync

## 0.1.7

- Make `exclude` optional so a new sync job can be saved without exclude
  patterns; only `id`, `name`, `enabled`, `local` and `remote` are required

## 0.1.6

- Make `upload_limit` and `download_limit` optional so a new sync job can be
  saved without entering bandwidth limits; an empty value means unlimited

## 0.1.5

- Start the app even if the storage of a sync job is not available, for example
  a disconnected USB disk; only the affected job is skipped and reported as an
  error until the storage is back
- Create a missing local folder only if its parent exists, so a disconnected
  disk or network share is no longer recreated on internal storage

## 0.1.4

- Add the `debug` option, which runs `nextcloudcmd` with `--logdebug` and writes
  its redacted output to the app log for troubleshooting
- Install the Qt SQLite driver so `nextcloudcmd` no longer warns that
  `QSQLITE` is not loaded
- Keep the result of the previous run in the status sensors while a sync is in
  progress instead of reporting `OK` during every attempt; a new `running`
  attribute shows an active sync
- Keep an unresolved error across app restarts and when a run is cancelled

## 0.1.3

- Add one MQTT button per job to acknowledge the current warning or error
- Keep acknowledged issues at `OK` while identical occurrences continue
- Persist acknowledgements across restarts and reset them after a successful sync

## 0.1.2

- Keep the configured job interval when an individual file is temporarily blocked
- Report temporary file blocks as warnings without increasing the failure counter
- Normalize the MQTT status sensor to `OK`, `warning`, or `Problem`
- Log the estimated time at which Nextcloud may retry a blocked file

## 0.1.1

- Report temporarily blacklisted files with concise error details
- Honor the Nextcloud retry delay instead of immediately retrying blocked files

## 0.1.0

- Initial experimental release
- Bidirectional folder synchronization through `nextcloudcmd`
- Multiple configurable sync jobs
- Persistent job status and bounded retries
- MQTT Discovery status and error sensors
- Pre-built `amd64` and `aarch64` images
