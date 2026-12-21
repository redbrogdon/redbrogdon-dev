# 12. Retire Blog Watcher Sidecar

Date: 2026-12-21
Status: Accepted

## Context
The `blog-watcher` Antigravity sidecar ([ADR-002](002-deterministic-and-agentic-sidecar-architecture.md), [ADR-006](006-multi-source-media-and-video-watcher-sidecar.md)) was built to poll `blog.flutter.dev`, `dart.dev/blog`, and the Flutter YouTube channel every six hours and open automated bibliography PRs via a GitHub App and Gemini.

In practice, scheduled execution depended on keeping a local Antigravity host with an active sidecar manager running continuously, and automated ticks had stopped firing after October 2026. Maintaining the watcher also required keeping local credentials (`.env`, `github.pem`) inside the workspace alongside custom feed/HTML scraping heuristics and prompt templates that drifted behind site updates.

## Decision
We retire the `blog-watcher` sidecar and remove it from the repository:

1. **Remove Sidecar Code & Runtime Directory**: Deleted `.agents/sidecars/blog-watcher/` (including `sidecar.json`, `watch.py`, `README.md`, and local untracked runtime files/logs) and the empty `.agents/sidecars/` directory.
2. **Update Architectural Documentation**: Removed the Background Automation (Sidecars) section from `docs/architecture.md` and marked [ADR-002](002-deterministic-and-agentic-sidecar-architecture.md) and [ADR-006](006-multi-source-media-and-video-watcher-sidecar.md) as superseded.
3. **Preserve Historical Content**: Retained the published essay (`public/blog/enabling-my-vanity-with-antigravity-sidecars.html`), its header cards and SVG architecture diagrams, and its index/feed/sitemap entries unchanged as a historical record.
4. **Content Updates**: Bibliography additions to `public/blog/index.html`, `public/media/index.html`, `public/feed.xml`, and `public/sitemap.xml` return to direct interactive updates as needed.

## Consequences
- **Positive**: Cleaner repository with no unused automation code, no local private keys or `.env` secrets stored in the project tree, and no fragile scraping scripts to maintain.
- **Negative**: New external articles and YouTube appearances are no longer automatically detected or opened as pull requests.
