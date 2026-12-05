---
name: ferris-project-tools
description: Work with Ferris projects, tasks, issues, deliverables, milestones, workstreams, requirements, documents, meetings, and client contacts, see what changed and what is planned, forecast the schedule, and search project, organization or Ferris product knowledge. Use when working with client projects, tracking tasks, reviewing documents, searching project context, or answering how Ferris itself works.
---

# Ferris Project Tools

Use the Ferris MCP tools to find what changed, search project knowledge, and manage tasks and documents. Every tool runs as the signed-in Ferris user and only reaches projects that user can access.

## When to Use

- Finding what changed for the user recently, or what to work on next (`list_my_recent_updates`)
- The user's daily brief across their projects, as the Ferris Inbox shows it (`get_daily_brief`)
- The user's Flow cards in a project, one at a time, and their buttons (`list_my_flow_cards`, `answer_flow_card`)
- Searching project knowledge for meetings, decisions, documents, and notes
- Answering how Ferris itself works (Inbox, Tasks, Chat, client portal, magic links, meetings, knowledge, sync, workflows, agents, integrations) with `search_software_context` and bank `ferris-documentation`
- Looking up third-party platform docs (Qualtrics, EngineHire, and others) attached to a project
- Creating, updating, or tracking tasks, issues, deliverables, milestones, workstreams, and requirements
- Finding planned tasks (suggested, nobody agreed yet) and committing them (`list_tasks` with `commitment`, `commit_task`)
- What blocks what (`list_task_relations`, `list_deliverable_relations`) and who changed what (`list_*_changes`)
- The schedule forecast and what-ifs (`get_schedule_forecast`, `simulate_scenario`)
- Searching the organization's own playbooks, templates and past work (`search_org_context`)
- Starting a new project as a draft (`create_project`)
- Browsing project documents and their summaries
- Looking up project members, contacts, and actors for task assignment

## Key Workflow Pattern

For "what's new" or "what should I do next" questions, start with `list_my_recent_updates`. It works across all of the user's projects and needs no ids.

For "my brief" or "what's my day", call `get_daily_brief` with the organization id from `list_organizations`. It only reads. When `preparing` is true, Ferris is still writing the day's headline; show what is there, and later reads fill in the rest of the sentences. With a `project_id`, only that project's part comes back. `prepare_daily_brief` starts the brief the way opening the Ferris Inbox does (it fixes today's moves); call it only when the user asks for their brief and it has not been started today, then read it again with `get_daily_brief`.

For "go through my Flow", call `list_my_flow_cards` with the project id and show one card at a time: its headline, Ferris's sitrep and recommended button, and its buttons. Press a button with `answer_flow_card` only after the user picks it; a button with an `input_label` needs their words in `input` (an option button sends the chosen option's label), one with `needs_person` a `person_actor_id`, and `not_needed` a `reason_pick` from the button's `reasons` (with `covered_by_task`, the covering task's id in `linked_task_id`). When the result has `others_not_told: true`, tell the user nobody was told and show `drafted_messages`; offer to post one as a task comment, and post nothing without a yes.

For one project's next steps, `get_next_actions` ranks the user's own work by default. In `list_project_actors`, the user's own actor has `is_you: true`.

Most other tools need a `project_id`. Get it from `list_projects` (optionally with `name_filter`), then pass it to the other calls.

To pick the right search tool:

- Client engagement knowledge (meetings, decisions, SOW, people, project documents) → `search_project_context`
- How Ferris itself works → `search_software_context` with `bank: "ferris-documentation"`
- How a connected platform works (Qualtrics, EngineHire, etc.) → `search_software_context` with a bank name from `list_software_banks`
- The organization's own playbooks, templates and past work, and synced content not routed to a single project → `search_org_context` with the organization id

Do not use `search_software_context` for what happened on an engagement. Do not use `search_project_context` for Ferris product how-to.

## Rules the server enforces

- A tool refuses inputs it does not list. Send only the inputs in the tables below.
- Ids are UUIDs. A task number like `97` is not a `task_id`; get the id from `list_tasks` or `search_tasks`.
- List tools page with `limit` and `offset`. When a response has `has_more: true`, call again with a higher `offset`.
- `assignees` are objects with `actor_id` (from `list_project_actors`) and a RACI `raci_role`: `responsible`, `accountable`, `consulted`, or `informed`. Sending `assignees` replaces the whole set.
- A task has one assignee, its `responsible`: the person who does the step, or the client contact who has to answer or act. Put who signs off, gives input or is kept informed on the task's deliverable (`update_deliverable`), not on the task. `list_deliverables` returns each deliverable's `assignees`.
- A client's sign-off or decision is its own task with the client contact as `responsible`. Leave its `estimated_days` empty.
- To ask a client for something, create the task with the client contact as `responsible` and `portal_task_state` `needs_review`, then write what it asks with `update_task_request` (`ask`, and `questions` as `{label, type, required, options, helpText}`). Show the user the text first. Nothing goes to the client until it is sent: with `send_task_request`, only when the user says to send it, or by a person in Ferris. Once the client has answered, `update_task_request` asks a follow-up, which goes to the client right away: confirm the text and the send with the user first. A round the client hasn't answered can't be changed here. A sent task can be taken back off the client's portal with `unsend_task_request`, only on the user's word: the client isn't told and may have seen it already. It goes back to `ready_to_send`; `send_task_request` sends it again, `cancel_task` closes it.

Task statuses: `backlog`, `pending`, `in_progress`, `review`, `blocked`, `completed`, `cancelled`. Priorities: `critical`, `high`, `medium`, `low`.

## Planned tasks, relations and history

- A task's `commitment` is `planned` (Ferris or someone suggested it; nobody agreed yet) or `committed`. `list_tasks` with `commitment: "planned"` lists the suggestions. `commit_task` commits one; ask the user first, since it tells the task's people.
- `list_task_relations` and `list_deliverable_relations` return links in both directions. `is_blocked_by` means the source waits on the target; `blocks` means the source must finish before the target starts.
- The `list_*_changes` tools return change history, newest first: `field_name`, `old_value`, `new_value`, `actor_id`, `created_at`. `list_task_changes` needs a `task_id`. The deliverable, milestone, workstream and requirement tools take one item's id, or none for every item on the project; send `since` with none.
- `attach_task_file` attaches a file (base64, at most 50 MB) to a task or one of its comments.

## Forecast and what-ifs

`get_schedule_forecast` reads the stored forecast: the likely (P50) and fairly sure (P80) finish dates, the chance of finishing on time, each deliverable's dates, and the tasks that move the date most. A draft project returns plan dates instead (`basis: "plan"`).

`simulate_scenario` answers a what-if, from a `question` in words or from `events`. Nothing is saved. If it returns only `clarifying_question`, ask the user and send their answer as a new question. It can take up to 45 seconds.

## New projects

`create_project` creates a draft with the user as its member and Project Manager. A draft runs nothing until the kickoff is confirmed in the Ferris app: give the user `app_url`, where they add the team, documents and requirements and start the project.

## Milestones and workstreams

A milestone is a dated checkpoint. It groups the deliverables that must be done by its `target_date` (`YYYY-MM-DD`).

- `date_source` says where the date comes from. `client` is a date the client committed to. `internal` is your own target. The default is `internal`.
- Milestone statuses: `planned`, `in_progress`, `met`, `missed`, `cancelled`. A new milestone is `planned`.
- A deliverable can be in more than one milestone.
- In milestone `assignees`, the `accountable` person is the owner. The `consulted` and `informed` people are the team.
- `list_milestones` returns milestones in date order. If you omit `status`, it returns all milestones that are not cancelled.
- `cancel_milestone` keeps the milestone's deliverables.

A workstream groups deliverables by topic.

- A workstream name must be unique in the project.
- A deliverable is in one workstream at most. If you list a deliverable in a workstream, it moves from its old workstream.
- To move one deliverable, you can also set `workstream_id` with `update_deliverable`. Send `null` to take it out of its workstream.
- `delete_workstream` keeps the workstream's deliverables. They are then in no workstream.

On `update_milestone` and `update_workstream`, only the fields you send change. `deliverable_ids` and `assignees` each replace the whole set.

`get_project` also returns the project's milestones and workstreams, each with its `deliverable_ids`.

## Search notes

`search_project_context` searches all project knowledge: meetings, documents, and notes. Use `document_ids` from `list_documents` to search only those documents.

`search_software_context` searches a software bank attached to the project:

- `bank: "ferris-documentation"`: Ferris product how-to
- Other banks (`qualtrics`, `enginehire`, ...): third-party platform docs enabled on the project. `list_software_banks` lists them.

If the bank is not enabled on the project, the tool returns the banks that are. Ask complete questions, not keywords. If a Ferris how-to result is an overview page, run one follow-up query for the related topic.

Use Ferris how-to facts in your answer without citing them, and do not mention the bank name. Third-party banks may include a `source_url`, which you can cite.

## Tool Reference

### Your updates

| Tool | Required | Optional |
| ---- | -------- | -------- |
| `list_my_recent_updates` | -- | `days`, `project_id`, `limit` |
| `get_daily_brief` | `organization_id` | `timezone`, `project_id` |
| `prepare_daily_brief` | `organization_id` | `timezone`, `project_id` |
| `list_my_flow_cards` | `project_id` | `limit`, `start` |
| `answer_flow_card` | `project_id`, `task_id`, `button` | `input`, `person_actor_id`, `task_ids`, `reason_pick`, `linked_task_id` |
| `get_next_actions` | `project_id` | `actor_id`, `limit` |

### Organizations and projects

| Tool | Required | Optional |
| ---- | -------- | -------- |
| `list_organizations` | -- | -- |
| `list_projects` | -- | `name_filter`, `limit`, `offset` |
| `get_project` | `project_id` | -- |
| `create_project` | `organization_id`, `name` | `description`, `account_id`, `language` |
| `update_project` | `project_id` | `name`, `description`, `language` |
| `list_project_changes` | `project_id` | `since`, `limit`, `offset` |
| `get_schedule_forecast` | `project_id` | -- |
| `simulate_scenario` | `project_id` | `question`, `events` |

### Project team

| Tool | Required | Optional |
| ---- | -------- | -------- |
| `list_project_members` | `project_id` | -- |
| `list_project_actors` | `project_id` | `actor_type` |
| `list_project_contacts` | `project_id` | -- |
| `add_project_member` | `project_id`, `user_id` | `member_subtype`, `is_primary` |
| `remove_project_member` | `project_id`, `user_id` | -- |
| `add_project_contact` | `project_id`, `account_contact_id` | `role`, `is_primary` |
| `update_project_contact` | `project_id`, `account_contact_id` | `role`, `is_primary` |
| `remove_project_contact` | `project_id`, `account_contact_id` | -- |

### Tasks and issues

| Tool | Required | Optional |
| ---- | -------- | -------- |
| `list_tasks` | `project_id` | `kind`, `commitment`, `status`, `deliverable_id`, `assigned_actor_id`, `mentioned_actor_id`, `limit`, `offset` |
| `search_tasks` | `project_id`, `query` | `status`, `deliverable_id`, `priority`, `assigned_actor_id`, `limit`, `offset` |
| `get_task` | `project_id`, `task_id` | -- |
| `get_task_requests` | `project_id`, `task_id` | -- |
| `create_task` | `project_id`, `title` | `status`, `description`, `priority`, `deliverable_id`, `assignees`, `estimated_days`, `due_date`, `start_date`, `portal_task_state`, `kind` |
| `update_task` | `project_id`, `task_id` | `title`, `description`, `status`, `priority`, `deliverable_id`, `assignee_ids`, `assignees`, `estimated_days`, `due_date`, `start_date`, `resolution`, `reason`, `portal_task_state` |
| `update_task_request` | `project_id`, `task_id` | `ask`, `questions` |
| `send_task_request` | `project_id`, `task_id` | -- |
| `unsend_task_request` | `project_id`, `task_id` | -- |
| `cancel_task` | `project_id`, `task_id`, `reason` | -- |
| `commit_task` | `project_id`, `task_id` | -- |
| `list_task_relations` | `project_id`, `task_id` | `limit`, `offset` |
| `list_task_changes` | `project_id`, `task_id` | `since`, `limit`, `offset` |
| `list_issues` | `project_id` | `status`, `limit`, `offset` |
| `get_issue` | `project_id`, `issue_id` | -- |
| `update_issue` | `project_id`, `issue_id` | `title`, `description`, `status`, `priority`, `deliverable_id`, `assignee_ids`, `assignees`, `estimated_days`, `due_date`, `start_date`, `reason` |
| `resolve_issue` | `project_id`, `issue_id`, `resolution` | -- |
| `list_task_attachments` | `project_id`, `task_id` | -- |
| `get_attachment_download_url` | `project_id`, `task_id`, `attachment_id` | `expires_in_minutes` |
| `attach_task_file` | `project_id`, `task_id`, `filename`, `content_base64` | `label`, `comment_id` |

### Task comments

| Tool | Required | Optional |
| ---- | -------- | -------- |
| `list_task_comments` | `project_id`, `task_id` | `limit`, `offset` |
| `create_task_comment` | `project_id`, `task_id`, `body` | `parent_comment_id`, `mention_actor_ids` |
| `update_task_comment` | `project_id`, `comment_id`, `body` | -- |
| `delete_task_comment` | `project_id`, `comment_id` | -- |

### Deliverables and requirements

| Tool | Required | Optional |
| ---- | -------- | -------- |
| `list_deliverables` | `project_id` | `status`, `requirement_id`, `workstream_id`, `limit`, `offset` |
| `get_deliverable` | `project_id`, `deliverable_id` | -- |
| `create_deliverable` | `project_id`, `title` | `status`, `description`, `priority`, `requirement_ids`, `workstream_id`, `start_date`, `due_date`, `assignees` |
| `update_deliverable` | `project_id`, `deliverable_id` | `title`, `description`, `status`, `priority`, `requirement_ids`, `workstream_id`, `start_date`, `due_date`, `assignees` |
| `cancel_deliverable` | `project_id`, `deliverable_id` | -- |
| `list_deliverable_relations` | `project_id`, `deliverable_id` | `limit`, `offset` |
| `list_deliverable_changes` | `project_id` | `deliverable_id`, `since`, `limit`, `offset` |
| `list_requirements` | `project_id` | `status`, `uncovered_only`, `limit`, `offset` |
| `bulk_create_requirements` | `project_id`, `items` | -- |
| `update_requirement` | `project_id`, `requirement_id` | `title`, `description`, `requirement_type`, `status`, `met_at`, `acceptance_criteria`, `source`, `sort_order`, `assignees` |
| `delete_requirement` | `project_id`, `requirement_id` | -- |
| `list_requirement_changes` | `project_id` | `requirement_id`, `since`, `limit`, `offset` |

A requirement's `status` is `proposed`, `confirmed`, `withdrawn` or `done`. Set `done` when someone says the requirement is met. `met_at` says when: it is set only with `done`, defaults to now, and is cleared when the status leaves `done`.

### Milestones and workstreams

| Tool | Required | Optional |
| ---- | -------- | -------- |
| `list_milestones` | `project_id` | `status`, `deliverable_id`, `limit`, `offset` |
| `create_milestone` | `project_id`, `name` | `description`, `target_date`, `date_source`, `status`, `deliverable_ids`, `assignees` |
| `update_milestone` | `project_id`, `milestone_id` | `name`, `description`, `target_date`, `date_source`, `status`, `deliverable_ids`, `assignees` |
| `cancel_milestone` | `project_id`, `milestone_id` | -- |
| `list_milestone_changes` | `project_id` | `milestone_id`, `since`, `limit`, `offset` |
| `list_workstreams` | `project_id` | `limit`, `offset` |
| `create_workstream` | `project_id`, `name` | `description`, `deliverable_ids` |
| `update_workstream` | `project_id`, `workstream_id` | `name`, `description`, `deliverable_ids` |
| `delete_workstream` | `project_id`, `workstream_id` | -- |
| `list_workstream_changes` | `project_id` | `workstream_id`, `since`, `limit`, `offset` |

### Documents and search

| Tool | Required | Optional |
| ---- | -------- | -------- |
| `list_documents` | `project_id` | `scope`, `document_type`, `status`, `since`, `until`, `query`, `limit`, `offset` |
| `get_document` | `document_id` | -- |
| `get_document_summary` | `project_id`, `document_id` | -- |
| `upload_document` | `filename`, `content_base64` | `project_id`, `organization_id` |
| `list_generated_artifacts` | `project_id` | `since`, `until`, `format`, `source`, `limit`, `offset` |
| `get_artifact_download_url` | `project_id`, `artifact_id` | `expires_in_minutes` |
| `search_project_context` | `project_id`, `query` | `document_ids`, `limit` |
| `search_software_context` | `project_id`, `query`, `bank` | `limit` |
| `list_software_banks` | `project_id` | `limit`, `offset` |
| `search_org_context` | `organization_id`, `query` | `limit` |

### Meetings

| Tool | Required | Optional |
| ---- | -------- | -------- |
| `add_ferris_to_meeting` | `title`, `meeting_url` | `start_time`, `transcript_language`, `project_id`, `organization_id` |

### Client accounts and contacts

| Tool | Required | Optional |
| ---- | -------- | -------- |
| `list_accounts` | `organization_id` | `limit`, `offset` |
| `get_account` | `account_id` | -- |
| `create_account` | `organization_id`, `name` | `description`, `website`, `industry` |
| `update_account` | `account_id` | `name`, `description`, `website`, `industry` |
| `list_account_contacts` | `account_id` | `limit`, `offset` |
| `get_account_contact` | `account_contact_id` | -- |
| `create_account_contact` | `account_id`, `first_name`, `last_name` | `email`, `phone`, `title`, `is_primary`, `project_id`, `project_role` |
| `update_account_contact` | `account_contact_id` | `first_name`, `last_name`, `email`, `phone`, `title`, `is_primary` |

### Organization members and labels

| Tool | Required | Optional |
| ---- | -------- | -------- |
| `list_org_members` | `organization_id` | `limit`, `offset` |
| `update_org_member` | `organization_id`, `user_id` | `role`, `title_id` |
| `invite_org_member` | `organization_id`, `email` | `role`, `title_id`, `project_id` |
| `list_org_invitations` | `organization_id` | `limit`, `offset` |
| `revoke_org_invitation` | `invitation_id` | -- |
| `list_org_labels` | `organization_id` | `type` |
| `create_org_label` | `organization_id`, `type`, `name` | `description`, `color` |
| `update_org_label` | `label_id` | `name`, `description`, `color`, `sort_order` |
| `archive_org_label` | `label_id` | -- |

## Common Workflows

### What's new for me

```json
{ "tool": "list_my_recent_updates", "arguments": { "days": 7 } }
```

Each update has a `type` (`assigned`, `unblocked`, `updated`, `comment`, `mention`, `client_question`, `meeting_action_item`), a date, the project and task, a link, and a short reason.

### Find and search a project's knowledge

```json
// 1. Find the project
{ "tool": "list_projects", "arguments": { "name_filter": "Acme" } }

// 2. Search its knowledge
{ "tool": "search_project_context", "arguments": {
  "project_id": "<project_id>",
  "query": "What were the key decisions from the kickoff meeting?"
} }
```

### Look up how Ferris itself works

```json
{ "tool": "search_software_context", "arguments": {
  "project_id": "<project_id>",
  "query": "How do magic links work for the client portal?",
  "bank": "ferris-documentation"
} }
```

### Create a task from discovered context

```json
// 1. Search for context
{ "tool": "search_project_context", "arguments": {
  "project_id": "<project_id>",
  "query": "action items from last week"
} }

// 2. Find who to assign
{ "tool": "list_project_actors", "arguments": { "project_id": "<project_id>" } }

// 3. Create the task
{ "tool": "create_task", "arguments": {
  "project_id": "<project_id>",
  "title": "Follow up on API integration timeline",
  "priority": "high",
  "due_date": "2026-08-15",
  "assignees": [{ "actor_id": "<actor_id>", "raci_role": "responsible" }]
} }
```

### Review planned work and commit it

```json
// 1. The planned tasks on a deliverable
{ "tool": "list_tasks", "arguments": {
  "project_id": "<project_id>",
  "deliverable_id": "<deliverable_id>",
  "commitment": "planned"
} }

// 2. What one of them waits on
{ "tool": "list_task_relations", "arguments": { "project_id": "<project_id>", "task_id": "<task_id>" } }

// 3. After the user agrees, commit it
{ "tool": "commit_task", "arguments": { "project_id": "<project_id>", "task_id": "<task_id>" } }
```

### What changed on the plan this week

```json
{ "tool": "list_milestone_changes", "arguments": {
  "project_id": "<project_id>",
  "since": "2026-12-01T00:00:00Z"
} }
```

### Plan a milestone

```json
// 1. Find the deliverables
{ "tool": "list_deliverables", "arguments": { "project_id": "<project_id>" } }

// 2. Create the milestone with its date and owner
{ "tool": "create_milestone", "arguments": {
  "project_id": "<project_id>",
  "name": "Pilot go-live",
  "target_date": "2026-09-30",
  "date_source": "client",
  "deliverable_ids": ["<deliverable_id>", "<deliverable_id>"],
  "assignees": [{ "actor_id": "<actor_id>", "raci_role": "accountable" }]
} }
```

### Review a document

```json
// 1. List project documents
{ "tool": "list_documents", "arguments": { "project_id": "<project_id>" } }

// 2. Get the summary
{ "tool": "get_document_summary", "arguments": {
  "project_id": "<project_id>",
  "document_id": "<document_id>"
} }

// 3. Search inside it for details
{ "tool": "search_project_context", "arguments": {
  "project_id": "<project_id>",
  "query": "What does the SOW say about payment terms?",
  "document_ids": ["<document_id>"]
} }
```
