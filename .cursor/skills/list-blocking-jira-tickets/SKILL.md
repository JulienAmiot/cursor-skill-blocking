---
name: list-blocking-jira-tickets
description: >-
  Connects to Jira via the `user-atlassian` MCP server and lists currently
  active "blocking" tickets in a user-specified scope (typically a project key,
  optionally narrowed by sprint, assignee, or label). A ticket counts as
  blocking when it has a `blocks` / `is blocked by` issue link or when its
  `Flagged` field is set. By default, closed tickets (`statusCategory = Done`)
  are excluded. Returns each matching ticket's key, summary, status, and the
  keys it blocks / is blocked by. Use only when the user explicitly invokes
  this skill (e.g. "list blocking tickets", "use the blocking skill").
disable-model-invocation: true
---

# List Blocking Jira Tickets

Lists Jira tickets that are currently blocked, blocking other work, or flagged as impediments — within a scope the user provides.

## Required MCP server

This skill depends on the `user-atlassian` MCP server. If those tools are not available, stop and tell the user to enable the Atlassian MCP server before retrying.

Tools used:

- `getAccessibleAtlassianResources` — resolve `cloudId`
- `searchJiraIssuesUsingJql` — run the search
- `getJiraIssue` (optional, only when the user asks for issue-link details on a single ticket)

## Workflow

Copy this checklist and track progress:

```
Task progress:
- [ ] Step 1: Get the scope from the user (project key required)
- [ ] Step 2: Resolve the cloudId
- [ ] Step 3: Build the JQL query
- [ ] Step 4: Run the search
- [ ] Step 5: Format the output
```

### Step 1: Get the scope

Ask the user for a scope if they did not already provide one. **A Jira project key is required** — searches without a project filter routinely time out at >60 s on large Atlassian instances and are almost never what the user wants. If the user only gives a sprint / assignee / label clause, ask them which project to scope to as well.

Accept any combination of:

- A project key (required, e.g. `PROJ`) → `project = PROJ`
- A sprint clause (e.g. `sprint in openSprints()`)
- An assignee (e.g. `currentUser()`, `"john.doe"`) → `assignee = ...`
- A label (e.g. `labels = team-x`)
- A raw JQL fragment to AND in

Combine them with `AND` and treat the result as `<scope>`.

### Step 2: Resolve the cloudId

If the user supplied a Jira site URL (e.g. `acme.atlassian.net`), try passing that hostname as `cloudId` first. Otherwise call `getAccessibleAtlassianResources` and pick the matching site. If multiple sites are returned and the choice is ambiguous, ask the user which one to use.

### Step 3: Build the JQL

Combine the user scope with the blocking filter and the default freshness filter:

```
(<scope>) AND statusCategory != Done AND (
  issueLinkType in ("blocks", "is blocked by")
  OR "Flagged" is not EMPTY
)
ORDER BY updated DESC
```

Notes:

- `statusCategory != Done` excludes `Done` / `Cancelled` / `Released` tickets, which usually carry stale `blocks` links from before they were closed. If the user asks to *include* closed tickets ("show historical blockers", "include done"), drop this clause.
- `ORDER BY updated DESC` is the default because most Jira instances assign the same priority to almost every ticket, making `priority DESC` useless. If the user explicitly asks for priority ordering, prepend `priority DESC,`.
- Do not add a status-text filter (e.g. `status = "Blocked"`) — every Jira instance defines its own statuses, so this is unsafe.

### Step 4: Run the search

Call `searchJiraIssuesUsingJql` with:

- `cloudId`: from Step 2
- `jql`: from Step 3
- `fields`: `["summary", "status", "priority", "issuelinks"]`
  - Do **not** request `customfield_10021`. On many Jira instances (Sanofi included) that id is the sprint **rank**, not the **Flagged** field. The JQL clause `"Flagged" is not EMPTY` resolves the field by name and is unaffected — but reading the field by id will return misleading data. If the user actually needs to inspect the Flagged value, look it up first via the issue's `names` expansion.
- `maxResults`: `50` unless the user asks for more (max 100)

If the response includes `nextPageToken`, ask the user whether to fetch more pages before continuing.

### Step 5: Format the output

For each issue, derive its **block links** by scanning `issuelinks[]` for entries where `type.name == "Blocks"` (i.e. `inward = "is blocked by"`, `outward = "blocks"`). For each such link, record:

- direction (`blocks` if `outwardIssue` is present, `is blocked by` if `inwardIssue` is present)
- the linked issue's `key` and `status.name`

Return a concise list, one ticket per line:

```
- KEY-123 — <summary> (status, priority) — blocks KEY-456 (TO DO); is blocked by KEY-789 (In Progress)
```

If a ticket has no `Blocks`-type link, it matched only the Flagged clause — append ` — flagged only` to its line.

When there are more than ~10 results, group by `statusCategory` (`To Do`, `In Progress`). Always end with a one-line total: `Total: N blocking ticket(s) (M flagged-only)`.

If zero results, say so plainly and echo the JQL used so the user can adjust the scope.

When the response set is structured/larger than ~5 rows or the user is exploring, also offer to render a Cursor canvas with sortable status columns and clickable Jira links.

## Examples

**Example 1 — project scope (default freshness)**

User: "Use the blocking skill on project ACME."

JQL:

```
(project = ACME) AND statusCategory != Done AND (issueLinkType in ("blocks", "is blocked by") OR "Flagged" is not EMPTY)
ORDER BY updated DESC
```

Output:

```
- ACME-412 — Migrate auth service (In Progress, High) — blocks ACME-415 (TO DO)
- ACME-389 — DB upgrade rollback plan (TO DO, Highest) — is blocked by ACME-100 (In Progress); flagged only
Total: 2 blocking ticket(s) (0 flagged-only)
```

**Example 2 — current sprint, current user, including closed**

User: "List my blockers in the active sprint, including done ones."

JQL (note the dropped `statusCategory != Done`):

```
(project = ACME AND assignee = currentUser() AND sprint in openSprints()) AND (issueLinkType in ("blocks", "is blocked by") OR "Flagged" is not EMPTY)
ORDER BY updated DESC
```

## Notes

- `Flagged` is referenced by **name** in JQL, never by customfield id — the id varies per instance.
- `issueLinkType in ("blocks", "is blocked by")` matches issues that have *any* such link in *either* direction. The Step 5 post-processing is what tells the user *which* direction.
- Read-only: do not transition, comment on, or edit any issue from this skill.
