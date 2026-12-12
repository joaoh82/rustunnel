# Changelog

## 0.9.0 - 2026-12-12

### Added

- Agent signup shares a schema with the edge. `users` gains `kind`, `claimed_at`, `signup_ip_hash`, `source`, `terms_version`, and `deactivated_at`. `plans` gains `allowed_protocols`, `bandwidth_hard_cap`, and `bandwidth_limit_bytes`. The `agent` plan allows one HTTP or HTTPS tunnel, refuses a custom subdomain, and sets a hard cap of 250000000 bytes. (#112)
- The edge reads those limits from the caller's plan. A disallowed protocol, custom subdomain, extra concurrent tunnel, or a month that has reached the hard cap is refused, and `AuthError` and `TunnelError` carry an optional `code`. Over the cap, proxied requests return 402. Banned, suspended, and deactivated accounts return 403. An unclaimed agent tunnel shows a browser warning before the first navigation. (#113)

### Fixed

- A proxied `Set-Cookie` whose `Domain` is not the exact tunnel host is dropped when that host is under the configured edge domain. Host-only cookies and a `Domain` of the exact host stay. Each drop counts as `rustunnel_upstream_set_cookie_domain_dropped_total`. Agent warning cookies are stripped in the same walk. (#114)

## 0.8.10 - 2026-12-03

### Fixed

- Custom subdomains that match first-party hosts are rejected with `subdomain_reserved`. The reserved labels are `www`, `api`, `app`, `dashboard`, `admin`, `login`, `auth`, `billing`, `status`, `docs`, and `mail`. Nameserver labels are reserved too: `ns`, and `ns` followed only by digits (`ns1`, `ns42`), in any letter case. A label that only starts with those letters, such as `nsfoo` or `ns-1`, stays available. (#115)
- The region labels `eu`, `us`, and `ap` are reserved as well. They are live hosts under `edge.rustunnel.com` (`eu.edge.rustunnel.com`, and the same for `us` and `ap`). (#115)

### Documentation

- The README includes stills of a real local CLI session and the loopback request inspector. (#111)
