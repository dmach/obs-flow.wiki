This is a working document with the list of features to be developed.

## Links
- https://github.com/dmach/obs-flow/blob/feat/adr-git/specs/adr/ADR-0013-native-git-interface.md
- https://github.com/dmach/obs-flow/blob/specs/REDESIGN.md

## Priorities
- run locally, unit tests
- run in a self-contained container (avoid using any external services)
- provide tools to populate container with any user-defined data (ideally use `flow` cli to do that)
  goal: stakeholders need a way of testing new containers with their well-known data
- add any external integrations, integration tests

## Workflows

### Highlights from stakeholder requirements
- single interface for everything (unified API, CLI and WebUI), no lookups in external systems (buildresults etc.)
- osc-like user experience, one command -> one action (avoid chaining sequence of commands to do something unless it really makes sense)
- modern WebUI, ideally similar to GitHub (familiar look&feel, similar user experience; don't reinvent a wheel unless justified)

### Change a package directly
- osc compatibility
  - [ ] `osc checkout`
  - [ ] `osc commit`
- proposed commands
  - [ ] `flow clone <project>/<package>` - clone the git repo, switch to the right branch
  - [ ] edit sources
  - [ ] `git commit`
  - [ ] `git push`
- additional use cases
  - [ ] clone from the devel project vs directly

### Branch a package
- osc compatibility
  - [ ] have an alternative to `osc co`
  - [ ] have an alternative to `osc bco`
- proposed command(s)
  - [ ] `flow branch <project>/<package>` - branch the repo
- additional use cases
  - [ ] error out if the target exists
  - [ ] overwrite the target if `--force` was specified
  - [ ] branch into selected org
  - [ ] branch into selected project in the org
  - [ ] branch into selected package in the org+repo
  - [ ] distinguish between a branch that should be used only for submitting a PR (use a workspace?) vs a project that will stay there for a long time

### Track branches
- problem statement
  - `git branch` creates a branch that is not known to the service and doesn't map to any project or package
- proposal
  - any time we create a branch, we need to find the branch point and store project/package information somewhere under .git
  - any time we push such branch, we need to push the project/package information to the server
  - any time we clone the repo or project/package mapping is missing, get it from server

### Create a pull request
- osc compatibility
  - [ ] have an alternative to `osc sr` and `osc mr`
- proposed command(s)
  - [ ] `flow pr create`
- additional use cases
  - [ ] create a PR to the parent project or package without providing target project/package
  - [ ] create a PR to target project/package from the current checkout
  - [ ] create a PR remotely from a source project/package to default target project/package
  - [ ] create a PR remotely from a source project/package to the specified target project/package

### Review a pull request
- osc compatibility
  - [ ] have an alternative to `osc review show [--interactive]`
- proposed command(s)
  - [ ] `flow pr review get`
  - [ ] `flow pr review interactive`
- additional use cases
  - [ ] display details about the review
  - [ ] if `--reviewer` is not specified, assume the `role:maintainer` - user must be part of it, otherwise error out
  - [ ] we're reviewing a revision of a pull request
  - [ ] when reviewing, the review gets temporarily assigned (locked) to the actor

---

## Runtime & data foundation

- [.] Container runtime & deployment
  - [ ] Containerfile producing one runnable image (server + CLI usable inside)
  - [ ] Entrypoint: apply migrations, load fixtures, start server — zero manual steps
  - [ ] Settings for native Git (repo root path, hook dir) replacing GITEA_URL/GITEA_TOKEN
- [x] Persistence layer
  - [x] Django models + migrations
  - [x] reset-db target (wipe, regenerate migrations, reload fixtures)
- [x] Fixture format & loader
  - [x] opensuse_data.json covering users, groups, tokens, projects, packages, git mappings, PRs, revisions, reviews, review configs, scopes, staging batches
  - [ ] Extend fixtures for the native forge: orgs, repos, branches, workspace refs
- [.] OBS-like import path
  - [x] Static fixture path (offline, no live OBS)
  - [ ] sync_gitea live import - drop
  - [ ] Tool to import existing project and packages from OBS/Gitea
  - [ ] Extend the tool to import PRs as well

## Git forge core

All new work under the native Git direction. Nothing exists yet; today every item is delegated to external Gitea.

- [ ] Git storage backend
  - [ ] Choose and ADR the Git library (pygit2 / dulwich / libgit2 / shelling out to git)
  - [ ] Bare-repo on-disk layout: org pools, repos, home orgs under ~
  - [ ] Object and ref access layer used by every higher layer
  - [ ] Repo auto-provisioning on first push / on mapping creation
- [ ] Repository entity model
  - [ ] Org entity: pool of projects, unique name, `~`-prefixed home org per user
  - [ ] Repo entity: owner org, name, visibility, default branch, `_project` metadata-repo flag
  - [ ] Branch semantics per REDESIGN.md: `obs/<project>` ↔ project, package branches ↔ package
  - [ ] Migration of existing GitMapping rows into org/repo/branch entities
- [ ] Git wire protocol
  - [ ] HTTP smart protocol endpoints (receive-pack / send-pack / info-refs)
  - [ ] Token auth middleware on Git endpoints (reuses auth token system)
  - [ ] SSH transport — implement or explicitly descope in the ADR
- [ ] Ref management
  - [ ] Ref read/write API: list, resolve, update, delete
  - [ ] Branch protection rules for `obs/` and `workspace/` namespaces
  - [ ] Frozen workspace branch namespace support (`workspace/<name>/<org>/<project>`)

## OBS domain mapping

- [.] Mapping rules (REDESIGN.md target design)
  - [x] Explicit GitMapping table (owner/repo/branch → project/package, XOR constraint) — current scheme
  - [ ] Derived `obs/` namespace rules: branch → project, repo → package
  - [ ] `_project` repo as the source of project metadata
  - [ ] `~` home orgs for user packages
  - [ ] Migration/compat story for existing explicit mappings
- [.] Project/package entity model
  - [x] First-class Project/Package models
  - [ ] Derive and reconcile from Git state instead of OBS import
- [ ] Discovery
  - [x] scmsync project/package import from OBS API
  - [ ] Deleted-package detection
  - [ ] Moved-package detection
  - [ ] Drift detection between repos/branches and mappings

## Auth primitives

- [x] Auth token system
  - [x] Token model, secure generation, fixture tokens, management view
- [x] Session / API-key plumbing
  - [x] Django sessions for web, Bearer tokens for API and client
- [ ] Permission model
  - [ ] Action × resource × principal framework
  - [ ] Org / repo / branch level ACLs: read, write, merge, admin
  - [ ] Enforcement points: API endpoints, WebUI actions, pre-receive hook

## Identity & CLI shell

- [x] User entity (custom user, fixture-loaded, preferences)
- [x] Group entity (Group + UserGroup)
- [x] CLI shell (Click, lazy command groups, token auth context)
- [.] API-level authorization enforcement
  - [x] Ad-hoc checks in review decision endpoints
  - [ ] Systematic enforcement layer built on the permission model
- [ ] CLI coverage gaps ("every block operable from both surfaces")
  - [ ] merge command (PR and staging batch)
  - [ ] PR list / create / show / diff commands
  - [ ] fingerprint query command
  - [ ] workspace commands (after the workspace layer lands)
  - [ ] forge commands: repo/org browse, clone URL output

## Hook framework & specific hooks

- [ ] Hook execution framework
  - [ ] Hook discovery, ordering, exit-code semantics
  - [ ] Hook context assembly: actor, ref changes, OBS mapping context
  - [ ] Hook logging and audit trail
- [ ] Pre-receive hook
  - [ ] ACL enforcement via the permission model
  - [ ] Branch protection for `obs/` and `workspace/` namespaces
  - [ ] Mapping integrity: branch ↔ project/package consistency checks
- [ ] Post-receive hook
  - [ ] Discovery triggers: new repos/branches update mappings
  - [ ] PR / workspace state refresh
  - [ ] Notifications and cache invalidation

## Workspaces

Entirely missing. REDESIGN.md provides the design.

- [ ] Workspace entity model
  - [ ] Named workspace, frozen source ref, lifecycle (open → frozen → merged/closed)
  - [ ] Multi-package scope: one named change spanning several projects
- [ ] Freeze semantics
  - [ ] Create frozen branch per affected project: `workspace/<name>/<org>/<project>`
  - [ ] Guarantee source pushes never mutate frozen refs
  - [ ] Immutability contract tests (the ds.md acceptance bar)
- [ ] Workspace API + CLI surface
  - [ ] create / freeze / list / show / merge lifecycle endpoints
  - [ ] CLI commands for the same lifecycle

## Pull requests

- [x] Pull request entity (states, text_id, draft flag, target project, latest revision)
  - [ ] Re-platform: native PRs over native refs, replacing Gitea sync (ADR-0013)
  - [ ] Link PRs to workspaces (PR content = frozen workspace snapshot)
- [.] PR immutability contract
  - [x] Revision snapshots + fingerprints (ADR-0008)
  - [ ] Bind open-PR content to the frozen workspace snapshot per REDESIGN.md
- [.] PR API + CLI surface
  - [x] API: sync, ready-for-review, convert-to-draft, merge, pr_review/* decisions
  - [ ] CLI: list, create, show, diff

## Revisions & fingerprints

- [x] Revision entity (immutable fingerprinted snapshots for PRs and staging batches, inter-revision diffs)
- [x] Fingerprint computation (sha256 over canonical JSON payloads)
- [.] Audit trail
  - [x] Revisions and decisions recorded with fingerprints
  - [ ] Query-by-fingerprint surface (API + CLI)

## Reviews

- [x] ReviewConfig schema and validation (configs, overrides, scopes, cycle validation)
- [x] Review entity (draft/pending/decided lifecycle, revision reference, dynamic roles)
- [x] Review creation from ReviewConfig (deterministic, no implicit side effects, decision inheritance)
- [x] Debouncing / is_draft (deferred creation, project-level debounce minutes, expiry command)
- [x] Path-scoped reviews with decision inheritance
- [x] Review dependency DAG (WAITING → PENDING, cycle validation, downstream unblocking)
- [.] Review API + CLI surface
  - [x] Full RPC API + CLI decision commands
  - [ ] Query-by-fingerprint

## Staging batches

- [x] Staging batch entity (batches, revisions, member PRs)
- [x] Batch assembly API + CLI (create/edit/add/remove/show)
- [x] Batch validation (conflict finding, merge validation, rebuild on member PR revision change)

## Merge service

- [.] Transactional merge
  - [x] execute_staging_merge, merge_batches, validate_staging_merge
  - [ ] prepare / lock / apply / cleanup transactionality
  - [ ] Native Git merge implementation replacing the Gitea API call
  - [ ] Cross-package atomic merge for one patchinfo across several packages
  - [ ] Merge failure recovery and rollback tests
- [.] Merge API + CLI surface
  - [x] API endpoints (pr/merge, staging/merge)
  - [ ] CLI merge command

## Advanced review & workspace semantics

- [ ] Multi-package workspaces spanning projects (blocked by the workspace layer)
- [ ] Patchinfo as part of a staging batch
  - [ ] patchinfo entity attached to a batch
  - [ ] Invalidation when member PR revisions change
- [.] Release-train grouping
  - [x] merge_batches grouping of several staging batches
  - [ ] Associate grouped batches with patchinfo entities
- [.] Power-user override of pending reviews
  - [x] ReviewConfigOverride model scaffolding
  - [ ] Override endpoint, audit logging, and ADR

## WebUI

- [.] Review queue and detail views
  - [ ] Dedicated review queue page (currently reviews render only as partials)
  - [ ] Review detail: decisions, scopes, dependency state
- [x] Staging batch views (list + detail with HTMX partials)
- [.] Workspace and PR views
  - [x] PR list / detail
  - [ ] Workspace views (after the workspace layer lands)
- [.] Filter UX polish (filter partials + pagination exist)
- [ ] OBS integration UX per ADR-0013 motivation: build results, CVE / Jira / Bugzilla links

## External integrations

- [ ] OIDC login (plugs into session plumbing and user entity)
- [ ] OBS group sync (syncs projects/packages/mappings today, not groups)
- [ ] Admin privilege separation from external IdP
- [ ] Shared group email, member roles, extra contacts

## Forge feature parity & polish

Re-implement natively per ADR-0013; none exist today (code browsing was delegated to the Gitea UI).

- [ ] Code browsing: file view and diff
- [ ] Inline code review comments
- [.] Embargo workflow
  - [x] embargo_date / release_date fields on staging batches
  - [ ] Private PR with data in a restricted sibling repository
  - [ ] Move to public repository on publication
- [ ] Issues (forge issue tracker; distinct from existing revision-linked issues)
- [ ] Forking and repository management
