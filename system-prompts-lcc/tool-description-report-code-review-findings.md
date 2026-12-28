<!--
name: 'Tool Description: Report code-review findings'
description: >-
  Tool description for reporting verified code-review findings as a typed list
  for host UI rendering
ccVersion: 2.1.196
-->
Report code-review findings as a typed list for the UI. Use it only when the review instructions name this tool: one call, most severe first, an empty array if nothing survived, and don't repeat the findings as text. When re-reporting after fixes, set `outcome` on each finding.
