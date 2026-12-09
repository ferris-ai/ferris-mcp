# Ferris

[Ferris](https://tryferris.ai) acts as your project manager for delivery work. It keeps client projects on track by managing tasks, changes, and meetings. This plugin connects your AI assistant to the Ferris MCP server, so it can find what changed for you, keep tasks and issues up to date, and answer questions from your project knowledge: meetings, documents, and notes.

Every call runs as your Ferris account. The assistant can only see and change projects that you can see and change in Ferris.

## Install

The Ferris MCP server URL is:

```
https://api.tryferris.app/ferris/mcp
```

Each option below connects to that server. On the first connection, your assistant opens a browser window to sign in to Ferris (see [Authentication](#authentication)).

### Claude Code

Install the plugin, which adds the MCP server and the Ferris skills:

```
/plugin install ferris --marketplace https://github.com/ferris-ai/ferris-mcp.git
```

On Claude Code versions before 2.1.275, add the marketplace first:

```
/plugin marketplace add ferris-ai/ferris-mcp
/plugin install ferris@ferris
```

Or add only the MCP server:

```bash
claude mcp add --transport http --scope user ferris https://api.tryferris.app/ferris/mcp
```

Then run `/mcp` in a Claude Code session and sign in.

### Codex

Install the plugin:

```bash
codex plugin marketplace add https://github.com/ferris-ai/ferris-mcp.git
codex plugin add ferris@ferris
```

Or add only the MCP server, then sign in:

```bash
codex mcp add ferris --url https://api.tryferris.app/ferris/mcp
```

```bash
codex mcp login ferris
```

### Cursor

[Install Ferris in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=ferris&config=eyJ1cmwiOiJodHRwczovL2FwaS50cnlmZXJyaXMuYXBwL2ZlcnJpcy9tY3AifQ%3D%3D) (opens Cursor and adds the MCP server).

### Claude and ChatGPT

Add a custom connector with the server URL above, then sign in to Ferris when asked. Custom connectors depend on your plan and workspace settings.

## Authentication

The server uses OAuth 2.1. Your assistant opens a browser window, you sign in to Ferris (or confirm if you are already signed in), and the assistant stores the token. You can sign in with Google, an email magic link, or an email and password if your account has one.

## Your data and other people

Each tool call goes to the Ferris server at `api.tryferris.app` with the values the assistant passes to it. Ferris stores what you create or upload, as the [privacy policy](https://tryferris.ai/legal/privacy-policy) describes. The plugin itself stores nothing on your computer and sends data to no other service.

Some tools reach people other than you. The assistant uses them only when you ask:

| Action | Who learns about it |
| ------ | ------------------- |
| Assign a task to someone (`create_task`, `update_task`) | Ferris tells each new assignee. |
| @-mention someone in a comment (`create_task_comment`) | Ferris tells each person you mention. |
| Send or follow up on a client's task (`send_task_request`, `update_task_request`) | The client contact sees it on their portal and can get an email. |
| Invite someone to your organization (`invite_org_member`) | Ferris emails the invitation to them. |
| Send Ferris to a call (`add_ferris_to_meeting`) | Everyone in the call. Ferris joins as a participant named "Ferris" and records the call. Tell everyone in the call first. |

Ferris also keeps details about other people that you add or that it reads from your projects: team members and client contacts, with their names, email addresses, roles and time zones.

## Skills

| Skill | What it does |
| ----- | ------------ |
| `/ferris:whats-next` | Looks at what changed for you in the last few days and proposes concrete next tasks. |
| `ferris-project-tools` | Guidance the assistant uses when it works with Ferris projects, tasks, documents, and search. |

## Example prompts

- "What's new for me in Ferris this week?"
- "Summarize the open tasks on the Acme rollout project and who owns each one."
- "Search the Acme project for the decisions from last week's kickoff."
- "Create a task on the Acme project to send the API keys, due Friday, assigned to me."

## Tool reference

Tools marked **Write (destructive)** delete, cancel, remove, overwrite, or send something that cannot be taken back. Most assistants ask you to confirm before they run them.

### Your updates

| Tool | Access | What it does |
| ---- | ------ | ------------ |
| `list_my_recent_updates` | Read | List what changed for you in Ferris over the last few days, across your projects: tasks assigned to you, changes and new comments on your open tasks, @-mentions of you, client questions you own, tasks that were unblocked, and action items from recent meetings. |
| `get_daily_brief` | Read | Your daily brief for an organization, as the Ferris Inbox shows it: the headline, your moves across projects, quick calls waiting on you, and what is coming up. |
| `prepare_daily_brief` | Write | Start today's brief the way opening the Ferris Inbox does: fix today's moves and have Ferris write the brief. |
| `list_my_flow_cards` | Read | Your Flow cards in a project, as the Flow screen shows them: the tasks waiting on you, most worth doing first, each with its buttons and Ferris's digest. |
| `answer_flow_card` | Write (destructive) | Press a button on one of your Flow cards, as you. No Ferris agent follows up; the result says when people would have been told and gives Ferris's drafts. |

### Organizations and projects

| Tool | Access | What it does |
| ---- | ------ | ------------ |
| `list_organizations` | Read | List all organizations the authenticated user belongs to, including the user's role in each. |
| `list_projects` | Read | List the projects you can see, with each project's id, name, description, organization, and client account. |
| `get_project` | Read | Get full details of a specific project by ID, with its milestones and workstreams. |
| `create_project` | Write | Start a project as a draft, with you as its member and Project Manager. You confirm the kickoff in the Ferris app. |
| `list_project_changes` | Read | Change history of the project's goal and strategic objectives. |
| `update_project` | Write (destructive) | Update a project's fields. |

### Project team

| Tool | Access | What it does |
| ---- | ------ | ------------ |
| `list_project_members` | Read | People on the project team: name, email, role, and time zone. |
| `list_project_actors` | Read | People and agents you can assign or mention. Your own actor is marked `is_you`. |
| `list_project_contacts` | Read | Account contacts placed on this project. |
| `add_project_member` | Write | Put an organization member on a project with their org title, and set up their assistant. |
| `remove_project_member` | Write (destructive) | Take a member off a project. |
| `add_project_contact` | Write | Place an existing account contact on a project. |
| `update_project_contact` | Write (destructive) | Change a contact's role or primary flag on one project. |
| `remove_project_contact` | Write (destructive) | Take a contact off a project. |

### Tasks and issues

| Tool | Access | What it does |
| ---- | ------ | ------------ |
| `list_tasks` | Read | List tasks on a project, filtered by status, deliverable, assignee, or kind (general, issue, or administrative). |
| `search_tasks` | Read | Search a project's board tasks by keyword in their title and description. |
| `get_task` | Read | Get details for a single task including assignees. |
| `get_task_requests` | Read | What a task asked a client, round by round, and their answers. |
| `create_task` | Write | Create a board task on a project. |
| `update_task` | Write (destructive) | Change a task. To complete it, set status `completed` with a `resolution`; to cancel it, set status `cancelled` with a `reason`. |
| `update_task_request` | Write (destructive) | Write what a client's task asks: the ask and the questions. Before it is sent this only saves it. On a task the client has answered it asks a follow-up, which goes to the client right away. |
| `send_task_request` | Write (destructive) | Send a client's staged task to the client, as you: it goes live on their portal and they are emailed when the portal does that. |
| `unsend_task_request` | Write (destructive) | Take a sent client task back off their portal, as you, without telling them. `send_task_request` sends it again. |
| `cancel_task` | Write (destructive) | Cancel a task with a reason. It stays in Ferris with status `cancelled`, and the reason is stored as its close reason. |
| `commit_task` | Write (destructive) | Commit a planned task: you agree the work will be done. |
| `list_task_relations` | Read | What blocks a task, what it blocks, and related tasks. |
| `list_task_changes` | Read | Change history of one task. |
| `list_issues` | Read | List issue tasks for a project. |
| `get_issue` | Read | One issue, with its close reason when it is closed. |
| `update_issue` | Write (destructive) | Change an issue's title, description, priority, assignees, dates or status. To cancel it, set status `cancelled` with a `reason`. |
| `resolve_issue` | Write (destructive) | Complete an issue with its resolution. The resolution is stored as its close reason and pinned as a comment. |
| `list_task_attachments` | Read | List a task's attachments: reference files, drafts, and published deliverables. |
| `get_attachment_download_url` | Read | Get a short-lived download link for one task attachment. |
| `attach_task_file` | Write | Attach a file to a task or one of its comments. |

### Task comments

| Tool | Access | What it does |
| ---- | ------ | ------------ |
| `list_task_comments` | Read | List the note comments on a task, oldest first, with threaded replies and @-mentions. |
| `create_task_comment` | Write | Post a note comment on a task. |
| `update_task_comment` | Write (destructive) | Edit the body of a note comment you authored. |
| `delete_task_comment` | Write (destructive) | Delete a note comment you authored, including its @-mentions. |

### Deliverables and requirements

| Tool | Access | What it does |
| ---- | ------ | ------------ |
| `list_deliverables` | Read | Deliverables on a project, each with the requirement_ids it satisfies. You can filter by workstream. |
| `get_deliverable` | Read | Get one deliverable on a project, with the requirement_ids it satisfies. |
| `create_deliverable` | Write | Create a deliverable on a project. |
| `update_deliverable` | Write (destructive) | Change a deliverable. |
| `cancel_deliverable` | Write (destructive) | Cancel a deliverable. Its tasks stay and lose the deliverable link. |
| `list_deliverable_relations` | Read | What a deliverable waits on and what waits on it. |
| `list_deliverable_changes` | Read | Change history of one deliverable, or of every deliverable on the project. |
| `list_requirements` | Read | List the project's requirements: the conditions the delivered result must meet. |
| `bulk_create_requirements` | Write | Create requirements on a project (1-50). |
| `update_requirement` | Write (destructive) | Change a requirement. |
| `delete_requirement` | Write (destructive) | Delete a requirement and its deliverable links. |
| `list_requirement_changes` | Read | Change history of one requirement, or of every requirement on the project. |

### Milestones and workstreams

| Tool | Access | What it does |
| ---- | ------ | ------------ |
| `list_milestones` | Read | Milestones on a project in date order, each with its target date, status, owner, team, and deliverable_ids. |
| `create_milestone` | Write | Create a milestone: a dated checkpoint for a set of deliverables. |
| `update_milestone` | Write (destructive) | Change a milestone. Only the fields you send change. |
| `cancel_milestone` | Write (destructive) | Cancel a milestone. Its deliverables stay. |
| `list_milestone_changes` | Read | Change history of one milestone, or of every milestone on the project. |
| `list_workstreams` | Read | Workstreams on a project, each with its deliverable_ids. A workstream groups deliverables by topic. |
| `create_workstream` | Write | Create a workstream. A deliverable you list moves into it. |
| `update_workstream` | Write (destructive) | Change a workstream. Only the fields you send change. |
| `delete_workstream` | Write (destructive) | Delete a workstream. Its deliverables stay, in no workstream. |
| `list_workstream_changes` | Read | Change history of one workstream, or of every workstream on the project. |

### Documents and search

| Tool | Access | What it does |
| ---- | ------ | ------------ |
| `list_documents` | Read | List documents (metadata only, no content). |
| `get_document` | Read | Get one document's metadata by id: filename, display_name, document_type, processing status, file_size, mime_type, its external link, a summary when one exists, and when it was added and processed. |
| `get_document_summary` | Read | Get a single document's AI-generated summary and metadata (works for both project and org-level documents). |
| `upload_document` | Write | Upload a file to a project or an organization and start processing. |
| `list_generated_artifacts` | Read | List the documents Ferris produced and published to the Project Library, newest first. |
| `get_artifact_download_url` | Read | Get a short-lived download link for a generated artifact. |
| `search_project_context` | Read | Semantic search over a project's knowledge base. |
| `search_software_context` | Read | Search a software platform's documentation for this project. |
| `list_software_banks` | Read | The software platforms whose documentation is enabled on a project. |
| `search_org_context` | Read | Semantic search over your organization's own playbooks, templates and past work, and synced content not routed to a single project. |

### Meetings

| Tool | Access | What it does |
| ---- | ------ | ------------ |
| `add_ferris_to_meeting` | Write | Send Ferris to a Meet, Zoom, or Teams call to record it and capture the transcript. |

`add_ferris_to_meeting` records other people. Ferris joins the call as a participant named "Ferris", so everyone in the call can see it in the participant list. It records the call's audio and video and makes a transcript. Before you send Ferris to a call, tell everyone in the call that Ferris records it, and follow the recording consent laws that apply to you and to them.

### Client accounts and contacts

| Tool | Access | What it does |
| ---- | ------ | ------------ |
| `list_accounts` | Read | List client companies (accounts) in an organization. |
| `get_account` | Read | One client company (account). |
| `create_account` | Write | Create a client company (account) in an organization. |
| `update_account` | Write (destructive) | Change a client company. |
| `list_account_contacts` | Read | People who belong to a client company. |
| `get_account_contact` | Read | One person on a client company. |
| `create_account_contact` | Write | Add a person to a client company. |
| `update_account_contact` | Write (destructive) | Change a person on a client company. |

### Organization members and labels

| Tool | Access | What it does |
| ---- | ------ | ------------ |
| `list_org_members` | Read | People in an organization: user_id, name, email, org role (owner, admin, member, viewer), title, and time zone. |
| `update_org_member` | Write (destructive) | Change a person's org role or title. |
| `invite_org_member` | Write (destructive) | Email an invitation to join the organization. |
| `list_org_invitations` | Read | Invitations that have not been accepted yet. |
| `revoke_org_invitation` | Write (destructive) | Withdraw an invitation that has not been accepted. |
| `list_org_labels` | Read | Labels an organization defines. |
| `create_org_label` | Write | Add a label to an organization. |
| `update_org_label` | Write (destructive) | Rename or restyle a label. |
| `archive_org_label` | Write (destructive) | Hide a label from pickers. |

See [skills/ferris-project-tools/SKILL.md](skills/ferris-project-tools/SKILL.md) for each tool's inputs and example workflows.

## Plugin structure

```
ferris-mcp-plugins/
├── .claude-plugin/
│   ├── plugin.json                # Claude Code plugin manifest
│   └── marketplace.json           # Marketplace catalog (Claude Code and Codex)
├── .codex-plugin/plugin.json      # Codex plugin manifest
├── .cursor-plugin/plugin.json     # Cursor plugin manifest
├── skills/
│   ├── ferris-project-tools/
│   │   └── SKILL.md               # Tool guidance and workflows
│   └── whats-next/
│       └── SKILL.md               # /ferris:whats-next
├── .app.json                      # Published Ferris app reference (Codex)
├── .mcp.json                      # MCP server config (Claude Code)
├── mcp.json                       # MCP server config (Cursor)
├── assets/
│   └── logo.svg
├── LICENSE
└── README.md
```

## Support

Email support@tryferris.ai for help with the plugin, the MCP server or your Ferris account. To report a problem with this repository, open an issue on GitHub.

- Privacy policy: https://tryferris.ai/legal/privacy-policy
- Terms of service: https://tryferris.ai/legal/terms-of-service

## License

MIT. See [LICENSE](LICENSE).
