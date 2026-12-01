<p align="center">
  <img src="assets/banner-changelog.svg" alt="Changelog: every release of file-tree-kit, newest first." width="100%">
</p>

All notable changes to this project are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-12-01

### Added

- `FileTreeWalker`: a physical fts(3) walk on one volume, with folders to leave out, and sizes
  on disk like `du`. Taken from storage-manager.
- `DuplicateFinder`: same size, first megabyte, full read; for a folder, or for any `SizedFile`
  list; cancelable with its task.

[0.1.0]: https://github.com/Robertwlt03/file-tree-kit/releases/tag/v0.1.0

<p align="center">
  <img src="assets/banner-footer.svg" alt="file-tree-kit, free and open source by Robert Walter" width="480">
</p>
