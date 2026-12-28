<!--
name: 'Tool Parameter: Workflow resume run ID'
description: >-
  Workflow parameter for resuming a prior run, explaining that cached agent()
  calls replay up to the first changed or failed call and that the prior run
  must be stopped first
ccVersion: 2.1.326
variables:
  - TASK_STOP_TOOL_NAME
-->
Run ID of an earlier run in this session to resume. agent() calls replay from cache up to the first one that changed or failed; that call and everything after it run again. Stop the earlier run first (${TASK_STOP_TOOL_NAME}) before resuming.
