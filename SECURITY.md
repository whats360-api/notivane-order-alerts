# Security

## What this repository is

A public download host. It serves the Joomla package Whats360 Order Alerts, the update feed Joomla reads, and the licence page the feed points at. It holds no server code, no account data and no build tooling.

## What it never contains

- No token, key, password, webhook secret or account identifier.
- No customer data, no message log and no phone number other than the public support number.
- No internal dashboard link.
- No modified package: every ZIP here is the file that was published for that version, byte for byte.

## What a download contains

The package installs three Joomla extensions: the system plugin with the settings screen and the send path, the HikaShop bridge, and the read-only log component. What the installed package does with data is documented in the development repository's own [SECURITY.md](https://github.com/whats360-api/whats360-joomla-plugin/blob/main/SECURITY.md): the token is stored in the plugin's parameters as a password field, the log records the event, the order, the recipient and the service's answer, and an uninstall drops the log table.

## Reporting a security issue

Report a suspected vulnerability privately to support at info@whats360.live before writing about it anywhere public. Include what you found, which version you tested, and the steps to reproduce it. Do not open a public issue with exploit details, and do not publish them in this repository.

## Licence

The packages are published under the GNU General Public License, version 2 or later, which permits redistribution. The full text is in [LICENSE](LICENSE).
