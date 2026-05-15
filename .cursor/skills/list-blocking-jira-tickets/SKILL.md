---
name: list-blocking-jira-tickets
description: >-
  Connects to Jira via the `user-atlassian` MCP server and lists "blocking"
  tickets in a user-specified scope (any JQL filter such as a project key,
  sprint, assignee, or label). A ticket counts as blocking when it has a
  `blocks` / `is blocked by` issue link or when its `Flagged` field is set.
  Returns each matching ticket's key and summary. Use only when the user
  explicitly invokes this skill (e.g. "list blocking tickets", "use the
  blocking skill").
disable-model-invocation: true
---

# List Blocking Jira Tickets

Lists Jira tickets that are flagged or linked as blockers within a scope the user provides.

## Required MCP server

This skill depends on the `user-atlassian` MCP server. If those tools are not available, stop and tell the user to enable the Atlassian MCP server before retrying.

Tools used:

- `getAccessibleAtlassianResources` — resolve `cloudId`
- `searchJiraIssuesUsingJql` — run the search

## Workflow

Copy this checklist and track progress:

```
Task progress:
- [ ] Step 1: Get the scope from the user
- [ ] Step 2: Resolve the cloudId
- [ ] Step 3: Build the JQL query
- [ ] Step 4: Run the search
- [ ] Step 5: Format the output
```

### Step 1: Get the scope

If the user did not already provide a scope, ask for one. Accept any of:

- A project key (e.g. `PROJ`) → use `project = PROJ`
- An assignee (e.g. `currentUser()`, `"john.doe"`) → use `assignee = ...`
- A sprint clause (e.g. `sprint in openSprints()`)
- A label (e.g. `labels = team-x`)
- A raw JQL fragment

Treat the answer as a JQL fragment named `<scope>`.

### Step 2: Resolve the cloudId

If the user supplied a Jira site URL (e.g. `acme.atlassian.net`), try passing that hostname as `cloudId` first. Otherwise call `getAccessibleAtlassianResources` and pick the matching site. If multiple sites are returned and the choice is ambiguous, ask the user which one to use.

### Step 3: Build the JQL

Combine the user scope with the blocking filter. A ticket is "blocking" when it is linked via `blocks` / `is blocked by` OR its `Flagged` field is set:

```
(<scope>) AND (
  issueLinkType in ("blocks", "is blocked by")
  OR "Flagged" is not EMPTY
)
ORDER BY priority DESC, updated DESC
```

If `<scope>` is empty, omit the leading `(<scope>) AND` and warn the user the search will span every accessible project.

### Step 4: Run the search

Call `searchJiraIssuesUsingJql` with:

- `cloudId`: from Step 2
- `jql`: from Step 3
- `fields`: `["summary", "status", "priority", "issuelinks", "customfield_10021"]` (the last is the standard `Flagged` field; harmless if absent)
- `maxResults`: `50` unless the user asks for more (max 100)

If the response includes `nextPageToken`, ask the user whether to fetch more pages before continuing.

### Step 5: Format the output

Return a concise list, one ticket per line:

```
- KEY-123 — <summary> (status, priority)
```

Group by status when there are more than ~10 results. Always end with a one-line total: `Total: N blocking ticket(s)`.

If zero results, say so plainly and echo the JQL used so the user can adjust the scope.

## Examples

**Example 1 — project scope**

User: "Use the blocking skill on project ACME."

JQL:

```
(project = ACME) AND (issueLinkType in ("blocks", "is blocked by") OR "Flagged" is not EMPTY)
ORDER BY priority DESC, updated DESC
```

Output:

```
- ACME-412 — Migrate auth service (In Progress, High)
- ACME-389 — DB upgrade rollback plan (Blocked, Highest)
Total: 2 blocking ticket(s)
```

**Example 2 — current sprint, current user**

User: "List my blockers in the active sprint."

JQL:

```
(assignee = currentUser() AND sprint in openSprints()) AND (issueLinkType in ("blocks", "is blocked by") OR "Flagged" is not EMPTY)
ORDER BY priority DESC, updated DESC
```

## Notes

- The `Flagged` field id is usually `customfield_10021` on Jira Cloud, but instances vary. If the field is missing on the instance, the `is not EMPTY` clause simply matches nothing — that is fine.
- Do not transition, comment on, or edit any issue from this skill. Read-only.
