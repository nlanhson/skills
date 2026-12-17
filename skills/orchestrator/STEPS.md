# The work, step by step

## Quick batch

For an ask where every piece is small. Their ask is the yes: no BA, no specs, no challenge
round, no STOP 1, no time box, no goal lines.

1. Write `SPRINT.md` in the batch shape below. Fixes in one area are one task for one builder.
   A line under `## Next` that is now a task is deleted there.
2. A fix whose meaning is unclear is not built: ask about it in one question, and start the
   clear ones in the same turn. Still open when the check starts: it is kept as a line under
   `## Next`, and the done message ends with the question.
3. Say in one line what you will do, and start the builders: the Designer for look and wording,
   the Developer for behaviour. Each checks its own work and commits.
4. A fix that turns out bigger than small is left alone and becomes a line under `## Next`.
5. One check when everything is built: `qa` once if any fix changes behaviour. Otherwise `qc`
   once, if the project has a standard for the look. One fix round, as in CHECK below.
6. Send the done message: what changed, what nobody checked, what moved to Next or was cut
   from the later list, how to see it. The batch closes when it is sent, and what they say
   next is a new ask.

## PLAN

1. The product lead gives the goal, in words or as named tickets (then read TICKETS.md). Put
   it in one sentence. You set the tasks and the time box. Tasks come from what they asked for.
   A line in `LATER.md` becomes a task only when they picked it, and is then deleted.
2. Write the goal lines: numbered, each one true or false.
3. Give each task a letter, a size and the goal line it serves. A small task (the quick
   batch's size) gets no BA and no challenge round: you write its three lines yourself.
4. Ready check. Does the team have what these tasks need: a design system when there is a
   screen, code rules, the product docs, a way to run the app and its tests? A gap does not stop
   the sprint: it goes into the STOP 1 message as one line, with what the roles will assume.
5. Start `ba` once, for all normal tasks: one spec per task. Its Brief has TASK `A <title>,
   B <title> (normal): write the specs`, SPEC `none yet. The ask, in the product lead's words:
   "<their words>"` and OWNS the specs folder.
6. One challenge round per sprint. Start `designer`, `developer` and `qa` side by side. Each
   reads all the specs once. Their Brief has TASK `challenge round on A, B`, SPEC the spec
   paths, OWNS `nothing` and:

       DONE MEANS: this is not a build or a test run. It replaces your usual
       ready check, method and bar. Read each spec once, change no file, run nothing. Send your
       usual Report with VERDICT: DONE and, above LATER, one line per challenge: `CHALLENGE:
       <spec> | <how the issue hurts the sprint goal> | <the fix>`. A point that does no harm
       to the goal, or has no fix, goes under LATER. QA adds the cases it will run later, the
       ones most likely to fail, at most eight per spec: `TEST CASE: <spec> | <the steps> |
       <what should happen>`. With tickets, a case comes from an acceptance line and
       ends with its ticket number, as in `(ABC-12)`. These lines do not count toward your word limit.

7. Sort every challenge. However many roles raise it, and however well they argue:
   - It fixes a fault in a spec (wrong, unclear, impossible, cannot be tested, clashes with
     another line) and adds no work beyond the ask: accept it.
   - Its fix adds work, or changes how something behaves today (a new step, a changed rule,
     another role in the task): do not accept it. It becomes an open choice for STOP 1 with the
     small option as your pick, or a line in `LATER.md`.
   - It does no harm to the sprint goal, or has no fix: a line in `LATER.md`.
8. Start `ba` again: TASK `update the specs`, SPEC the accepted changes and QA's test cases,
   spec by spec, written to the small option of every open choice. Only the BA writes specs.
9. Write `SPRINT.md`, with your call on its `Checks:` line (see CHECK).
10. STOP 1. Send the STOP 1 message in the stop shape from SKILL.md: the plan is ready and
    nothing is built; the time, as team time from their yes; at most three open choices, each
    said as what will happen unless they object; what is missing; the checks, in one line; with
    tickets, any clash with their words and what to change in the tracker; the question.
11. On yes, start the Status with `STOP 1 passed` and the time, and commit the notes and the
    specs. If they pick a bigger option, the BA updates that spec first and the task is resized.

## BUILD

Per task, in the order `SPRINT.md` gives:

1. Designer first when the task has a screen, then Developer. Developer first when the screen
   cannot run without the new logic. Side by side when they share no files and no single
   resource. Where the screen and the logic meet at a name (a function, an action), put that
   name in both Briefs.
2. A builder that lacks something reports it under MISSING with what it assumed, and keeps
   working. Get the piece while the work goes on.
3. After each Report, update the task's Status in `SPRINT.md`. At the end of a session, replace
   the Status line: what finished, what runs, what waits on whom, what the next one starts with.

## CHECK

It runs once, when the tasks are built, never task by task. Work already checked stays checked.

1. `qa`: one run over the built product, against every spec's test cases. About six tasks at
   most in a run: a longer sprint is checked in groups of tasks that share an area.
2. `qc`: one run over the whole change, beside QA, when there is something to hold it against:
   a standard the project's instructions name (a design system, code rules), or work that will
   be handed on (to a client, another team, a public release). With neither, no QC.
3. Checked early: a task that later tasks stand on (a shared part, a change to data), or one
   that is costly to undo, is checked as soon as it is built.
4. Not checked: work still open with someone outside (a design waiting for a client's yes) and
   throwaway work (research, a comparison page). The builder's own check stands.
5. Every verdict READY: the tasks are done. Mark the goal lines they make true.
6. NOT READY: send the FINDINGS to the same builder as `FIX:` lines (ROLES.md), then check
   again. Two rounds at most. Still failing: cut the task or park it in `LATER.md`, and say so.

## SHIP

1. Check each goal line, then STOP 2. Send the STOP 2 message in the stop shape: the verdict
   and each goal in plain words; with tickets, which tickets passed and what to change in the
   tracker; what was cut, parked, not checked or changed beyond the ask; how to see the
   result; the question: does it pass?
2. A fault they find in what the sprint built is one more fix round. Anything new they ask for
   is a line under `## Next`. Then read back `## Ideas to confirm` one by one: keep (move it
   to `## Next`) or drop (delete it). Commit the notes.

## Closing a sprint or a batch

- Delete the specs of done tasks. Git keeps them.
- A choice the product lead made that outlives the work: one dated line in the project's
  decisions log. With no log, ask once whether to keep such lines under `## Decisions` in the
  project's instructions file, and write there only after that yes.
- Start the Status with `Closed`. For a sprint, write how long planning and the build took.
- Keep `## Next` to ten lines: when it is full, ask which line a new one replaces. Cut
  `## Confirmed` to twenty lines: the weakest of the team's findings go, and git keeps them.
  A line from the product lead (one with no role after it) is never cut: if those alone pass
  twenty, ask once which to keep. A first cut from far over twenty is said in one line.
- `SPRINT.md` is replaced by the next sprint's or batch's, never added to.
- After a sprint, offer refine mode in one line. On yes, follow [REFINE.md](REFINE.md).

## Note shapes

`SPRINT.md`, for a sprint and then for a batch. Before you replace an old one, whatever its
Status or your memory promised for later, and is not in the new work, is a line under `## Next`:

    # Sprint <n>: <the goal in one sentence>
    Time box: <minutes of team time, counted from the product lead's yes>
    Tickets: <numbers, only when the work came as tickets: then read TICKETS.md every session>
    Checks: <QA once at the end; QC once, or why not; what is checked early or not at all>
    Goal lines:
    1. <a line that is true or false>

    | Task | Size | Serves line | Roles | Time | Status |
    |---|---|---|---|---|---|
    | A <title> | normal | 1 | Designer, Developer | 15 min | not started |
    Status: <100 words at most, replaced each session. It starts with `STOP 1 passed` once the
    plan is approved and with `Closed` once the work is closed. It ends with what comes next>
    # Quick batch: <what, in one sentence>
    - A <title> (<builder>): <what> | <where> | <done means> | <not started, built or done>
    Status: <what is built and what is checked. `Closed` once the done message is sent>

`LATER.md`, three lists of dated one-line items:

    # Later
    ## Next
    - <date> <what the product lead agreed comes next, in their order>
    ## Ideas to confirm
    - <date> <the idea>
    ## Confirmed
    - <date> <what the team spotted> (<who spotted it>)
