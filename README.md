# dashgate for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dashgate 1.5.11,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/Kha-kis/dashgate
Help / documentation: https://github.com/Kha-kis/dashgate
Source repository: https://github.com/fe2131-art/tos-dashgate
Publisher: fe2131-art

## Package contents

The submitted package (`dashgate-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dashgate-fe2131art.lang`, `dashgate-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dashgate#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dashgate (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry, analytics or update check, and the server sends nothing to the developers by default. It periodically requests the app URLs the admin registers for health status, and only contacts LDAP, OIDC, LLDAP or discovery endpoints an admin configures. In the browser, the optional weather widget queries Open-Meteo (geocoding-api.open-meteo.com and api.open-meteo.com) with the city or coordinates entered, and the admin icon picker can fetch icon lists and icons from cdn.jsdelivr.net (homarr-labs/dashboard-icons) when used; configured app icons and links load from wherever they point. Root-start exemption: the upstream entrypoint must start as root to chown the TOS data folder to PUID/PGID 1000:1000; it then drops privileges with su-exec and the DashGate server runs as the unprivileged dashgate user (uid 1000).

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry, analytics or update check, and the server sends nothing to the developers by default. It periodically requests the app URLs the admin registers for health status, and only contacts LDAP, OIDC, LLDAP or discovery endpoints an admin configures. In the browser, the optional weather widget queries Open-Meteo (geocoding-api.open-meteo.com and api.open-meteo.com) with the city or coordinates entered, and the admin icon picker can fetch icon lists and icons from cdn.jsdelivr.net (homarr-labs/dashboard-icons) when used; configured app icons and links load from wherever they point.
