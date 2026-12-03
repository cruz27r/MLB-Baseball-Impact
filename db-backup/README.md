# Database backup (compact)

The original MySQL database `mlb_impact` took 36 GB. Almost all of it was public source data that `scripts/` can download and load again. This folder keeps only what can't be downloaded again, in about 270 KB.

## What is here

| File | Contents |
|---|---|
| `schema.sql.gz` | `CREATE TABLE` for all 4,059 tables, rebuilt from MySQL's column catalog (column types, NOT NULL, primary keys; secondary indexes are not included) |
| `views.sql.gz` | The 8 views: `main_players_clean`, `main_bio_clean`, `v_roster_share`, `v_war_share`, `mv_foreign_players_summary`, `mv_team_composition`, `mv_foreign_awards`, `mv_statistical_leaders` |
| `derived.sql.gz` | Data for the tables the project built itself: `player_country_summary` (65 rows), `player_country_decade_summary` (275), `player_country_debut_decade_summary` (245), `player_debut_percent_by_country` (63), `table_index` (4,023), `stg_load_manifest` (10,536; local path prefixes removed) |
| `table_file_sizes_mb.tsv.gz` | Size of every table in the original database, for reference |
| `SHA256SUMS` | Checksums; check with `sha256sum -c SHA256SUMS` |

## What was left out, and why

- Retrosheet play-by-play, batting, fielding, pitching, team stats and game info (1899 to 2024), Lahman (1871 to 2024) and Baseball-Reference WAR. All public. The plays tables were loaded three times (`basiccsvs-`, `main-` and `regular-` prefixes, about 9.7 GB each).
- Rebuild them with `scripts/download_lahman_sabr.sh`, `scripts/download_retrosheet.sh`, `scripts/download_bref_war.sh`, then `scripts/load_mysql.sh` (see the main README).
- `dw_player_origin`, `dw_roster_composition`, `percent_per_decade` and the `staging_*` tables were empty in the original, so nothing was lost there.

## Restore

```bash
gunzip -k schema.sql.gz derived.sql.gz views.sql.gz
mysql -u root -p < schema.sql
mysql -u root -p mlb_impact < derived.sql
mysql -u root -p < views.sql
```

Tested 2026-12-03 on a fresh MySQL 9.5: all 4,059 tables and 8 views created; row counts of all six data tables match the original; table checksums of `player_country_summary` and `player_country_decade_summary` match.
