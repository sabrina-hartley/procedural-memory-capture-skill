---
title: Refactor Toward Smaller Semantic Leaves
summary: Split nodes that combine multiple actions into single-action leaves.
status: active
read_when: Second pass after graph creation; nodes still feel broad.
---
# Refactor Toward Smaller Semantic Leaves

Do a second pass after initial graph creation and split any node that still combines multiple actions.

The target state is a set of leaf nodes that can be chained in prose routing, where each node has one primary action and natural links to adjacent decisions through [[embed links directly in prose]].
