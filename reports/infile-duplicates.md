# In-File Duplicate Domain Report

Generated: 2026-12-09 21:12 UTC

Domains that appear more than once within the SAME category
file - usually a copy-paste mistake in a large file. The build
already silently deduplicates these (no functional harm to
dist/), but they're worth cleaning up for a tidy source file.

"Exact match: yes" means every occurrence is byte-for-byte
identical (same case, same trailing "!" flag). "no" means they
differ - worth a closer look, since a mismatched "!" flag
changes which tier the domain ends up in.

3 duplicate domain(s) found across 2 file(s):

## AD-Network

| Domain | Lines | Exact match |
|---|---|---|
| maxsa648.website | 3949, 3951 | yes |
| maxthu741.site | 3950, 3952 | yes |

## Betting

| Domain | Lines | Exact match |
|---|---|---|
| analytics.888casino.com | 168, 176 | yes |

