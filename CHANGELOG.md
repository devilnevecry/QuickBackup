# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Dropped Python 3.9 (end-of-life; current GitHub `ubuntu-latest` runners
  no longer provide it). `requires-python` is now `>=3.10` and the CI matrix
  covers 3.10-3.13 (3.13 added).

## [2.0.0] - 2026-10-23

Predictable ZIP/TAR backups with a manifest and SHA-256 checksums; one command,
one archive, no magic.

### Added

- Recursive directory backups, including empty folders, in ZIP, TAR, `tar.gz`
  and `tar.xz` formats (multiple sources are stored under their own names).
- Atomic archive writing: the archive is written to a temporary `.part` file
  and renamed into place, so an interrupted run never leaves a half-written
  archive behind.
- Manifest `<archive>.manifest.json` next to every archive: size, SHA-256,
  file count, source volume and the list of skipped entries.
- `--verify` to re-read the archive and cross-check it against the manifest.
- `--exclude GLOB` filters (repeatable), `--dry-run` plan output, `--keep N`
  retention of the newest archives, `--comment` name suffixes, and `--json`
  machine-readable output with tags for cron/monitoring.
- CLI (`quickbackup`, `python -m quickbackup`, or `python main.py`) with
  documented exit codes (`0` ok, `1` error, `2` bad arguments, `130` aborted).
- `--follow-symlinks` with loop protection; symlink and special-file skipping
  by default is recorded in the manifest's skipped list.
- Interactive mode (run without arguments): browse sources, pick files and
  folders, choose format and comment - the 1.x wizard workflow, kept.
- Packaged build (`pyproject.toml`, `src/` layout, Python 3.9+), pytest suite
  (archive, manifest, retention, CLI, interactive wizard) and ruff linting in
  CI across Python 3.9-3.13.

### Changed

- The destination folder can no longer be inside a backed-up source (a backup
  must not archive itself).
- Source sizes are computed honestly by walking the tree once up front
  (the 1.x build used inode sizes for directories).

### Fixed

- ZIP archives of directories now actually contain the files: 1.x wrote only
  empty directory entries, producing archives without payloads.

### Compatibility

- Archive formats are plain ZIP/TAR variants readable by any archiver; the
  1.x interactive workflow is preserved.

## [1.0.0] - 2024-10-31

### Added

- Initial interactive backup utility: pick files/folders in a wizard and
  write them to a ZIP archive. Project scaffolding (LICENSE, `.gitignore`,
  README) from the first commits.
