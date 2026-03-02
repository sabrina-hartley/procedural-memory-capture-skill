---
title: Verify Wiki Links Resolve
summary: Ensure every wiki-link target maps to an existing node file.
status: active
read_when: After refactor; checking link integrity.
---
# Verify Wiki Links Resolve

Run a link integrity pass against all markdown files and ensure every wiki-link target maps to an existing node file.

Treat broken links as structural defects. Fix by renaming links to existing nodes or creating the missing node if the concept is required by the flow from [[rewrite skill md as instructive prose]].
