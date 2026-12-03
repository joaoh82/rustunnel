# Changelog

## 0.8.10 - 2026-12-03

### Fixed

- Custom subdomains that match first-party hosts are rejected with `subdomain_reserved`. The reserved labels are `www`, `api`, `app`, `dashboard`, `admin`, `login`, `auth`, `billing`, `status`, `docs`, and `mail`. Nameserver labels are reserved too: `ns`, and `ns` followed only by digits (`ns1`, `ns42`), in any letter case. A label that only starts with those letters, such as `nsfoo` or `ns-1`, stays available. (#115)
- The region labels `eu`, `us`, and `ap` are reserved as well. They are live hosts under `edge.rustunnel.com` (`eu.edge.rustunnel.com`, and the same for `us` and `ap`). (#115)

### Documentation

- The README includes stills of a real local CLI session and the loopback request inspector. (#111)
