# Goal: Milestone Builder

This file says what the project is trying to do, in Larry's terms. It is written as [planning.md](planning.md) section 3 describes. Anything Larry's write-up doesn't settle is listed under [Feasibility notes and open questions](#feasibility-notes-and-open-questions), not decided here.

In this file, "the user" is the person using the application, who is always Larry. "LGTM" is the message ChatGPT posts on a PR when it has no further comments.

## Where these rules apply

The application can merge PRs in the **projects it supports**, using the rules in this file. Those rules **do not apply to PRs in this repository**, where Milestone Builder itself is built. Here [pr_policy.md](pr_policy.md) applies: Larry merges every PR, and Claude never does. (Larry, 2026-12-28)

## Why this project exists

To take a project from an idea to merged milestones through a series of pull requests, with Claude writing, ChatGPT reviewing, and the user stepping in only where a decision is theirs.

## What the application does

### Who does what

| Who | Does |
|---|---|
| **User** | Builds the goal with Claude, accepts the proposal, gives feedback when a PR is on hold, and merges each milestone PR |
| **Claude** | Helps build the goal, writes the PRs, responds to review comments, and merges a non-milestone PR once ChatGPT posts LGTM |
| **ChatGPT** | Reviews the PRs, and posts comments or LGTM |

### The steps

| Step | What happens | Review loop | User's part |
|---|---|---|---|
| 1. Goal | Claude helps the user build a coherent goal, which is presented as a PR | Yes | Builds the goal with Claude |
| 2. Proposal | Claude writes a proposal in response to the goal, as a PR | Yes | Must accept the proposal |
| 3. Features and roadmap | Once the proposal is accepted, Claude creates `Features.md` and `Roadmap.md` | Yes | Not stated (question 2) |
| 4. Non-milestone PRs | Claude writes each PR, and merges it only when ChatGPT posts LGTM | Yes | Only when a PR is on hold |
| 5. Milestone PR | The work proceeds until it reaches the milestone PR | Not stated (question 3) | Must merge it |

### The review loop

1. ChatGPT reviews the PR and posts comments.
2. Claude responds to the comments and updates the PR where they call for it.
3. This repeats until ChatGPT posts LGTM.

### Holding for the user

If a PR ever needs the user, it holds until the user gives the feedback that resolves the open issues. Otherwise the work proceeds without the user until the milestone PR.

## Outputs

For each project the application is used on:

- a goal, a proposal, `Features.md` and `Roadmap.md`, each reviewed in a PR;
- the merged non-milestone PRs, each with ChatGPT's comments, Claude's responses and the LGTM;
- a milestone PR, for the user to merge.

## Non-functional requirements

- Claude never merges a non-milestone PR that doesn't have ChatGPT's LGTM.
- The application never merges a milestone PR. Only the user does.
- Features and roadmap work doesn't start until the user has accepted the proposal.
- A PR on hold isn't merged until the user has given feedback and the open issues are resolved.

## Constraints

- It runs locally on Larry's laptop.
- Larry is its only user.
- It uses Larry's Claude subscription for Claude's work and his ChatGPT subscription for the reviews.

## Out of scope for now

- Any other user, and hosting it anywhere other than Larry's laptop.

## Feasibility notes and open questions

For Larry to answer:

1. **Apart from merging, do supported projects follow this repository's planning rules?** *Working reading, to confirm or correct:* yes, they use [planning.md](planning.md) and [pr_policy.md](pr_policy.md), with the merge rules in this file in place of the ones there.
2. **Who merges the goal, proposal, features and roadmap PRs?** The write-up gives merge rules only for non-milestone and milestone PRs. It also doesn't say whether accepting the proposal means merging its PR.
3. **Does ChatGPT review the milestone PR before the user merges it?** And what does that PR contain, given that the PRs before it are already merged?
4. **When does a PR need the user?** For example, when Claude disagrees with a comment, or after a number of rounds without LGTM.
5. **What happens after a milestone is merged?** The next milestone could start by itself or wait for the user.

For the proposal to answer:

6. **May the application use each subscription this way, and how?** [gates.md](gates.md) records a reading of Anthropic's terms for a different application. This one needs its own reading, for both Claude and ChatGPT.
7. **Do the usage limits of both plans allow a full milestone,** with its repeated review rounds?
8. **How can the application tell Claude's, ChatGPT's and the user's posts apart on GitHub,** so that only a genuine LGTM from ChatGPT allows a merge?
