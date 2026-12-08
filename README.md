# Glance for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Glance](https://github.com/glanceapp/glance) — the
open-source self-hosted dashboard: feeds, bookmarks,
weather, calendar and other widgets on one fast page,
configured from a single YAML file — for TerraMaster NAS
devices running TOS 7.0+.

Single container, no external database. Packaged from the
official Glance container image, `glanceapp/glance:v0.8.8`.
The configuration file (`glance.yml`) is stored in the TOS
data folder.

## License

Glance is licensed under the **AGPL-3.0** license; see
`upstream-LICENSE.txt`. There is no commercial carve-out
in the shipped image.

## First run

No login is configured by default: anyone who can reach
the port can view the dashboard. Use it only on a trusted
LAN and do not expose it beyond the LAN. Glance's optional
login can be enabled in `glance.yml` with a secret key and
password hashes you generate yourself. On first start an
example `glance.yml` is created in the TOS data folder if
none exists yet; edit it there to add your pages and
widgets, keeping its server port at 8080. Some widgets
fetch data from the internet once you add them. Back the
folder up with the rest of the NAS data and keep it
private, as `glance.yml` can contain widget tokens and
login secrets.

Only the web interface port is published (18139 → 8080).

## Package contents

The submitted package (`glance-fe2131art.tar.gz`, attached
to this repository's Releases) follows the TOS 7
Application Development Guide: `config.ini`,
`glance-fe2131art.lang`, `glance-fe2131art.svg` and
`docker-compose.yml` at the archive root. Rebuild it
deterministically with:

```bash
python3 build_packages.py
```

## Support

- Glance project:
  https://github.com/glanceapp/glance
