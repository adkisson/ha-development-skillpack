# Adversarial Review

For important, complex, large, or wide-ranging automations and Python. It adds
independent reviewers to `guides/review_and_checklist.md`, which remains the
completion gate and is run once, by the coordinator.

## When

Use it when the owner asks. Offer it, with the number of agents or sessions
and rough tokens expected, before building:

- a structurally non-trivial Class A/B change;
- a structurally non-trivial change to what several automations, apps, or
  dashboards read; or
- work too large for one session to read and build comfortably.

Never start it without the owner's agreement. If the build already exists, do
steps 1 and 2 with the deployed version as the baseline, then go to step 4.

## Steps

The coordinator is the session talking to the owner. It assigns the jobs and
decides when the work is complete.

1. **Decide.** Record the requirements and owner decisions in one short file,
   using `scaffolds/architect_handoff.md`. That file is the authority on
   behavior; facts in it still get verified.
2. **Baseline.** One agent reads the existing code and its consumers, writes
   tests for behavior that must not change and for each acceptance criterion,
   and summarizes what the builder needs.
3. **Build.** A different agent builds from the decisions file, the summary,
   and the tests.
4. **Review** in the rounds below, on a frozen copy.
5. **Finish.** Fix what was agreed or the owner chose, review only the changed
   parts again, then complete the checklist.

## Review rounds

Two or three reviewers are usually enough, each with a separate scope.

- **Round 1, blind.** Each reviewer gets the frozen copy, the decisions file,
  and the tests, but not the author's reasoning or the other reviews, and
  writes findings to a file.
- **Round 2, reply.** Each reviewer reads the others' files, checks each
  finding against the frozen copy, tries to disprove it, and writes one reply:
  agree, agree with a different fix, or disagree, with evidence.
- **Round 2a, rebuttal.** For disputed findings only, the reviewer who raised
  it answers once: withdraw, amend, or hold, with evidence.
- **Round 3, outcomes.** The coordinator sorts every finding from the written
  positions, without deciding disputes:
  1. **Consensus to drop.**
  2. **Consensus recommendation**, with the agreed fix.
  3. **No consensus.** The owner decides. Give the requirement it affects and
     each side's case in one line.
  4. **Unaddressed risks:** reasonable risks no fix covers, including what was
     not tested. The owner accepts them or asks for a fix.

A recommendation that would change agreed behavior also goes to the owner.

Between them, the reviewers must cover:

- **Behavior:** run old and new code on the same inputs and explain every
  difference. Do this offline, never by actuating devices. For YAML, render
  the templates, step through each trigger and branch, and list what was not
  run.
- **Loading:** which files or settings change, in what order, what reloads or
  restarts, what runs if only part has loaded, and how to roll back. Cite
  evidence for each reload claim; without it, plan a restart. List what the
  owner should check right after deploying.

## What counts as a finding

Reviewers are skeptical of the work and collegial toward its author. Before
reporting a finding, a reviewer:

1. makes the author's best case for the code as written;
2. says how the fault would come up in normal life; and
3. says what the household or owner would notice.

Drop the finding if the best case holds, or if 2 or 3 has no realistic answer.
Restarts, unavailable devices, and people using manual controls are normal
life; several unlikely failures at once are not. For Class A, a rare but
credible fault still counts. "No findings" is a valid result.

Report each finding as: location, what happens, the three answers above, and
the smallest fix.

## Context

- Keep each agent under about 100k tokens, or half its context window if that
  is smaller. Agents often overrun a stated limit, so size the job to fit:
  check file sizes first (about 4 bytes per token) and leave half for work.
- Pass file paths and short summaries, not file contents or transcripts.
- Give agents only their job and the files it needs, not the whole skill pack.
- Near its limit, an agent writes down what is done and what is left, and a
  new one starts from that note.

## Without agents

Run each job in a fresh session, passing the same files. If that is not
practical, do separate passes in one session, rereading the artifact before
the review, and tell the owner the review was not independent.
