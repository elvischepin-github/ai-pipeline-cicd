# ai-pipeline-cicd

A semi-automated pipeline that works from a GitLab issue board: it implements issues as merge requests, reviews them, fixes what the review or you point out, and runs a dependency check that adds its findings back to the board. A person always merges.

This repo is the project the pipeline works on. It holds only what a project needs to use the pipeline; the logic and the security measures live in the other part, [ai-pipeline-mcp](https://github.com/elvischepin-github/ai-pipeline-mcp).

```mermaid
flowchart LR
  A[You move an issue to ai-ready] --> B[GitLab webhook]
  B --> C[ai-pipeline-cicd<br/>its CI job starts]
  C -->|clones| D[ai-pipeline-mcp<br/>the toolkit]
  D --> E[Claude Code<br/>in a sandbox]
  E --> F[Merge request<br/>+ AI review]
  F --> G[You merge]
```

A project needs only two files to use the pipeline:

| File | Role |
|---|---|
| `.gitlab-ci.yml` | The one `ai` job: clones the toolkit and runs it on every board event |
| `CLAUDE.md` | The conventions the AI agent follows |

Everything else is the project itself, built from issues by the AI agent or by people, and reviewed either way.

## Labels

| Label | Meaning | Your move |
|---|---|---|
| `backlog` | Not started. Dependency check findings land here. | Refine it, then move it to `ai-ready`. |
| `ai-ready` | Starts the agent. | — |
| `ai-in-progress` | The agent is working, or its merge request is being reviewed. | Wait about a minute. |
| `ai-done` | The review passed. | Review and merge. |
| `ai-blocked` | The AI stopped. | Read the latest comment. |

## Comment command

Comment on a merge request the AI opened:

```
ai-fix                       fix what the review found
ai-fix make the title bold   …and also this
```

The AI pushes to the same branch and the review runs again. Only members with the Developer role or higher can use it.

## Dependency check

Build → Pipelines → Run pipeline, with the variable `AI_FLOW` = `deps`. It runs `npm audit` and reports vulnerable packages as one issue in `backlog`.
