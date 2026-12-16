# In-File Duplicate Domain Report

Generated: 2026-12-16 18:51 UTC

Domains that appear more than once within the SAME category
file - usually a copy-paste mistake in a large file. The build
already silently deduplicates these (no functional harm to
dist/), but they're worth cleaning up for a tidy source file.

"Exact match: yes" means every occurrence is byte-for-byte
identical (same case, same trailing "!" flag). "no" means they
differ - worth a closer look, since a mismatched "!" flag
changes which tier the domain ends up in.

13 duplicate domain(s) found across 3 file(s):

## AD-Network

| Domain | Lines | Exact match |
|---|---|---|
| admixer.com | 2027, 4099 | yes |
| admixer.net | 2028, 4100 | yes |
| adselect.net | 3574, 4083 | yes |
| novaads.io | 3618, 4122 | yes |
| maxsa648.website | 3949, 3951 | yes |
| maxthu741.site | 3950, 3952 | yes |

## Betting

| Domain | Lines | Exact match |
|---|---|---|
| analytics.888casino.com | 168, 176 | yes |
| analytics.api.536baywin.com | 645, 721 | yes |
| sentry.api.536baywin.com | 646, 722 | yes |
| site-analytics.api.536baywin.com | 647, 723 | yes |

## Video-Streaming

| Domain | Lines | Exact match |
|---|---|---|
| sgtm.elofizetek.canalplus.com | 678, 723 | yes |
| sgtm.nabidka.canalplus.com | 679, 725 | yes |
| sgtm.ponuka.canalplus.com | 680, 724 | yes |

