---
name: audit-links
description: Check the site for broken internal links. Use when the user asks to find dead links, check navigation, or audit the site before launch.
---

# Audit links

1. Start the `example-agent:link-auditor` agent and wait for its report. The agent reads the files, so its long transcript stays out of this chat. Done when the report is back.
2. Show the result. With no broken links, tell the user in one sentence. Otherwise show the list as it came, then offer to fix it. Done when the user has the list and has said yes or no.
3. On yes, fix one link at a time, and correct the href before you create a page. Done when each listed link points to a route that exists.
