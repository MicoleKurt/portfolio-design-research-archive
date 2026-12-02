# Portfolio design research archive

This archive is the design history of a sample portfolio website made with an AI assistant, for user-behaviour research.
It keeps only the parts of the build that concern the site's design: layout and sections, the hero and 3D scene, the anime theme,
typography, colours, spacing, animation and motion, responsive/mobile layout, navigation, cards, the loading screen's look,
design references, the user's design feedback with the changes that followed, and fixes for things that looked wrong.
Deploy/hosting/DNS steps, dependency installs, git housekeeping, CI, performance-only work, unrelated content and generic
tool noise (file listings, searches) were removed. Personal names, contact details, organisations, URLs, local paths,
secrets and unrelated side projects are redacted or replaced with placeholders.

## Counts
- Sessions: 5 · prompts: 27 · events: 729 · tool calls: 314
- Design commits: 39 · design decisions: 20 · screenshots kept: 26
- Period (UTC): 2026-08-18T13:26:42.836Z to 2026-11-17T10:39:44.111Z

## Files
- `README.md`: this overview.
- `INDEX.md`: one row per user prompt, with tool-call and output counts, screenshots and inferred commits, linking into the timeline.
- `timeline/NNN_date_id.md`: one file per session; every kept prompt, assistant reply, tool call and tool output in order, with anchors and parent links.
- `revisions.md`: commits that changed design files (styles, components, scenes, assets, layout), with changed files and an inferred prompt link.
- `design-decisions.md`: user design feedback (verbatim after redaction), the assistant's first reply and the files edited in response.
- `data/events.jsonl`: the same events and commits as JSON lines, one object per line, for analysis.
- `data/stats.json`: the counts above plus filter statistics.
- `assets/img/`: kept screenshots; text matching personal or off-topic terms is blacked out.
- `assets/manifest.csv`: every screenshot seen, whether it was kept, redacted or dropped, and why.

## Notes
- Prompt links for commits are inferred by time (latest prompt within 6 hours before the commit), not certain.
- Long tool outputs are truncated; removed outputs are marked in place.


Prompts about the owner's own profile picture (hero photo) and a side-project caption were removed; the archive focuses on the Three.js / 3D scene and visual design.
