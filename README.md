# media-inbox for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for media-inbox 2.2.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/nofuturekid/media-inbox
Help / documentation: https://github.com/nofuturekid/media-inbox
Source repository: https://github.com/fe2131-art/tos-media-inbox
Publisher: fe2131-art

## Package contents

The submitted package (`inbox-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `inbox-fe2131art.lang`, `inbox-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-media-inbox#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-media-inbox (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry and no self-update check. yt-dlp updates itself weekly from PyPI (tested before use, reversible; switch off in Settings); it sends no personal data. Site packages install only from git repositories you configure. Downloads go only to the sites you choose. It runs as a non-root user (99:100). Sign-in is OFF by default (upstream design): anyone on the LAN can use it; turn it on in Settings -> Sign-in. The web UI is plain HTTP; keep the port on a trusted LAN only and never expose it to the internet. Only the Web UI port is published (19714).

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry and no self-update check. yt-dlp updates itself weekly from PyPI (tested before use, reversible; switch off in Settings); it sends no personal data. Site packages install only from git repositories you configure. Downloads go only to the sites you choose. It runs as a non-root user (99:100). Sign-in is OFF by default (upstream design): anyone on the LAN can use it; turn it on in Settings -> Sign-in. The web UI is plain HTTP; keep the port on a trusted LAN only and never expose it to the internet. Only the Web UI port is published (19714).
