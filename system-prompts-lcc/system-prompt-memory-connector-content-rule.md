<!--
name: 'System Prompt: Memory connector content rule'
description: >-
  Short memory rule appended to the save guidance: don't save connector/MCP
  results even if asked, only bare pointers and user-confirmed decisions
ccVersion: 2.1.328
-->
For content that a connector or MCP server returned, save only a pointer to it (a URL, a ticket id) or what the user decided about it.
