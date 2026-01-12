# How We Work

This page explains the shared expectations for how we use GitHub and plan work as a team.

These are not rules for the sake of rules.  
They exist to keep work moving, reduce confusion, and avoid re-doing the same conversations every week.

If something here feels unclear or wrong, that’s feedback — update the wiki.

## Core ideas
- We work in **small, reviewable changes**
- We **review before merging**
- We protect `main` so it always works
- We use the project board to agree on priorities

The goal is progress, not perfection.

## Repositories and scope
- **CODE_2026_REBUILT**  
  Used for robot code and shared team process.
- **CAD_2026_Rebuilt**  
  Used for CAD files and CAD-specific work.

Team process lives in the **CODE wiki**.  
CAD-specific details live in the **CAD wiki**.

## Branches and pull requests
We do not commit directly to `main`.

Instead:
- Create a branch for your work
- Open a pull request when it’s ready
- Get it reviewed
- Merge it
- Delete the branch

Branches are temporary by design. Keeping them short-lived helps avoid confusion later.

## Reviews
Reviews exist to:
- catch mistakes early
- share context
- make the final result better

They are **not** about:
- proving expertise
- blocking progress
- personal preference

### Expectations
- Code requires **two approvals**
- CAD requires **one approval**
- The most recent push must be reviewed
- If feedback is given, respond or discuss it

If a pull request is blocked, the reason should be visible in the comments so it can be addressed.

## Merging
We normally **squash and merge**.

That means:
- One pull request = one meaningful change on `main`
- The pull request title should describe the outcome, not the steps

Exceptions are rare and intentional.

## “Main” branch expectations
`main` should always:
- build
- be usable
- represent the team’s current best work

If something breaks `main`, fixing it becomes the priority.

## Ownership and responsibility
If you start work on something:
- you own moving it forward
- you update the project board
- you ask for review when it’s ready

If you stop working on it:
- move it back
- mark it Blocked
- or hand it off clearly

Ownership is about clarity, not pressure.

## When something feels stuck
Before escalating:
- check the project board
- check the pull request comments
- check whether access or information is missing

If the blocker can be removed by the team, remove it.  
If not, flag it clearly.

Being blocked is a state, not a failure.
