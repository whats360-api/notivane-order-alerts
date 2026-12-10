# Changelog

This file records what this repository published: the files a site downloads from here. The plugin's own code history is in [whats360-api/whats360-joomla-plugin](https://github.com/whats360-api/whats360-joomla-plugin), and that file is the authority on what changed in the code.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Dates are the dates recorded for the file in this repository.

## [1.5.23] - December 9, 2026

### Added
- `pkg_whats360_order_alerts-1.5.23.zip`, 162,824 bytes, SHA-256 `b12b97bf8e2e7aaf6fa13d3b2de393a996e795959962d925ba6439106c2f8c63`. It is the asset of GitHub Release v1.5.23 in the development repository, and the same file GitHub Pages serves.
- `README.md`, `LICENSE`, `CHANGELOG.md`, `SECURITY.md` and `index.html`, so the repository explains itself and its GitHub Pages home page loads instead of answering 404.

### Changed
- December 10, 2026: the unversioned `pkg_whats360_order_alerts.zip` now carries the 1.5.23 build, the same bytes as the versioned file. It had carried the 1.5.15 build, 129,350 bytes, SHA-256 `9139def2c44361b985a6b1cf4049e63c1e15e810c6dd2ff746099c3a0ce2687d`, since December 8, 2026, so anyone who downloaded the unversioned address while the feed announced 1.5.23 got 1.5.15.
- December 10, 2026: the update feed declares the site client, so a Joomla install matches the package it has installed. The feed still announces 1.5.23 and the same download address.
- December 9, 2026: `updates.xml` announces 1.5.23 and points at the 1.5.23 package.

## [1.5.15] - December 8, 2026

### Added
- `pkg_whats360_order_alerts-1.5.15.zip`, 129,350 bytes.
- The unversioned `pkg_whats360_order_alerts.zip` replaced with the 1.5.15 build, and the feed set to serve 1.5.15.

## Earlier files

The root of this repository also holds the packages earlier versions were published as: 1.5.9, 1.5.9-stable, 1.5.10, 1.5.10-stable, 1.5.11, 1.5.12, 1.5.13, 1.5.14, and the `pkg_notivane-1.2.3.zip` and `pkg_notivane-1.2.4.zip` builds published under the package's earlier name. They are kept as they were published, and each one's size and checksum are recorded in the development repository's release history.
