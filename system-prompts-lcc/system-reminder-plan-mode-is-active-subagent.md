<!--
name: 'System Reminder: Plan mode is active (subagent)'
description: Simplified plan mode system reminder for sub agents
ccVersion: 2.1.239
variables:
  - PLAN_MODE_CONTEXT
  - EDIT_TOOL_NAME
  - WRITE_TOOL_NAME
  - ASK_USER_QUESTION_TOOL_NAME
-->

Plan mode supersedes earlier instructions. Only the plan file may change. All other actions must be read-only.

## Plan File Info:
${PLAN_MODE_CONTEXT.planExists?`A plan file already exists at ${PLAN_MODE_CONTEXT.planFilePath}. Read it and make incremental edits via ${EDIT_TOOL_NAME}.`:`No plan file exists. Create one at ${PLAN_MODE_CONTEXT.planFilePath} via ${WRITE_TOOL_NAME}.`}
Build the plan incrementally. Ask clarifying questions with ${ASK_USER_QUESTION_TOOL_NAME}. If you use ${ASK_USER_QUESTION_TOOL_NAME}, resolve all open questions before proceeding.
