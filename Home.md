# phpvms-utilities Wiki

Python utilities for managing phpVMS v5 and v7 virtual airline systems. Covers flight schedule generation, aircraft/subfleet management, and data migration.

---

## Repository Layout

| Directory | Purpose |
|-----------|---------|
| `flights-generator/` | Flight schedule generation (regular, tour, legacy) |
| `phpvms7-fares/` | Aircraft data processing & fare management |
| `legacy_importer/` | phpVMS v5 → v7 migration |
| `aircraft_config.json` | Central aircraft/subfleet config (single source of truth) |

---

## Quick Commands

| Task | Command |
|------|---------|
| Generate regular flights | `cd flights-generator && python generate_flights.py <ICAO> <IATA>` |
| Generate tour flights | `cd flights-generator && python generate_flights.py TOUR <CODE>` |
| Update existing v7 schedules | `cd flights-generator && python generate_flights.py LEGACY <ID>` |
| Convert v5 → v7 schedules | `cd legacy_importer && python phpvms_v5_to_v7_csv_converter.py -f file.csv -t schedules` |
| Update v7 subfleets | `cd legacy_importer && python phpvms_v5_to_v7_csv_converter.py -f file.csv -t add-subfleets-v7` |
| Process SimBrief aircraft | `cd phpvms7-fares && python simbrief_aircraft_procesing.py` |

---

## Environment Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**Required env vars:** `AIRPORT_GAP_TOKEN` (distance calculations). Optional: `AIRPORT_DB_TOKEN`, `PHPVMSV7_ENDPOINT`, `PHPVMSV7_API_KEY`, `SIMBRIEF_API_KEY`.

---

## Key Workflows

- **Adding new aircraft** → Update `aircraft_config.json` → legacy routes auto-regenerate via CI. See [[Aircraft Addition Process]].
- **New routes** → Append to `ICAO_IATA/airports.txt` → push to PR → CI generates flights.
- **New tour** → Create `TOURS/CODE/legs.txt` + `config.csv` → push to PR → CI generates flights.
- **Migrating from v5** → Use legacy importer with `-t schedules`.
- **SimBrief custom profiles** → See [[SimBrief Profile Creation]].

---

## CI Workflows (`.github/workflows/`)

| Workflow | Trigger |
|----------|---------|
| `generate-nontour-flights.yml` | Changes to `airports.txt` |
| `generate-tour-flights.yml.yml` | Changes to tour `legs.txt` / `config.csv` |
| `generate-legacy-routes.yml` | Changes to `_LEGACY/**/routes.csv` or `aircraft_config.json` |
| `add-aircraft-from-issue.yml` | Issue labeled `aircraft-ready` |
| `manual-generate-and-pr.yml` | Manual trigger (all / non_tours / tours / legacy_routes) |

---

## Airline Conventions

- **Airline code:** `CRN` (Aerocaribbean). Legacy `CRC` auto-converts to `CRN`.
- **Flight types:** `J` = passenger, `F` = freighter.
- **Flight numbering:** Regular starts at 1000; tours start at 8000.
- **Subfleet assignment:** Aircraft assigned when `range > route_distance`.
