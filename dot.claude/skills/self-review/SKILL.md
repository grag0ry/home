---
name: self-review
description: Have your own changes reviewed by an independent agent with a clean context, then check its findings and report them. Use when the user asks for a self-review, or asks you to have your work checked by another, independent or fresh agent.
---

# Self-review by an independent agent

You wrote the change, so you share its blind spots. A new agent that knows
only the task and the diff reviews it. You start it, check what it finds and
report to the user.

## Step 1: find the scope

If the user names the scope (a commit, a range, files), use it. If not:

- uncommitted work: `git diff HEAD`, plus the untracked files from
  `git status --short -uall`;
- a clean tree: the commits of your task, `git diff <base>..HEAD`, where
  `<base>` is the commit before the first of them. Find it in `git log`: the
  task may be committed directly to the main branch;
- both, if the uncommitted work continues the commits of the same task.

Leave out changes that are not part of your task and name them to the user.
If there is nothing to review, say so and stop.

## Step 2: start the reviewer

Start one new general-purpose agent. Do not use a fork or an agent that
worked on the change: they inherit your reasoning. The prompt has only:

- the absolute path of `reviewer.md` in the directory of this skill, with the
  order to read it first and follow it;
- the absolute path of the repo, the exact diff commands and the list of
  untracked files;
- the task as the user gave it, with the constraints and decisions that the
  user stated.

Do not add your explanation of the solution, your doubts, the places you
consider safe or the result you expect. If the user made a decision, mark it
as the user's; your own choices are open to review, so do not mention them.

Do not edit the files under review until the agent is done.

## Step 3: check the findings

The reviewer can be wrong: it does not know what you know. Read the code for
each finding and decide:

- **confirmed**: the problem is real;
- **rejected**: a fact shows that it is not. "I did it on purpose" is not a
  fact;
- **the user decides**: a trade-off, or a conflict with what the user asked.

## Step 4: report

Write in the user's language. List the findings, the most important first,
with `path:line`, the problem, your decision and the proposed fix. Keep the
rejected ones, one line each with the reason, so that the user can disagree.
Say what the reviewer did not read or could not check.

Fix the confirmed findings only if the user asked for fixes. Do not start a
second review on your own.
