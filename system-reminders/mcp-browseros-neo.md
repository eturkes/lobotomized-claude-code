<!--
name: 'MCP server: browseros-neo'
description: >-
  Instructions block content for MCP server "browseros-neo".
  {{server_instructions}} expands at runtime to the server's pristine
  instructions. Empty body drops the server's block from the model's context.
  Custom body replaces it.
ccVersion: 2.1.310
placeholders:
  - server_instructions
-->
The user's browser for agents, signed in to their accounts: the default for any browser or website task. Before a session's first browseros-neo call load the skill `browseros-neo` (shared-browser etiquette, snapshot → act → verify, `run` scripts, failures). Reach for `run` first. Open your own tab, name the session early (`name_session`: a short label, no personal details), leave tabs that are not yours as they are. Reconnected mid-task → `tabs` action="list" first, then pass your group's `groupId` to action="new".
