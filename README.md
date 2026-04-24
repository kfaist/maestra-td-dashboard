# Maestra Dashboard for TouchDesigner

![Maestra Dashboard for TouchDesigner](hero.png)

Browser-based operator console for managing TouchDesigner nodes, slots, and live previews across distributed installations. Built on [Jordan Snyder's Maestra](https://github.com/kfaist/maestra-fleet-tox) framework.

## What It Does

Maestra Dashboard for TouchDesigner is the TD-facing half of the Maestra fleet console: each TouchDesigner project registers as an **entity**, exposes its operators as **slots**, and the dashboard lets an operator wire them up, preview frames from the perform window, and control playback — all from a browser.

### Panels

- **Slot grid** — live entities (e.g. `KFaist_CineTech`, `KFaist_Shapeshifter`, `KFaist_Mirrors_Echo`) with preview thumbnails, FPS, last-seen timestamps, and lock / advertise state
- **Outputs inspector** — per-slot published values (`scene_id`, `playback_state`, `timecode`, `prompt_text`, `audio_amplitude`, `visitor_present`, `fps`, `_last_seen`)
- **Add TD Node** — scaffolds subscribe / push-frame / preview snippets you paste into a TouchDesigner project
- **Auto-populate TD / Restore defaults / Reset browser / Clear unlocked / Clear all** — fleet-wide controls
- **Maestra status** — server / entity / heartbeat / state-sync / stream indicators
- **Connected nodes** — every device currently advertising on the fleet (TouchDesigner, DMX, LiDAR, bioreactor sensors, artist info nodes, etc.)

## Status

This repository currently holds documentation, the hero image, and the license for the dashboard. Source code lives in the Maestra stack — see the Related Projects section.

## Related Projects

- [kfaist/maestra-fleet-tox](https://github.com/kfaist/maestra-fleet-tox) — TouchDesigner TOX + FastAPI backend
- [kfaist/maestra-monitor](https://github.com/kfaist/maestra-monitor) — Fleet-wide live-ops dashboard
- [kfaist/maestra-td-wizard](https://github.com/kfaist/maestra-td-wizard) — TD project scaffolding wizard
- [kfaist/maestra-backend-v2](https://github.com/kfaist/maestra-backend-v2) — Backend service

## License

Dual-licensed:

- **Open source:** [GNU AGPL-3.0](LICENSE) — free to use, modify, and self-host, with the standard AGPL network-copyleft obligation (if you run a modified version as a network service, you must publish your source).
- **Commercial:** a commercial license is available for teams that need to ship closed-source or SaaS integrations without AGPL obligations. Contact the author for terms.
