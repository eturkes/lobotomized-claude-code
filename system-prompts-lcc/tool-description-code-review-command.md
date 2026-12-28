<!--
name: 'Tool Description: Code review command'
description: >-
  Describes the code review command, its effort levels, PR comment mode, fix
  mode, and --max-findings limit, with optional ultra cloud review and post-flag
  notes
ccVersion: 2.1.328
variables:
  - SIMPLIFY_COMMAND_NAME
  - EFFORT_LEVELS
  - ULTRA_CLOUD_REVIEW_CLAUSE
  - ULTRA_POST_FLAG_NOTE
-->
Review the current diff, a PR, a branch or a path for bugs (plus broken CLAUDE.md rules and cleanups where the model's recipe covers them; see /${SIMPLIFY_COMMAND_NAME}) at the effort level given first, before any target (${EFFORT_LEVELS.join("|")}: from few high-confidence findings to many, some uncertain${ULTRA_CLOUD_REVIEW_CLAUSE}). --comment posts inline PR comments, --fix applies the findings, --max-findings <n|all> sets how many are reported.${ULTRA_POST_FLAG_NOTE}
