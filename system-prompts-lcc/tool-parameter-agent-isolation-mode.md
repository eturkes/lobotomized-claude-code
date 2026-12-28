<!--
name: 'Tool Parameter: Agent isolation mode'
description: >-
  The isolation enum param in the Task/spawn-agent tool input schema describing
  worktree vs remote execution; model-facing.
ccVersion: 2.1.191
-->
"worktree" gives the agent its own copy of the repo. "remote" runs it in a cloud environment, always in the background; availability is gated.
