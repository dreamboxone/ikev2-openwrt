# Bundled Iranian domains and IP networks

Source: https://github.com/Chocolate4U/Iran-v2ray-rules

Pinned release tag: `202612241154` (release branch commit `b42f0a7637f2cffc462727b7f9faebe992cce761`, published `2026-12-24`).

Inputs:
- `ir.txt`, SHA-256 `d9f398d6cc9dc7888daaf08280060074d62d0665204b5d407e211d9c1dffbf5e`.
  The `domain:` prefixes are removed and the `.ir` suffix rule is represented by
  `ir`. The sorted snapshot contains 57,559 domain suffixes.
- `text/ir.txt`, SHA-256 `e016889c66b746896ada575800013471e4344494f303e1b30d794172d07e57dc`.
  Six private/RFC 1918 entries (`10.202.10.10/31`, `10.202.10.102/32`,
  `10.202.10.202/32`, `172.29.0.100/32`, `172.29.2.100/32`,
  `192.168.204.48/28`) are filtered out to match runtime validation. The
  sorted, non-overlapping snapshot (`cidrs.lst`, SHA-256
  `fa4af1587778ed0f8f8279a36d4e91f7568a1cb1c98d8f8f2180ed015d7ebfad`) contains
  2,739 public networks (2,051 IPv4 and 688 IPv6).

No advertising, security, sanctioned or other categories are included.

The upstream project licenses its own material under GPL-3.0; its Iranian
domain source (bootmortis/iran-hosted-domains) is MIT-licensed. Preserve this
source attribution and the accompanying GPL license when redistributing.
The application code retains its existing MIT license.

The router uses these packaged snapshots offline. They change only with a new
application release; there is no runtime download or automatic Iran-list update.
