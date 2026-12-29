# Goal: Milestone Builder

Milestone Builder is a web-based application that runs locally on Larry's laptop. The user works with it to create another application, which is set up in its own GitHub repository. It takes each project through a strict order of stages, using Larry's Claude subscription to write and his ChatGPT subscription to review.

This file says what the project is trying to do, in Larry's terms. Points that are not settled yet are under [Feasibility notes and open questions](#feasibility-notes-and-open-questions).

## Terms

| Term | Meaning |
|---|---|
| **User** | The person using Milestone Builder, who is always Larry |
| **Project** | An application being created with Milestone Builder, with its own GitHub repository |
| **Stage** | The state a project is in. It decides which actions are possible and what is required |
| **LGTM** | What ChatGPT posts on a PR when it has no further comments |
| **Review loop** | ChatGPT reviews a PR and posts comments, Claude responds and updates the PR, and this repeats until ChatGPT posts LGTM or the user is needed |

## Why this project exists

To take an application from an idea to a reviewed plan, and later to working milestones, in a strict order where each step builds on one that has been reviewed and merged. Claude writes, ChatGPT reviews, and the user makes the decisions.

- **First deliverable:** the application takes a project from Set Up to the end of the Roadmap stage.
- **Later deliverable:** the Milestone Building stage, which builds the project from its roadmap.

## What the application does

### Projects and tabs

- When the application starts, it shows the list of projects and an option to create a new one.
- The user either creates a project or makes an existing project active. Both open a new browser tab for that project.
- Several projects can run at once in different tabs. Each tab has only one active project.
- The list of projects is saved locally on Larry's laptop, never in a repository.

### Stages

Every project goes through these stages in this order. Larry wants the order of activity detailed in a separate file, `Flow.md`, in `planning/` (question 1).

| Stage | What it produces | ChatGPT review | It ends when |
|---|---|---|---|
| 1. Set Up | A PR with the initial policy files and a placeholder `README.md` | No | The user merges the PR, and both subscriptions are confirmed |
| 2. Goal Definition | A PR with only `Goal.md` | Question 2 | The user merges the PR |
| 3. Proposal | A PR with `proposal.md` | Review loop | The PR is merged (question 3) |
| 4. Roadmap | `features.md`, and a PR with `roadmap.md` | Review loop | The user merges the PR |
| 5. Milestone Building | To be specified later | To be specified later | It is the final stage for now |

All the documents and policy files are in the project's `planning/` subdirectory. Every merge is to `main` in the project's repository.

### Stage 1: Set Up

A new project starts here. This stage makes sure that:

- the project has a GitHub repository;
- the initial policy files are in place, which the user can change;
- the application can open a PR in the repository;
- the application has what it needs to use the Claude subscription and the ChatGPT subscription.

### Stage 2: Goal Definition

- The project's tab has a chat box, where the user defines the goal interactively.
- The application writes `Goal.md` from what the user provides, and opens a PR that contains only that file.
- The user reviews the PR.

### Stage 3: Proposal

- Claude writes `proposal.md`: a complete software solution that implements `Goal.md`, with its functional and nonfunctional details.
- If information is missing, the application asks the user for it in the chat box. It opens the PR once it has enough.
- ChatGPT reviews whether the proposal is complete and clear, and free of inefficiencies and "slop": duplication, unnecessary details, or God objects.
- The PR is ready for the user only after the review loop ends with LGTM.

### Stage 4: Roadmap

- The application creates `features.md` as an exact copy of `proposal.md`. When the user changes a feature, `features.md` changes. `Goal.md` and `proposal.md` stay as they were, as history.
- Claude writes `roadmap.md`, following the project's policy files as they are at that time.
- The roadmap is a complete plan of the PRs needed to implement everything in `features.md`.
- It is divided into milestones, each a demonstrable feature of the project. Each milestone is divided into small or medium PRs that take a person at most 20 minutes to review.
- Every later PR updates `roadmap.md`, so that once the PR is merged the file shows the project's current state.
- ChatGPT reviews the roadmap in the review loop.

### Stage 5: Milestone Building

Larry will specify this stage later. For now, reaching it means the application's work on the project is done.

Two rules are already stated for it: Claude may merge a non-milestone PR only after ChatGPT posts LGTM, and only the user merges a milestone PR.

### When the user is needed

If the review loop reaches a point that needs the user, the PR holds until the user gives the feedback that resolves the open issues.

### Policy files

Each project has its own copy of the policy files. When the user changes them, the change applies only to that project.

## Outputs

For each project, in its own repository: the policy files, a placeholder `README.md`, `Goal.md`, `proposal.md`, `features.md` and `roadmap.md`, each merged through a PR.

On Larry's laptop: the list of projects.

## Non-functional requirements

- A project moves to the next stage only when the current stage's end condition is met. Stages are never skipped.
- A tab offers only the actions that its project's stage allows.
- Projects open in different tabs don't affect each other.
- The application doesn't merge the Set Up, Goal Definition or Roadmap PRs. The user does.

## Constraints

- Milestone Builder always runs locally on Larry's laptop, and Larry is its only user.
- The projects it creates can be applications that run in a hosted environment.
- It uses Larry's Claude and ChatGPT subscriptions.
- The stages and merge rules above are for the projects Milestone Builder supports. They **do not apply to PRs in this repository**, where [pr_policy.md](pr_policy.md) applies: Larry merges every PR, and Claude never does.

## Out of scope for now

- Everything in the Milestone Building stage, until Larry specifies it.
- Hosting Milestone Builder itself, and any user other than Larry.

## Feasibility notes and open questions

For Larry to answer. Each recommendation is Claude's and is not decided:

1. **Where does `Flow.md` fit, and which policy files does a new project start with?** Recommended: write `Flow.md` for this repository in its own PR, right after this one. A new project then starts with `planning.md`, `pr_policy.md` and `Flow.md`.
2. **Does ChatGPT review the goal PR before the user does?** The first write-up said yes, and the later description mentions only the user. Recommended: only the user, because the goal is the user's own.
3. **Who merges the proposal PR?** Recommended: the user, and merging it is the acceptance that the first write-up requires.
4. **Is `features.md` in the same PR as `roadmap.md`?** [planning.md](planning.md) uses separate PRs, and makes `features.md` a list of features with IDs instead of an exact copy. Recommended: one PR for both, with `proposal.md` written as features with IDs, so that an exact copy also works for the roadmap.
5. **Does the application start ChatGPT's reviews itself, or give the user instructions for starting them?** Recommended: it starts them itself, and shows instructions only if that turns out not to be possible.
6. **When does the review loop need the user?** Recommended: when Claude disagrees with a comment, when a comment needs a product decision, or after five rounds without LGTM.
7. **Which repositories can a project use?** Recommended: a new project uses a repository that the application creates, or an empty one that the user names. Updating an application that wasn't started in Milestone Builder is left for later.

For the proposal to answer:

8. **May the application use each subscription this way, and how?** [gates.md](gates.md) records a reading of Anthropic's terms for a different application. This one needs its own, for both Claude and ChatGPT.
9. **Do the usage limits of both plans allow the review loops,** including with several projects running at once?
10. **How does the first PR work in an empty repository?** GitHub needs a commit on `main` before a PR can be opened against it.
