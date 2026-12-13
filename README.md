# pullmd for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for pullmd 3.22.2,
packaged unmodified from the official upstream Docker image.
Official site: https://aeternalabshq.github.io/pullmd/
Help / documentation: https://github.com/AeternaLabsHQ/pullmd
Source repository: https://github.com/fe2131-art/tos-pullmd
Publisher: fe2131-art

## Package contents

The submitted package (`pullmd-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `pullmd-fe2131art.lang`, `pullmd-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-pullmd#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0-or-later licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-pullmd (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: converting a URL makes PullMD fetch that URL and its redirects from the site the signed-in user names, resolving hostnames through your configured DNS resolver, with private, loopback and metadata addresses blocked by the built-in SSRF guard; the fetched page or document is converted on the NAS and the result, history and share links stay in the app data folder on local storage. The upstream user-agent feed refresh is disabled in this package, and no sidecar, vision/speech/LLM provider key, Reddit credential or OAuth secret is configured, so no provider, Reddit or OAuth endpoint is contacted and OAuth is off (the MCP endpoint requires an API key created in Settings). No analytics, telemetry or version checks are sent. Authentication: single-admin mode is enabled and the admin password is generated on first start into admin-password.txt in the app data folder (mode 600, never printed to the log), so there is no open instance and no default credential; sign in as admin@localhost, public history is off, and share links remain link-based until they expire. Plain HTTP: keep port 19018 on a trusted LAN or behind your own reverse proxy or VPN and do not expose it directly to the internet.

## Licence

Upstream licence: AGPL-3.0-or-later
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: converting a URL makes PullMD fetch that URL and its redirects from the site the signed-in user names, resolving hostnames through your configured DNS resolver, with private, loopback and metadata addresses blocked by the built-in SSRF guard; the fetched page or document is converted on the NAS and the result, history and share links stay in the app data folder on local storage. The upstream user-agent feed refresh is disabled in this package, and no sidecar, vision/speech/LLM provider key, Reddit credential or OAuth secret is configured, so no provider, Reddit or OAuth endpoint is contacted and OAuth is off (the MCP endpoint requires an API key created in Settings). No analytics, telemetry or version checks are sent. Authentication: single-admin mode is enabled and the admin password is generated on first start into admin-password.txt in the app data folder (mode 600, never printed to the log), so there is no open instance and no default credential; sign in as admin@localhost, public history is off, and share links remain link-based until they expire. Plain HTTP: keep port 19018 on a trusted LAN or behind your own reverse proxy or VPN and do not expose it directly to the internet.
