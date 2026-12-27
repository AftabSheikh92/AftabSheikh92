# Contributing

Thanks for visiting! This profile repository is an autonomous telemetry dashboard for **Aftab Sheikh** (`AftabSheikh92`).

## Interactive Issue-Ops

You can interact directly with the dashboard without opening a PR:
- **Run Telemetry Ping:** Open an issue with the `Telemetry Ping` template.
- **Sign Guestbook:** Open an issue with the `Sign Guestbook` template.

## Local Development

```bash
# Sync live GitHub (+ optional LeetCode/Codeforces/WakaTime) & rebuild all SVGs
python3 scripts/update_readme.py

# Regenerate SVGs offline from cached data/stats.json
python3 scripts/update_readme.py --offline

# Validate strict XML across all SVGs, JSON mirrors, and docs/index.html
python3 scripts/update_readme.py --validate-only

# Preview the Three.js 3D Command Center locally
python3 -m http.server 8080 --directory docs
```
