# Design docs

Indexes the standing design decisions for this project. `design-principles.md`
holds the decisions themselves — what we decided and why, updated with what
actually happened rather than left to live only in a conversation.

| Document | Covers |
| --- | --- |
| [manifesto.md](manifesto.md) | The user's planning philosophy (Plan vs Do, now/next, roles, cognitive load), co-written with Claude. The *why* behind design-principles.md; argue with this first |
| [manifesto-review.md](manifesto-review.md) | Claude's critical review of the manifesto against GTD, PARA, Covey, Kanban, Now/Next/Later and related research, with risks and outstanding questions |
| [design-principles.md](design-principles.md) | Todo-list UI decisions: time-horizon color, priority signal, deferred provenance, project drawer, quick-add parsing |
| [../public/help.html](../public/help.html) | User-facing help, served in the app at `/help.html` (Help link in the header). Describes current behavior in plain language — kept in step with this folder by `.claude/skills/update-project-artifacts` |
| [architecture-overview.md](architecture-overview.md) | Backend infra: Amplify Gen2 stack, Cognito auth, AppSync/DynamoDB data model, sandbox vs. production environments, CI/CD via Amplify Hosting |
