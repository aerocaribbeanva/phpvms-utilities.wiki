# Aircraft Addition Process

New aircraft are added to the fleet via GitHub issues and an automated workflow.

## Automated Workflow

1. Staff member creates an issue using the **🛩️ New Aircraft Request** template
2. A reviewer adds the `aircraft-ready` label to trigger the workflow
3. The workflow validates all specifications:
   - ICAO code format (3–4 characters)
   - Range is numeric
   - Flight type is valid (Passenger / Freighter / Both)
   - **Weight check:** MZFW must not exceed MTOW
   - **Payload calculation:** `Max Payload = MZFW − OEW − (pax × 175 lbs)`
   - **Base Type validation:** When a custom SimBrief profile URL is provided, the submitted Base Type must exist in the local aircraft data (`phpvms7-fares/aircraft_data_*.json`)
4. **SimBrief database check:**
   - Checks local `phpvms7-fares/aircraft_data_*.json` first (latest version)
   - If found locally: extracts OEW, MZFW, and payload
   - Falls back to SimBrief API for MTOW or missing data
   - Warns if provided weights differ from SimBrief by more than 5%
   - Data source tracked in the PR: `local`, `api`, or `local+api`
5. Checks that the aircraft does not already exist in `aircraft_config.json`
6. If valid and new:
   - Creates feature branch `feat/add-aircraft-{ICAO}-{issue-number}`
   - Adds the aircraft to `aircraft_config.json` (alphabetically sorted)
   - Commits with specifications and SimBrief validation results
   - Opens a Pull Request with a validation summary
   - Comments on the original issue with the PR link and status

## Administrator Actions

1. Review the automatically created PR
2. Check SimBrief validation results:
   - ✅ Found → weights validated automatically
   - ⚠️ Not found → create a custom SimBrief profile (see [[SimBrief Profile Creation]])
3. Verify any weight-difference warnings (>5%)
4. Merge the PR — this triggers automatic regeneration of all legacy routes

**Workflow file:** `.github/workflows/add-aircraft-from-issue.yml`

---

Open an issue with the label `question` or contact the fleet management team.
