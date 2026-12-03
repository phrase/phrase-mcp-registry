---
name: phrase-localization
description: Use when the user works with translations, locales, i18n strings, translation jobs or Phrase projects. Guides safe use of the Phrase MCP tools for Phrase Strings and Phrase TMS.
---

# Phrase localization

Use the Phrase MCP server for localization work: push new strings, pull translations and check translation job status.

## Connect

- Phrase has two servers: `phrase-eu` (EU data center) and `phrase-us` (US data center). Use the one that matches the user's Phrase account.
- On first use, the user signs in with their own Phrase account and picks one organization.
- The user grants one of three consent levels: View data, Create data, or Modify and delete data. The consent level only restricts what the user's Phrase role allows. It never expands it.
- One connection maps to one Phrase organization. To work in a second organization, the user signs in again for that organization.

## Rules

1. Start with read-only calls. List projects and look at the current state before you change anything.
2. Pull before you push. Before you upload strings to a project, check which translations already exist. Do not overwrite reviewed translations.
3. Ask for confirmation before any delete or bulk write. Say what will change and in which project.
4. If a call fails because of the consent level, tell the user which level is missing. Do not try another route.
5. Use the exact project, locale and job names the user gives. Do not guess them.

## More information

Setup and consent details: https://developers.phrase.com/en/mcp-server
