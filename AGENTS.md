# Tube Archivist scripts and manager

- Keep existing offline import helpers available. The web manager lives in `manager/`.
- Before deleting media, persist and verify native `ta_download` ignore entries.
  Never replace this with deletion alone or asynchronous `ignore-force` extraction.
- Use the Tube Archivist video API for deletion so playlists and related records
  receive native cleanup. Do not unlink media directly.
- Keep secrets and per-job manifests out of Git. Manifests preserve metadata and
  progress, not media backups. Never imply deleted media can be restored from them.
- Deployment lives in the adjacent docker-containers checkout under
  `tubearchivist/manager.compose.yml`. Build with `--builder server-isolated`;
  recovery/startup uses `up -d --no-build`.
- Test with `python3 -m unittest discover -s tests -v`.
- Channel type statistics use exact keyed Elasticsearch filters for `streams` and
  `shorts`, including zero values. Keep type count links scoped to the selected
  channel and type; sorting/filtering happens before pagination.
- Offline import GUI operations live in `manager/imports.py` and `/imports`.
  Restrict directory browsing to `IMPORT_ROOTS`, refuse symlinks/collisions/stale
  previews, preserve unrelated JSON and back up original sidecars before changes.
  Never test file mutation on owner media: use task-owned fixture directories.
- Tube Archivist v0.6.1 validates media requests independently of the index.
  Offline channels need a UC prefix plus 22 URL-safe ID characters and videos
  need 11. Verify authenticated byte ranges and thumbnails after indexing.
  The native scanner is flat and may convert or remove staged files. Keep
  originals read-only and verify copies against supplied checksums. Distinct
  recordings can share a YouTube ID, so compare file hashes before deduplicating.
- Channel customization display reads native channel/global APIs and distinguishes
  explicit zero/false overrides from inheritance. Do not return unrelated global
  settings; mark inherited values unknown if the global API is unavailable.
- Keep public browser captures in `docs/screenshots/` with sample archive data.
  Refresh the affected images and manifest.json checksums after visible UI changes.
  Only the desktop Overview is primary and embedded in the root README.
