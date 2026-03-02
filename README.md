# Procedural Memory Capture Skill

Convert a large, sectioned workflow document into an interlinked procedural memory graph with atomic markdown nodes and an instructive `SKILL.md` router.

## What This Includes

- `SKILL.md` as the routing entry point
- `procedural memory/` with atomic node files
- YAML frontmatter on each file for fast scanning and routing

This package is self-contained and does not depend on files outside this directory.

## Install

### Option A (Recommended): Clone This Repository

Use this when possible for maximum transparency and easiest updates.

```bash
git clone <REPO_URL>
```

Then copy or symlink the `procedural-memory-capture/` directory into your local skills directory.

### Option B: Download ZIP From GitHub UI

Use the repository's **Code > Download ZIP** button. This is generally safer than downloading a random direct ZIP because recipients can inspect the repository files first, then download from GitHub.

## Platform Setup

### Claude / Cursor-style skills

1. Place `procedural-memory-capture/` under your local `skills/` directory.
2. Ensure your runtime can read `SKILL.md` as the skill entry point.
3. Invoke the skill by name or path according to your local skill loader conventions.

### OpenClaw-style skills

1. Place `procedural-memory-capture/` under your OpenClaw skills directory.
2. Reference the skill from your agent routing/config layer (commonly via `AGENTS.md` or equivalent).
3. Use `SKILL.md` as the operator router; it links to atomic nodes in `procedural memory/`.

### Generic agent runtimes

1. Keep directory structure intact.
2. Load `SKILL.md` first.
3. Follow inline wiki-links to node files as the execution path.

## How The Skill Works

- `SKILL.md` is a routing narrative, not a dump of procedural detail.
- Atomic node files each cover one maneuver or decision.
- Links are embedded directly in prose so reading naturally becomes traversal.

## Trust and Hygiene Guidance (Distributor + Recipient)

- Prefer sharing a GitHub repository URL over directly sharing local archives.
- Let recipients inspect source files in-browser before cloning/downloading.
- Tag releases if you want immutable, versioned snapshots.
- Add checksums/signatures only if your audience requires artifact verification.

## License

No license file is included yet. Add one (for example, MIT) before broad public reuse if you want explicit reuse permissions.
