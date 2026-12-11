# tileserver-gl for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for tileserver-gl v5.7.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/maptiler/tileserver-gl
Help / documentation: https://github.com/maptiler/tileserver-gl
Publisher: fe2131-art

## Package contents

The submitted package (`tileserver-gl-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `tileserver-gl-fe2131art.lang`, `tileserver-gl-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the BSD-2-Clause licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: with the seeded configuration the server makes no outbound calls (remote marker icons disabled); only if you configure remote sources in config.json or styles (http(s):// or s3:// MBTiles/PMTiles, remote style, glyph or sprite URLs) does it connect to exactly those endpoints you configured, sending tile and style requests, the NAS source IP and any AWS credentials you configured. There is no authentication; plain HTTP, trusted LAN only. No other third-party API calls, analytics or telemetry. Root-start exemption: the start wrapper must run as root to seed config.json, generate sample.mbtiles and chown the TOS data folder to the image's node user (uid/gid 999), then drops privileges with setpriv; TileServer GL itself runs as the unprivileged node user

## Licence

Upstream licence: BSD-2-Clause
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: with the seeded configuration the server makes no outbound calls (remote marker icons disabled); only if you configure remote sources in config.json or styles (http(s):// or s3:// MBTiles/PMTiles, remote style, glyph or sprite URLs) does it connect to exactly those endpoints you configured, sending tile and style requests, the NAS source IP and any AWS credentials you configured. There is no authentication; plain HTTP, trusted LAN only. No other third-party API calls, analytics or telemetry.
