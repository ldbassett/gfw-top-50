# Greater Fort Wayne Top 50 — Visit Plan

Everything you need to plan drop-by visits to the 50 GFW companies on your list.

## Files

- **`map.html`** — Open this in any browser. Interactive map of all 48 in-area companies with filters by cluster, tier, industry group, and revenue band. Click any pin to slide open a rich company card with the BT angle, conversation hooks, the suggested handwritten one-liner, a free-form notes area that **auto-saves locally**, and a quick visit-log form. The **Export notes** button in the sidebar copies everything you've typed (or downloads it as a `.md` file) so you can paste it back into the per-company files.
- **`companies/_INDEX.md`** — Master index of all 50 companies, grouped by geographic cluster and listed in suggested visit order within each cluster.
- **`companies/<company>.md`** — One file per company. Address, visit logistics, BT positioning summary, conversation hooks, suggested handwritten-card one-liner, and an empty visit log table to fill in after each drop-by.
- **`bt_gfw_top_50_under_50m.csv`** — Your original source CSV (untouched).

### Notes & visit log

Notes typed into the company card live in your browser's `localStorage`, so they persist across page reloads on the same browser. They are **not synced anywhere**. Use **Copy as markdown** on a single card to grab one company's notes, or **Export notes** in the sidebar to grab everything for paste-back into the `.md` files (which are the canonical, portable record).

## How to use this for a visit day

1. Open `map.html` and pick a cluster you want to hit (e.g., **Northwest** has 17 companies — a good full-day swing).
2. Filter to that cluster + your priority tier. The dashed line on the map shows a suggested visit order optimized to minimize driving within the cluster.
3. For each company, click the pin → review the BT angle, hooks, and one-liner in the slide-in card.
4. Click **Directions** to launch Google Maps for turn-by-turn nav from your current location.
5. After each drop-by, log the visit in the card's quick form (status, who you met, what you left, follow-up). When you're back at your desk, hit **Export notes** to copy everything as markdown and paste it into the company `.md` files.

## Cluster breakdown

| Cluster | Count | Notes |
|--------|-------|-------|
| Northwest | 16 | Heavy industrial corridor along Lima/Coldwater/Innovation. Highest density. |
| Northeast | 9 | Mostly small-to-mid manufacturers and a couple of nonprofits. |
| Southwest | 9 | Includes the Vanguard Drive cluster (EPCO + Artemis are neighbors). |
| Downtown / Central | 8 | Includes Electric Works (HeavyTech, Garmann Miller) and a few near-downtown industrial holdouts. |
| Southeast | 2 | Wider spread — pair with Downtown. |
| North / Huntertown | 1 | H & H Sales — combine with Northeast or Northwest. |
| East / New Haven | 1 | Continental Diamond Tool — combine with Downtown or Southeast. |
| West / Columbia City | 1 | Imaging Office Systems HQ ~30 min west — solo trip or skip. |
| South / Wells County | 1 | Clean Fuels National in Keystone, ~50 min away. |
| Out of area | 2 | Walrus Audio (OK), Amtig (MI). Verify GFW relationship before outreach. |

## Caveats on the map

- Pin coordinates are **approximate** (street-level estimates from address + ZIP). They land in the correct neighborhood but should not be used for navigation.
- **Always use the Google Maps "Directions" link** in the popup or the company's markdown file for turn-by-turn driving directions — those use the full address string and will be exact.
- A few records have flags worth verifying before visiting:
  - **Caliente LLC** — actively moving locations as of my research; confirm the Wallace St address is still current before driving over.
  - **AMPAC International** — listings disagree (1118 Cedar St vs 1336 Maumee Ave). Cedar St is the website's listed address; double-check at the door.
  - **Fabcore Plastics** — there's a related entity Fabcore Industries at 2327 Northyard Ct; confirm Spring St is the right site for the markdown'd entity.
  - **HeavyTech** — based at Electric Works campus (1690 Broadway). Same building as Garmann Miller. Front desk at Electric Works is the entry point.

## Regenerating

The Python scripts in `<outputs>/` (the session scratch folder) regenerate everything from `companies.json` and `companies_geocoded.json`. If you update CSV data, edit `companies.json`, re-run `python3 coords.py && python3 build_markdown.py && python3 build_map.py`.
