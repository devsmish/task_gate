# Specification: Task/Project Management API (mini-Trello/Jira)

## 1. Project goal

Build a backend service for managing tasks within organizations that demonstrates:
- design of a complex relational data model
- a multi-level role-based access control system (RBAC)
- asynchronous event processing (webhooks, notifications)
- a clean layered architecture and testing

Format: a portfolio pet project, run locally via Docker Compose (no cloud deployment at the first stage).

---

## 2. Technology stack

| Layer | Technology |
|---|---|
| Language / framework | Python 3.12, FastAPI |
| Database | PostgreSQL 16 |
| ORM / migrations | SQLAlchemy 2.0 (async), Alembic |
| Validation | Pydantic v2 |
| Cache / queue | Redis + ARQ |
| Authentication | JWT (access + refresh), bcrypt |
| Tests | pytest, pytest-asyncio, httpx, testcontainers |
| Infrastructure | Docker, Docker Compose |
| CI | GitHub Actions (lint, tests) |
| Logging | structlog |

---

## 3. Roles and access levels

Permissions are modelled with **two independent layers**:
1. **Administrative role** — managing the project as such (settings, members, workflow, webhooks, deletion).
2. **Specialization** — a functional clearance that defines which task statuses a member can work with (who can become the assignee, who can move a task across the board). One member can have several specializations at once (e.g. Backend Dev + DevOps).

### 3.0 System administrator (Superadmin)

`User.is_superadmin` is a platform-wide level, independent of the roles in `Membership` and `ProjectMember`. A superadmin can fix anything in any organization and any project without being a member of it:

- passes every administrative role and specialization check;
- sees all organizations;
- can add a member directly (without an invitation), change any role, transfer ownership and change a `slug`;
- gets no `Membership` record: is not shown in the member list and is not considered an owner.

Data integrity is preserved for a superadmin too: an organization always has exactly one Owner, so the owner changes only through an ownership transfer.

The flag cannot be set through the API, only directly in the database or with a CLI command.

For a superadmin to really be able to fix everything, dedicated admin endpoints are mandatory (see 5.14).

### 3.1 Organization level

| Role | Permissions |
|---|---|
| Owner | Full access, the only owner, cannot be removed or demoted until ownership is transferred |
| Admin | Managing members, creating and deleting projects, **deleting the organization** (only if it has no projects) |
| Member | Access to the projects they were explicitly added to |

### 3.2 Project administrative role

| Role | Permissions |
|---|---|
| Project Manager | Full project management: settings, members, statuses/workflow, webhooks, releases (creation), **deleting the project** (only if it has no tasks) |
| Contributor | CRUD of tasks and comments within their specialization |
| Viewer | Read only |

**Inheritance rule:** the organization Owner and Admins automatically have Project Manager permissions in all projects of the organization, even if they were not explicitly added to ProjectMember. An organization Member must be explicitly added to a project.

### 3.3 Specializations (functional roles)

| Specialization | Typical area of responsibility |
|---|---|
| Product Owner | Backlog prioritization, Epic/Feature, final acceptance |
| Business Analyst | Analysis and refinement of requirements ("Analysis" status) |
| Frontend Developer | Development ("In Development" statuses for tasks with a frontend scope) |
| Backend Developer | Development ("In Development" statuses for tasks with a backend scope) |
| Tech Lead | Technical control: code review (approve/reject), assigning and reassigning tasks between Frontend/Backend developers |
| QA | Testing ("In Testing" status) |
| Tech Writer | Documentation ("Documentation" status, available only if the task is included in a release) |
| Release Manager | Forming releases, selecting tasks for a release, moving a release to the "Released" status |
| DevOps | CI/CD setup, deployment-related tasks (by agreement, it may stay untied to a specific status and serve only as a tag for filtering) |

A member's specialization is stored in a separate `ProjectMemberSpecialization` table (many-to-many: member ↔ specialization) and is not mixed with the administrative role.

**Special Tech Lead permissions:**
- The transition out of the "Ready for Code Review" status (approve → Ready for Release / reject → In Development) in the workflow of tasks with a technical `task_kind` (task/improvement/new_feature/bug/bugfix) is available only to the Tech Lead (along with the Project Manager as an administrative override); see section 5.6 for the detailed cycle
- When assigning an assignee for statuses reserved for Frontend/Backend Developers, a Tech Lead can assign or reassign **any** member with either of these two specializations. That is, for a Tech Lead the "assign" action is not limited by the assigner's own specialization (normally the specialization of the assignee is checked, not that of the person assigning; here the Tech Lead specifically gets the right to change the assignee, bypassing "self-assignment")
- A Tech Lead does not get a full administrative override like a Project Manager does: they cannot change project settings, members or the workflow as a whole; only specific technical transitions and reassignments within development statuses

**How this restricts work with tasks** (implemented through the Workflow, see sections 4.6 and 5.4):
- Only a member whose specialization matches the `responsible_specialization` of the task's current status can be assigned to it
- Only a member whose specialization is in the `allowed_specializations` list of a transition can move the task to the next status
- The Project Manager administrative role can perform any transition regardless of specialization (administrative override, e.g. for manual correction)

---

## 4. Data model (main entities)

```
User
 - id, email, hashed_password
 - first_name, last_name (nullable)
 - full_name — NOT stored in the database; a computed property
   ("first_name + ' ' + last_name", empty if both are empty)
 - phone_number (nullable)
 - date_of_birth (nullable)
 - is_active
 - is_superadmin (bool, default false) — global system
   administrator of the whole platform. NOT to be confused with
   Membership.role="admin" (the admin of a specific organization):
   these are different, independent concepts
 - is_employee (bool, default false) — internal employee vs external
   guest. A guest usually has no Membership; an employee usually has
   at least one. This is not a strict database constraint, just an
   informational attribute
 - position_id (nullable, FK → Position)
 - created_at, updated_at
 - is_deleted, deleted_at (soft delete, the same pattern as Task/Comment)

Position (job title directory — purely HR information, does not affect
          project permissions; not to be confused with specializations)
 - id, name, created_at

Organization
 - id, name, slug, created_at, updated_at
   # there is no separate owner_id: the owner is the Membership with
   # role=owner, and an organization always has exactly one

Membership (User ↔ Organization, many-to-many — one user can belong
            to several organizations with different roles)
 - id, user_id, org_id, role (owner/admin/member), created_at

Invitation
 - id, org_id, email, role (admin/member), token_hash, invited_by,
   expires_at, accepted_at, created_at
   # the token itself is not stored: it is returned once when the
   # invitation is created, the database holds only its hash (SHA-256)

Project
 - id, org_id, name, key (short code, e.g. "PROJ"), description,
   status (active/closed/archived), closed_at, archived_at,
   created_by, created_at

ProjectMember (User ↔ Project)
 - id, user_id, project_id, admin_role (manager/contributor/viewer)

ProjectMemberSpecialization (ProjectMember ↔ Specialization, many-to-many)
 - id, project_member_id,
   specialization (product_owner/business_analyst/frontend_dev/
                   backend_dev/qa/tech_writer/release_manager/devops)

Label
 - id, project_id, name, color

--- Task hierarchy ---

Epic (Feature)
 - id, project_id, name, description, status (open/closed),
   product_owner_id, created_by, created_at

Task  # combines the "User Story" and "Task" levels
 - id, project_id, epic_id (nullable),
   parent_task_id (nullable — filled in if this is a subtask),
   type (story/task),
   task_kind (nullable; only for type=task:
              improvement/new_feature/bug/bugfix),
   status_id (FK → WorkflowStatus),
   status_changed_at (when the last status transition happened;
                       needed for auto-closing from "Ready" after 7 days),
   is_rework (bool, default false — the "Rework" marker,
              set on return from testing/code review),
   paused_from_status_id (nullable, FK → WorkflowStatus — keeps the
                           status at the moment of pausing,
                           so that it can be restored),
   title, description, priority (low/medium/high/urgent),
   estimation_points (nullable, numeric — story points),
   acceptance_criteria (nullable, text — required for type=story
                         before moving to Ready for Dev),
   assignee_id, reporter_id, release_id (nullable, FK → Release),
   due_date, is_deleted, deleted_at,
   search_vector (tsvector, for full-text search),
   created_at, updated_at

# Constraints (validated in the service layer, not in the database):
#  - if parent_task_id is filled in → this is a subtask:
#      * a subtask cannot have its own subtasks (depth = 1)
#      * no more than 20 subtasks per parent task
#  - task_kind is required if type=task; must be NULL if type=story
#  - WIP limit: when self-pulling a task into "In Development", a
#    developer/DevOps cannot have more than 2 tasks at once in a status
#    of the in_development category; on explicit assignment by a
#    Project Manager/Tech Lead the limit is not checked

TaskLink (links between tasks — resolves/blocks/relates_to/duplicates)
 - id, from_task_id, to_task_id, link_type
   (resolves/blocks/relates_to/duplicates), created_at
# Usage example: a Bugfix task is linked to a Bug through
# TaskLink(from=bugfix_task, to=bug_task, link_type=resolves).
# When the Bugfix task moves to a final status, the system may
# automatically suggest moving the linked Bug to "Ready for Testing".

BugReport (raw report, lives separately from Task until triage)
 - id, project_id, title, description, severity (low/medium/high/critical),
   environment, steps_to_reproduce, reporter_id,
   status (new/triaged/rejected/converted),
   converted_task_id (nullable, FK → Task, filled in after conversion),
   created_at, updated_at
# Triage (conversion into Task(type=task, task_kind=bug) or rejection)
# is available to the project roles: QA, Business Analyst, Project Manager.

TaskLabel (Task ↔ Label, many-to-many)

Comment
 - id, task_id, author_id, body, is_deleted, created_at, updated_at

Attachment
 - id, task_id, uploaded_by, file_url, file_name, size, created_at

ActivityLog (audit of changes)
 - id, task_id, user_id, action, field, old_value, new_value, created_at

--- Workflow (statuses and transitions) ---

WorkflowStatus
 - id, project_id, applies_to_task_type (story/task/bug/bugfix/subtask),
   # task is also the shared workflow for task_kind=improvement/new_feature
   name, category (todo/in_progress/done), order,
   is_initial, is_final,
   responsible_specialization (nullable — who can be the assignee
                                while the task is in this status; NULL = anyone)

StatusTransition
 - id, from_status_id, to_status_id,
   allowed_specializations (list, empty = Project Manager only),
   requires_admin_override (bool — e.g. for reopening a closed task)

GlobalTransition (exception to the linear workflow — "Cancelled"/"Paused")
 - id, project_id, target_status (cancelled/paused),
   applicable_task_types (list: story/task/bug/bugfix/subtask),
   allowed_roles (product_owner, project_manager — available from
                  ANY active status, not described by from→to pairs
                  like a regular StatusTransition)
# "Paused" keeps the original status in Task.paused_from_status_id,
# returning from pause restores it. "Cancelled" is a final status
# with no way out (except manual reopening by an administrator,
# see requires_admin_override).

--- Releases ---

Release
 - id, project_id, name, version, status (planned/in_progress/released),
   release_manager_id, planned_date, released_at, created_at
# A task gets into a release not through a separate M2M table but
# directly through Task.release_id: the Release Manager fills in this
# field when moving the task "Ready for Release" → "In Release" (see 5.6).

--- Webhooks ---

Webhook
 - id, project_id, url, secret, events (list), is_active, created_at

WebhookDelivery (delivery log for debugging/retries)
 - id, webhook_id, event_type, payload, status_code,
   attempt_count, delivered_at, created_at
```

---

## 5. Functional requirements

### 5.1 Authentication and users
- Registration (email + password), email confirmation is optional (a stub/log instead of actually sending mail)
- Login → access + refresh tokens
- Token refresh
- Logout (invalidation of the refresh token via a Redis blacklist)
- Reading and updating the current user's profile

**Response codes of the auth endpoints**

| Endpoint | Success | Errors |
|---|---|---|
| `POST /auth/register` | 201 + `UserRead` | 409 — email already taken; 422 — invalid data |
| `POST /auth/login` | 200 + `TokenPair` | 401 — wrong email/password or inactive user (without saying which); 422 |
| `POST /auth/refresh` | 200 + new `TokenPair` | 401 — refresh token is invalid, expired, already used, is an access token, or the user is not found/inactive; 422 |
| `POST /auth/logout` | 204 (no body) | 401 — access token in the header is missing/invalid/expired; 400 — refresh token in the body is invalid, expired or of the wrong type; 403 — refresh token belongs to another user; 422 |
| `GET /users/me` | 200 + `UserRead` | 401 — access token is missing/invalid/expired, it is a refresh token, or the user is inactive |
| `PATCH /users/me` | 200 + updated `UserRead` | 401 — access token is missing/invalid/expired; 422 — invalid data (e.g. empty name, phone too long, wrong date) |

**Rules**
- **401** — a problem with the token the client authenticates with (the access token, and for `/refresh` the refresh token itself). The client must refresh the token or log in again.
- **400** — an error in the request data (the refresh token in the body of `logout`), while authentication succeeded.
- **403** — the user is authenticated, but the action on someone else's resource is forbidden.
- Rotation: after a successful `/refresh` the old refresh token is invalid (Redis blacklist by `jti` until natural expiry).
- `logout` is idempotent: a repeated call with the same token also returns 204.
- `logout` requires a live access token: if it has expired, the client first calls `/refresh`, then `logout` with the fresh pair.
- `PATCH /users/me` is a partial update: fields absent from the body do not change, an explicit `null` clears a field, fields outside the schema (`email`, `is_employee`, `is_active` etc.) are ignored. Only `first_name`, `last_name`, `phone_number`, `date_of_birth` are updated.

### 5.2 Organizations
- Creating an organization (the creator automatically becomes the Owner)
- Inviting a member by email with a role (generation of an invitation token)
- Accepting an invitation
- Member list, role change, member removal
- The Owner cannot be removed or demoted until ownership is transferred to someone else
- An Admin manages members and other Admins; only the Owner is protected. After an ownership transfer the previous Owner becomes an Admin
- A member (except the Owner) can leave the organization on their own
- An invitation is valid for 7 days; a repeated invitation to the same email replaces the previous one; email comparison is case-insensitive

**Endpoints and response codes** (prefix `/api/v1`)

401 and 422 are possible everywhere. For `/organizations/{id}...`: 404 — no such organization, 403 — no access. "Admin+" means Admin, Owner or superadmin.

| Endpoint | Who | Success | Specific errors |
|---|---|---|---|
| `POST /organizations` | anyone | 201 | 409 — slug taken |
| `GET /organizations` | anyone (a superadmin sees all) | 200 | |
| `GET /organizations/{id}` | Member+ | 200 | |
| `PATCH /organizations/{id}` | Admin+ (`slug` — superadmin only) | 200 | 403 — a non-superadmin changes the slug; 409 — slug taken |
| `DELETE /organizations/{id}` | Admin+ | 204 | 409 — has projects |
| `GET /organizations/{id}/members` | Member+ | 200 | |
| `POST /organizations/{id}/members` | superadmin | 201 | 400 — user not found; 409 — already a member |
| `PATCH /organizations/{id}/members/{user_id}` | Admin+ | 200 | 404 — not a member; 409 — it is the Owner |
| `DELETE /organizations/{id}/members/{user_id}` | Admin+ or the member themselves | 204 | 404 — not a member; 409 — it is the Owner |
| `POST /organizations/{id}/transfer-ownership` | Owner or superadmin | 200 | 400 — the recipient is not a member |
| `POST /organizations/{id}/invitations` | Admin+ | 201 | 409 — already a member |
| `GET /organizations/{id}/invitations` | Admin+ | 200 | |
| `DELETE /organizations/{id}/invitations/{invitation_id}` | Admin+ | 204 | 404; 409 — already accepted |
| `POST /invitations/accept` | anyone | 200 | 400 — token is wrong, expired or used; 403 — someone else's email; 409 — already a member |

### 5.3 Projects
- Project CRUD (only the organization Owner/Admin or the project's Project Manager)
- Adding and removing project members, changing the administrative role and specializations
- Workflow configuration: statuses, transitions between them, `responsible_specialization` and `allowed_specializations` for each transition, separately for each task type (story/task/bug/bugfix/subtask)
- **Project deletion**: available only to the project's Project Manager, and only if the project has no tasks at all (including subtasks, regardless of deletion status: soft-deleted ones count too unless explicitly decided otherwise; checked before deletion)
- **Project closing**: moves the project to the `closed` status and records `closed_at`
- **Auto-archiving**: a background job (cron via ARQ) checks projects in the `closed` status; if 30 days have passed since `closed_at`, the project moves to the `archived` status, and all related tasks, epics and bug reports are archived with it (they get `archived_at`)

### 5.4 Tasks and hierarchy
- Hierarchy: Epic (Feature) → Task (type: story or task) → Subtask
  - Epic is the top-level grouping, tied to a Product Owner
  - A Task with `type=story` is a user story
  - A Task with `type=task` additionally requires `task_kind`: improvement / new_feature / bug / bugfix
  - A Subtask is a task with `parent_task_id` filled in; it cannot have its own subtasks; at most 20 subtasks per parent (checked in the service layer before creation)
- Task CRUD, linking to an Epic (optional)
- Status change only through allowed workflow transitions (see 5.6), with a check of the initiator's specialization
- Assignment only of a member with a suitable specialization for the task's current status
- Setting priority, due date and labels
- Links between tasks (`TaskLink`): resolves / blocks / relates_to / duplicates
- Task soft delete and restore
- Task list with filters: by status, type, task_kind, assignee, priority, labels, epic, release, dates
- Full-text search over title and description (Postgres `tsvector` + GIN index)
- Cursor-based pagination (by `created_at` + `id`)

### 5.5 Bug reports
- Any project member can create a BugReport (description, severity, environment, steps to reproduce)
- Triage: QA / Business Analyst / Project Manager can either reject it (`rejected`) or convert it into `Task(type=task, task_kind=bug)`. On conversion a task is created, `BugReport.converted_task_id` is filled in, and the severity/environment fields are copied into the task description
- Closing a bug: through a separate task with `task_kind=bugfix`, linked to the bug via `TaskLink(link_type=resolves)`. Moving the Bugfix task to a final status is the trigger for changing the status of the linked Bug (implemented either as an explicit user action or as an automatic suggestion via ActivityLog/notification; to be decided at implementation)

### 5.6 Workflow (state machine)
- For each task type (story/task/bug/bugfix/subtask) a project has its own set of statuses and transitions
- Each transition (`StatusTransition`) describes: from which status, to which, and which specializations can perform it
- Each status (`WorkflowStatus`) may set `responsible_specialization`, a restriction on who can be the task's assignee while it is in this status
- Validation on status change: (1) the transition exists in the workflow for this task type, (2) the initiator has the required specialization or is the project's Project Manager (administrative override)
- Validation on assignment: the assignee's specialization matches the `responsible_specialization` of the task's current status (if set)
- Separately from the linear workflow, `GlobalTransition` for "Cancelled"/"Paused": available from any active status only to the Product Owner and Project Manager
- Default workflow templates are created automatically when a project is created (see section 8) and are then edited by the Project Manager

Tasks with `task_kind=improvement` and `task_kind=new_feature` use the same workflow (`applies_to_task_type=task`).

**Default lifecycle for `type=task`:**

```
Backlog
  created by the Project Manager or Product Owner
  → described by the Business Analyst (within the same status, without
     an explicit transition — see the assumption below)

Backlog → Ready for Dev
  performed by: Business Analyst / Project Manager / Product Owner

Ready for Dev → In Development
  self-pull: Frontend Dev / Backend Dev / DevOps
  restriction: no more than 2 tasks at once in a status of the
  in_development category per assignee — applies ONLY to
  self-pull; a Project Manager/Tech Lead may assign above the limit
  as an exception

In Development → Ready for Testing
  performed by: the assignee (Frontend Dev / Backend Dev / DevOps)

Ready for Testing → In Testing
  self-pull: QA

In Testing → [test failed] → In Development
  performed by: QA
  automatically: the assignee does not change (same developer),
  is_rework = true, the cycle starts again from "In Development → Ready for Testing"

In Testing → [success] → Ready for Code Review
  performed by: QA

Ready for Code Review → In Development
  performed by: Tech Lead (rejection)
  automatically: the assignee does not change, is_rework = true,
  the Tech Lead must leave a Comment with the reason for rejection,
  the cycle starts again

Ready for Code Review → Ready for Release
  performed by: Tech Lead (approval)

Ready for Release → In Release
  performed by: Release Manager
  automatically: the Release Manager specifies release_id —
  Task.release_id is filled in

In Release → Documentation
  self-pull: Tech Writer

Documentation → Ready
  performed by: Tech Writer

Ready → Done
  performed by: Product Owner / Project Manager
  OR automatically 7 days after entering the Ready status
  (a background cron job similar to project auto-archiving,
  compares Task.status_changed_at)

From any active status → Cancelled / Paused
  performed by: Product Owner / Project Manager (GlobalTransition)
  Paused keeps the original status in paused_from_status_id for return
```

**Reassignment** (changing the assignee without going through a failed test or review) is a separate permission, available only to the Project Manager and Tech Lead, at any time, regardless of the current status.

**Full change history**: every status transition, assignee change, setting of `is_rework`, GlobalTransition action and comment left on rejection is written to `ActivityLog` (see 5.9). This is a mandatory requirement for this cycle: without a full log it would be impossible to trace how many times a task went back for rework and why.

**Assumptions (verify if something is wrong):**
- The Business Analyst describing a task does not change its status: it is just editing within "Backlog"; the status changes by a separate explicit transition when the BA considers the task ready for development
- The "Backlog → Ready for Dev" transition is allowed to the Business Analyst as well as the PM/PO, otherwise a task may get stuck in Backlog if the BA has finished the description and the PM/PO did not notice
- For `type=story`, `bug`, `bugfix`, `subtask` the same detailed cycle is not yet described: Story and Subtask probably have a simpler cycle (without code review/release), while Bug/Bugfix should partially reuse this workflow. To be discussed separately when we get to them

### 5.7 Definition of Ready

A task cannot be considered properly prepared and cannot pass the "Backlog → Ready for Dev" transition until the required set of attributes is filled in. The check is implemented as a **validation gate** on exactly this transition (a separate service-layer method called before `StatusTransition`, not scattered across the code).

**Required attributes for any task type:**
- `title` — not empty, not shorter than a few characters (protection against placeholders like "fix")
- `description` — not empty (filled in by the Business Analyst)
- `type` — story or task
- `priority` — set explicitly (there is no "medium by default", so that priority is not skipped without thought)
- `estimation_points` — the task must be estimated, otherwise it cannot be planned

**Additionally for `type=story`:**
- `acceptance_criteria` — not empty; without acceptance criteria it is unclear when a story is considered done

**Additionally for `type=task`:**
- `task_kind` — required (improvement/new_feature/bug/bugfix)
- if `task_kind=bug`, the task must be created by converting a `BugReport` (see 5.5), not created manually, so that severity/environment/steps_to_reproduce are not lost
- if `task_kind=bugfix`, a `TaskLink(link_type=resolves)` to the corresponding Bug is required

**Additionally for a Subtask:**
- `parent_task_id` is required, `estimation_points` is not (a subtask is usually too small to require a formal estimate)

**Deliberately NOT part of the DoR:**
- `assignee_id` — the task must be available for self-pull in "Ready for Dev", so there is no assignee yet when it enters this status
- `epic_id` — desirable but not required; standalone tasks outside epics are allowed (e.g. technical debt)
- `due_date` — not always applicable

**Error on attempting the transition without meeting the DoR** is a standard `422` with a list of missing fields (not a generic "400 Bad Request"), so that the frontend can show the user a specific checklist.

### 5.8 Releases
- Release CRUD is available only to the Release Manager specialization (or the project's Project Manager)
- A task gets into a release not by a separate action but as part of the transition "Ready for Code Review → Ready for Release → In Release" (see 5.6): the Release Manager picks up the task from "Ready for Release" and, performing the transition to "In Release", specifies `release_id`, which is set in `Task.release_id`
- Moving a release to the `released` status records `released_at`, after which the related tasks become available for moving to the "Documentation" status (Tech Writer)
- List of release tasks, export of release notes (optional: markdown can be generated from task titles and descriptions)

### 5.9 Comments and attachments
- CRUD of task comments
- Comment soft delete
- Uploading attachments to a task (files are stored locally on disk/volume, only metadata in the database)

### 5.10 Activity log
- Automatic recording of task changes (status, assignee, priority etc.)
- Endpoint for reading a task's history

### 5.11 Webhooks
- CRUD of project-level webhooks (Project Manager)
- Event subscription: `task.created`, `task.updated`, `task.status_changed`, `task.deleted`, `comment.created`
- When an event occurs, a job is put into the queue (Redis + ARQ)
- A worker sends a POST request to the given URL with a payload signature (HMAC with `secret`)
- Retry with exponential backoff (e.g. 3 attempts: 10s / 60s / 300s)
- Every attempt is logged in `WebhookDelivery`

### 5.12 Analytics and metrics

The data source for all metrics is `ActivityLog` (transition history) and aggregates over `Task`. A separate `analytics` module with its own repositories (heavy aggregating queries are kept apart from regular CRUD repositories).

**Team metrics (per project / period / release):**

| Metric | How it is calculated |
|---|---|
| Throughput | Number of tasks completed (Done) in the period |
| Velocity | Sum of `estimation_points` of tasks completed in the period (sprint/week) |
| Lead time | Average time from `created_at` to entering Done |
| Cycle time | Average time from the first entry into In Development to Done |
| Time in status | Average time tasks spend in each status; shows bottlenecks (e.g. long waits in Ready for Code Review) |
| Rework rate | Share of tasks with `is_rework=true` set at least once, out of all completed in the period |
| Bug ratio | Number of `task_kind=bug` tasks relative to the total number of completed tasks in the period |
| Cumulative flow | End-of-day snapshot of the number of tasks in each status over the period (for a CFD chart) |
| Release lead time | Average time from creation of an Epic/Task to the actual release (`Release.released_at`) |
| On-time rate | Share of tasks completed before `due_date` out of all tasks with a `due_date` |

**Individual metrics (per member / specialization):**

| Metric | How it is calculated |
|---|---|
| Personal throughput | Number of tasks completed by a specific assignee in the period |
| Personal cycle time | Average time from starting work (`In Development`) to `Ready for Testing`: development time specifically, not the whole cycle |
| Rework rate per developer | Share of their tasks returned from testing/code review; an indirect indicator of code quality |
| Average code review time (Tech Lead) | Average time from a task entering "Ready for Code Review" to the next transition; shows whether the Tech Lead is a bottleneck |
| Tasks tested (QA) | Number of tasks that went through QA in the period, pass and fail separately |
| Load (WIP) | Current number of active tasks per assignee, to check over/underload against the WIP limit |
| Comments/activity | Number of comments left in the period; an indirect measure of engagement, not of performance by itself |

**Analytical slices (groupings) applicable to any metric above:**
- by project, epic, release
- by period (week/month/custom date range)
- by specialization (aggregate over all Backend Devs, all QA etc.)
- by task type / task_kind
- by priority

**Technical notes:**
- Heavy aggregates (time-in-status, cycle time) are calculated with Postgres window functions (`LAG`/`LEAD` over `ActivityLog` sorted by `task_id, created_at`), a good occasion to show non-trivial SQL in a portfolio
- For frequently requested slices (e.g. a project dashboard) consider a materialized view with a periodic `REFRESH` by a cron job instead of calculating on the fly on each request
- Endpoints: `GET /projects/{id}/analytics/team`, `GET /projects/{id}/analytics/members/{user_id}`, with common query parameters `date_from`, `date_to`, `group_by`

### 5.13 RBAC (cross-cutting requirement)
- A single permission check mechanism via FastAPI dependencies, separately for the two layers:
  - `require_admin_role(...)` — check of the administrative role (Project Manager/Contributor/Viewer)
  - `require_specialization(...)` — check of the specialization against the task's current status (for assign and transition)
- Administrative role permissions are stored declaratively (`admin_role → [permissions]`)
- Specialization rules are stored in data (`WorkflowStatus`, `StatusTransition`), not hardcoded, which lets the Project Manager configure the workflow without code changes
- Mandatory test coverage: for each administrative role, what is allowed and forbidden (403); separately, a "specialization × status × allowed action" matrix for several end-to-end scenarios (a BA cannot take a task into development, a developer cannot close a task in testing etc.)

### 5.14 Platform administration (superadmin only)

Mandatory requirement: everything that cannot be fixed through the organization and project endpoints must be fixable by a superadmin through `/api/v1/admin/...`, without direct database access.

| Endpoint | Purpose | Success | Specific errors |
|---|---|---|---|
| `GET /admin/users` | User list, including inactive and deleted ones | 200 | |
| `GET /admin/users/{user_id}` | User card | 200 | 404 |
| `PATCH /admin/users/{user_id}` | Change profile, `email`, `is_active`, `is_employee` | 200 | 404; 409 — email taken or an attempt to deactivate oneself |
| `DELETE /admin/users/{user_id}` | User soft delete | 204 | 404; 409 — an attempt to delete oneself |
| `POST /admin/users/{user_id}/restore` | Restore a deleted user | 200 | 404 |

401, 403 (not a superadmin) and 422 are possible everywhere.

- A deleted (`is_deleted`) user cannot log in, refresh tokens or use previously issued access tokens.
- `is_superadmin` is not changed through these endpoints.
- The list is extended as new entities appear: for each one, the design stage decides what a superadmin must be able to fix.

---

## 6. Non-functional requirements

- All endpoints are asynchronous (`async def`), asynchronous SQLAlchemy engine
- Migrations only through Alembic, no `create_all` in production
- Configuration via `.env` + Pydantic Settings, no hardcoded secrets
- Rate limiting on public endpoints (e.g. login) via middleware or slowapi
- Structured (JSON) logs via structlog
- Error handling: a single error response format (`{"detail": ..., "code": ...}`)
- Test coverage of at least 70% of business logic (services/permissions)
- OpenAPI documentation with all schemas and examples (Swagger out of the box)

---

## 7. Project architecture (directory structure)

```
app/
 ├── api/
 │    └── v1/
 │         ├── auth.py
 │         ├── organizations.py
 │         ├── projects.py
 │         ├── epics.py
 │         ├── tasks.py
 │         ├── bug_reports.py
 │         ├── workflow.py        # statuses, transitions
 │         ├── releases.py
 │         ├── analytics.py
 │         ├── comments.py
 │         └── webhooks.py
 ├── services/          # business logic
 ├── repositories/       # data access (SQLAlchemy queries)
 ├── models/              # SQLAlchemy models
 ├── schemas/             # Pydantic schemas (request/response)
 ├── core/
 │    ├── config.py
 │    ├── security.py
 │    └── permissions.py
 ├── workers/              # ARQ tasks (webhooks, notifications)
 ├── db/
 │    ├── session.py
 │    └── migrations/      # Alembic
 └── tests/
      ├── unit/
      └── integration/
docker-compose.yml
Dockerfile
alembic.ini
.env.example
README.md
```

---

## 8. Development stages

1. **Project skeleton** — Docker Compose (FastAPI + Postgres + Redis), basic configuration, health-check endpoint
2. **Auth** — registration, login, JWT, refresh, tests
3. **Organizations + Membership** — CRUD, invitations, tests
4. **Projects + ProjectMember (admin role)** — CRUD, basic RBAC layer (without specializations yet)
5. **Permissions layer (administrative)** — extract into a separate reusable module, cover all role combinations with tests
6. **Epic + Task (basic CRUD, without workflow)** — Epic → Task → Subtask hierarchy, 20-subtask limit, `type`/`task_kind`, `estimation_points`, `acceptance_criteria`
7. **Workflow engine** — `WorkflowStatus`, `StatusTransition`, default templates for each task type, transition validation, **Definition of Ready gate** on the Backlog → Ready for Dev transition (see 5.7)
8. **ProjectMemberSpecialization + specialization permissions** — binding specializations to statuses/transitions, cover the "specialization × status" matrix with tests
9. **Full lifecycle of `type=task`** (see 5.6) — all transitions, `is_rework`, WIP limit (2 tasks on self-pull), reassignment (PM/Tech Lead), `GlobalTransition` for Cancelled/Paused, cron job for auto-closing Ready → Done after 7 days
10. **Labels + Comments + Attachments** — CRUD, filters
11. **TaskLink** — links between tasks (resolves/blocks/relates_to/duplicates)
12. **BugReport** — creation, triage, conversion into Task(task_kind=bug)
13. **Releases** — CRUD, setting `release_id` via the "Ready for Release → In Release" transition
14. **Full-text search** over tasks
15. **ActivityLog** — automatic audit of changes (including transitions, is_rework, GlobalTransition, Tech Lead comments on rejection)
16. **Soft delete + restore** (tasks, comments)
17. **Deletion/closing/auto-archiving of projects and organizations** — checks before deletion (empty project/empty organization), auto-archiving cron job after 30 days
18. **Webhooks + ARQ worker** — event queue, retry, HMAC signature, delivery log
19. **Analytics** — aggregating queries over `ActivityLog` (time-in-status, cycle time, lead time via window functions), endpoints for team and individual metrics, a materialized view with cron refresh if needed
20. **Rate limiting, structured logs, unified error format**
21. **Seed script** with demo data (important: with a configured workflow, specializations and transition history, otherwise analytics on demo data will be empty)
22. **CI (GitHub Actions)** — lint (ruff), tests
23. **README** — architecture description, ER diagram, run instructions, request examples, a separate diagram of workflow transitions
24. **Platform administration** — admin endpoints for superadmin (see 5.14), 403 tests for everyone else; mandatory before v1.0.0

---

## 9. Definition of Done

- The project starts with a single `docker compose up` command
- All migrations are applied automatically (or by a separate command documented in the README)
- There is a seed script for filling in demo data
- All endpoints are documented in Swagger
- Tests pass in CI on push
- The README contains an ER diagram of the data model and a short description of architectural decisions (why the layers are split this way, how RBAC works, how webhooks work)

---

## 10. Open questions (to be resolved during development)

- Is real sending of invitation emails needed (SMTP/service), or is logging the token to the console enough
- Attachment storage: local volume vs S3-compatible storage (MinIO for local development is also a nice portfolio item)
- Is WebSocket/GraphQL Subscriptions needed for live board updates (can be moved to v2)
- **Assumption (verify):** closing a Bugfix task does not automatically move the linked Bug to the next status "out of the box": it is either a manual user action or a separate event/notification ("Bugfix closed — move the linked Bug"). Full automation (auto-transition of the Bug when the Bugfix is closed) adds hidden logic to the state machine and should be introduced deliberately, not by default
- **Assumption (verify):** the DevOps specialization is not rigidly tied to any workflow status by default (used rather as a tag for filtering infrastructure/CI/CD tasks); if binding to specific statuses is needed, the corresponding status must be explicitly added to the workflow (e.g. "Deploy")
- Should a Project Manager be able to create their own specializations (an extensible enum/directory), or is a fixed list of 8 roles enough for the first version
