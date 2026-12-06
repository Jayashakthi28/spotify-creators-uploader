# Changelog

All notable changes to this project are documented here. The format is based
on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.3] - 2026-12-07

### Fixed

- The Review step gets a 180 s budget of its own, never below the configured
  `step_timeout_s` (30 s by default). Spotify mounts Review only after it has
  saved the details and the thumbnail: about 20 s for the small local test video
  but more than 30 s for a 101 MB / 11-minute episode (2026-12-07), so fresh
  uploads and resumes both failed with `next step failed: none of [...]
  became visible within 30s`. The wait after Next and the Publish click now use
  the longer budget; every other step keeps `step_timeout_s`.

## [0.1.2] - 2026-12-06

### Fixed

- The wizard waits for the Review step to mount before probing for the legacy
  Now/Schedule radios. Spotify shows Review only after it saves the details and
  the custom thumbnail (about 20 s on a live 2026-12-06 run), so the 5 s probe
  straight after Next declared "publishes now by default" and clicked Publish
  with no publish date selected; the wizard stayed on Review with "Required" and
  the upload timed out. The probe now runs once the Publish button is visible.
- Resuming a draft that already has a custom thumbnail confirms Spotify's
  "Delete thumbnail?" dialog before re-uploading. The upload tile only returns
  after that confirmation, so the thumbnail step used to time out on resume.

## [0.1.1] - 2026-12-06

### Fixed

- The publish-date choice is optional. Spotify's December 2026 wizard dropped the
  Now/Schedule radios from its Review step, which now has a single `Publish` button
  and publishes immediately; the uploader used to fail the `next` step waiting for a
  radio that no longer exists. It now probes briefly, selects "Now" only when the
  radios are present (editor-style pages and older UI), and otherwise reports
  "wizard publishes now by default" and goes straight to Publish.
- `prepare` no longer starts the video late. Without an MP4 edit list, libx264's
  B-frame delay put the first frame at 0.083 s, outside Spotify's 50 ms rule; the
  container now uses `+negative_cts_offsets`.
- `prepare` drops the AAC encoder's 1024 priming samples (after resampling to
  48 kHz) so the audio plays in sync without an edit list.

### Added

- `spec_issues` checks that the first video frame is within 50 ms of time 0, and
  `MediaInfo` gains `video_start_s` (default `0.0`, so existing callers still work).

## [0.1.0] - 2026-11-07

Initial public release.

### Added

- The library also exports `interactive_login`, session status helpers
  (`load_storage_state`, `summarize`) and the video helpers (`probe_media`,
  `spec_issues`, `prepare_for_spotify`), so a host application can run the whole
  flow without shelling out to the CLI.
- `spotify-uploader` command-line tool and importable `spotify_uploader`
  library for publishing video podcast episodes to Spotify for Creators
  through a saved headless Playwright session.
- One-time interactive login that saves a reusable session, plus
  `import-session` for a Playwright `storage_state.json` or a browser-exported
  cookie list.
- `status` for offline session/show/ledger state and `check` for a headless,
  online session check.
- `shows` to list the account's shows, select a default show, and guard
  publishes against a show whose setup is unfinished; `--show-id` overrides
  per command and `--home` keeps a second Spotify account separate.
- `prepare` to re-encode a video to Spotify's video specs, with a
  report-only `--check` mode.
- `upload` with title/description, explicit-content flag, custom 16:9
  thumbnail, `--dry-run`, `--force`, `--resume-draft`, `--debug-dir` failure
  artifacts, progress on stderr, and a JSON result on stdout.
- `doctor` to diagnose the install, saved session, show, and (with
  `--rehearse`) the whole upload wizard without publishing.
- `install-browser` to install the Chromium build Playwright drives.
- SHA-256 idempotency ledger that skips a video already published from this
  machine.
- Stable exit codes and one-line JSON error output for scripting and cron.
- Typed public Python API: `SpotifyCreatorsUploader`, `UploaderConfig`,
  `EpisodeRequest`, `PublishedEpisode`, `PublishStatus`, `ShowInfo`, and the
  package error types, shipped with `py.typed`.

### Notes

- Unofficial project; it automates Spotify for Creators' web UI because no
  public upload API exists. It can break when Spotify changes the site and may
  conflict with Spotify's terms or guidelines on automated access.
- Verified live only on macOS against a personal account.
