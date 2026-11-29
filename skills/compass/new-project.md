# New projects

Follow this path instead of steps 2 to 4 of `SKILL.md` when the project has no work in it yet for an agent to do regularly.
The stance, the ground rules, and steps 1, 5 and 6 still apply, with the changes below.
Do not read `status.md` or `report.md`. They are for the normal steps, and this path has no statuses and a report of its own.

The normal steps judge what stands in the way of each failure in the work a project regularly does.
A new project does no regular work, so every area would come back unknown or not applicable, and the report would tell the user nothing.
What a new project can use is a different list: which failures can happen from its first task, and which wait for something that has not happened yet.

## When this path applies

Take it when the repository holds no source beyond scaffolding, such as a generated skeleton, configuration, and a README, and its history is only setting up.
If features or fixes have already landed, take the normal steps even if the history is short, and say in the report that the samples are thin.
If you are unsure, take the normal steps. They report what they cannot judge as unknown, while this path would pass over evidence that exists.

Once you know you are on this path, tell the user so in a line, and that on this path the questions come first, in rounds they can stop at any time.

## 1. Ask about the plan

Nothing in the repository yet says who will work on it or what it will become, and every grouping below depends on that.
So on this path the questions come before the report. Read [questions.md](questions.md) first, and ask as it describes: closed questions in rounds through your question tool, open ones one at a time, neutral options, and the user can stop after any round.

Ask only what the repository does not already answer. A README or a plan may state some of it.

Start with the two open ones, in chat, each as a question of its own:

- What the project is meant to do, and who will use it. Ask this first.
  Where each failure would first happen depends on this answer more than on any other, and an empty repository does not give it.
  Knowing it also lets you put the closed questions in the project's own terms, and see when an answer to one of them sits oddly with it.
- What the first piece of work is.

Do not join the two, and do not add to either a request for the stack or for what the task will produce. A question that asks for three things gets an answer to one.

Then the closed ones:

- How many humans will work on it, and whether agent sessions will run at the same time.
- Where agents will run: on one person's machine only, or elsewhere too, and whether any will run with no human in the session.
- Whether the work will depend on anything kept outside the repository, such as a tracker, hosted checks, a deployed product, or another repository.
- Whether it will be released, and whether it will keep persisted data, use a wire or file format, or offer an interface others depend on.
- Whether the same domain logic will exist in more than one language or host.
- How much of the code agents are expected to write.
- How much of what agents change the user expects to read before it lands.
  Ask it as area 12 in `areas.md` does: as two questions, one about code and one about other files, each turned to what the user expects to do.
  The first work on a new project is often a choice of stack or structure, which lands as a document and not as code, so the second question matters here.

"Not decided yet" is a full answer, so offer it as an option on every closed question. The area it bears on then waits for a trigger the user will recognise when it comes.
Record every answer as a stated plan, not a fact. Plans change, and a later run checks them against what happened.

## 2. Sort the areas

Read each area's "Applies when" line in `areas.md` against what the repository holds now and the stated plan. Put each area in one of three groups.

- **Applies from the first task.** The condition holds now, or will hold once an agent starts the planned first work. Areas that apply "always" are here.
  Where the line says the area gets lighter or heavier under some condition, note that condition beside the area.
- **Waits for a trigger.** The condition is not met yet, and either the plan says it will be or the user has not decided.
  Name the trigger as an event the user will notice when it happens, such as "a second person commits", "the first release", or "the first data that has to survive an upgrade".
  "When the project grows" is not a trigger: nobody can tell when it has happened.
- **Does not apply.** The stated plan rules it out, as one person with no plan to add anyone rules out collaboration.
  Record the plan that rules it out, so a later run can see whether it still holds.

## 3. Look at what applies from the first task

These areas get no status. The statuses of the normal steps ask about work the project regularly does, and there is none yet to judge.
Give each area two things instead:

- **Where it would first happen.** Take each failure the "Goes wrong" line names, as in the normal steps, and say where it would first show in the planned work.
  Make it concrete to this project: "the first time an agent changes the importer, nothing tells it whether existing files still load".
  Leave out a failure the planned work would not reach, and say why.
- **What stands in its way already.** Anything the repository holds or the user has described, and whether it is only written down or something enforces it.
  Often there is nothing yet. Say so. A plan to add something later is not in the way yet. Record it as a stated plan.

The probes in `areas.md` are still the questions a fresh agent would need answered. Use the ones that can be answered from what exists, mostly `[repo]` and `[run]` on whatever scaffolding is there.
If the scaffolding has checks, run them within the ground rules.
Do not ask the `[ask]` probes, or look for `[history]`. They ask how work has gone, and none has been done yet. A later run on the normal steps covers them.

Do not prescribe. Say where the failure would first happen, not what would stop it.
Naming a trigger is not prescribing either: it says when a failure becomes possible, not what to do about it then.

## 4. Report

Write the report to the file named at the start, and give the chat only the first table, one line with how many areas fell into each group, and the path. This is the same split as step 4 of `SKILL.md`.
Call each area by its number and name in `areas.md`. The report has these parts, in this order:

1. **Applies from the first task.** A table: area, where it would first happen, what stands in its way already.
   Put first the areas that would leave an agent unable to check its own work, then the rest. No failure has happened yet, so the normal first rank does not exist here.
2. **Waits for a trigger.** A table: area, trigger.
3. **Does not apply.** Area and the stated plan that rules it out.
4. **Questions.** Each question in the words you asked it, with the answer in the user's words and the areas it bears on. Give the open ones whole, like the rest.
   Every group above rests on these answers, and a reader shown a shortened question cannot tell what the user was answering.
5. **Profile.** Each fact, marked as either what the repository shows or the user's stated plan.
6. **Not checked.** Every probe you could have answered from what exists and did not, with why. Do not list the `[ask]` and `[history]` probes this path leaves out by design.
7. **How it was run.** Each check you ran, with its result, its timing, whether it reused earlier results, and whether its network use was established. Each command you held for the user's go-ahead. That the version-control status did not move.

There is no question round after the report, since the questions came first. If sorting the areas raised a question only the user can answer, ask it with the report, and add it and its answer to the questions part.

## 5. Decide and record

Step 5 of `SKILL.md` applies, with one change: the items are the areas that apply from the first task.
Areas waiting for a trigger are not put up. Their trigger is already recorded, which is what a Defer would add. If the user wants to settle one early, put it up.

Step 6 applies. In "Decisions at a glance", give the group in place of the status.
Under "What a later run should check first", list the triggers and the stated plans, and say that once the project has regular work, a later run takes the normal steps.
