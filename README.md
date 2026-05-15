# cursor-skill-blocking

A Cursor [Agent Skill](https://docs.cursor.com/agent/skills) that lists Jira "blocking" tickets in a user-specified scope.

A ticket is considered **blocking** when:

- it has an issue link of type `blocks` or `is blocked by`, **or**
- its `Flagged` field is set (impediment marker).

## Layout

```
.cursor/
└── skills/
    └── list-blocking-jira-tickets/
        └── SKILL.md
```

Anyone who opens this repository in Cursor automatically gets the `list-blocking-jira-tickets` skill available. The skill is set to `disable-model-invocation: true`, so you have to explicitly invoke it (e.g. *"use the list-blocking-jira-tickets skill on project ACME"*).

## Requirements

- Cursor with the `user-atlassian` MCP server enabled (provides `searchJiraIssuesUsingJql` and `getAccessibleAtlassianResources`).

## How to use

1. Open this repository (or any repository that vendors this `.cursor/skills/` folder) in Cursor.
2. In the agent chat, say something like:
   - "List the blocking tickets in project ACME"
   - "Use the blocking skill on the active sprint for currentUser()"
3. The agent will resolve your Jira `cloudId`, build a JQL query, and return a list of matching tickets as `KEY — summary (status, priority)`.

## Reusing the skill in another project

Copy the `.cursor/skills/list-blocking-jira-tickets/` folder into the target repository, or symlink it. No code changes are required.

## License

MIT — see [`LICENSE`](LICENSE) if present, otherwise treat as MIT.
