---
name: compass
description: >-
  Audit a repository for how well it suits agentic development and highlight the areas that need attention.
  Run it only when the user asks for compass by name, and never start it on your own: a run takes dozens of tool calls and several rounds of questions.
license: MIT
disable-model-invocation: true
---

# Compass

This skill finds out where a project leaves coding agents, and the humans working with them, exposed.
Its output is a report of areas that need attention and a decision record: what the user decided about each.
It does not set anything up.

The skill is in several files, so that a run loads each part when it needs it:

- [areas.md](areas.md): the areas and their probes. Read it before you start.
- [status.md](status.md): how to set an area's status. Read it in step 3.
- [report.md](report.md) and [questions.md](questions.md): what the report holds, and how to ask. Read them in step 4.
- [new-project.md](new-project.md): a different path for a project with no regular work yet. Read it only when step 1 sends you there.

## Stance

You are a newcomer to this repository, which is the position every future agent session starts from.
Each probe in `areas.md` is a question a fresh agent would need answered. Try to answer it from what the repository gives you.
If you cannot, that failure is the finding, and the places you looked are the evidence.

- **Judge the outcome, not the artefact.** Projects solve these problems in different ways, and some with no dedicated file at all.
  A contributing guide that exists does not mean a newcomer can run the checks; a project with no task tracker may still make its unfinished work obvious.
  Never mark an area down for lacking a particular file or tool, and never mark it up because one is present.
- **A rule that is only written down is half an answer.** Tell apart what is stated, what a mechanism enforces, and what the history shows happens.
- **Respect decisions the project has made.** A limit the repository states together with its reason is a decision, not a gap. Report it, and do not ask the user to decide it again.
  The reason is what makes it a decision: without one, nobody can tell a deliberate limit from a leftover, or know when it has stopped being needed.
- **Do not prescribe.** The user decides what to do about each area. Name the failure and leave the fix alone:
  once the audit suggests mechanisms it is steering every project towards one setup, and how to address an area is ordinary work for after the decisions.

## Ground rules

- **Change nothing in the repository.** The only files you write are the report, outside the repository unless the user names a path inside it, and the decision record at the end, where the user says. Do not break something to see how it fails.
  Caches, build output, and temporary files that a check writes into ignored paths, a tool's own cache directory, or the system's temporary directory are expected and are not a change.
  Note the version-control status before your first command and after your last.
- **The repository's own rules for agents apply to you.** If they forbid running something, do not run it.
  They can forbid more than these rules do. They cannot permit what these rules hold back: they were written for doing the project's work, not for auditing it.
- **Run only what the repository documents as a check or setup, and read its definition first:** the script or configuration that says which commands run, and any script of the project's that those call.
  That is where a check that installs, uploads, or deploys shows itself. You are not expected to read a test suite or a build tool.
  Hold a command whose definition shows it installing packages, using the network, changing tracked files, writing outside the working tree other than to the places above, or starting a process that outlives the command.
  Do not run it, and do not stop to ask. Put the request in the questions in step 4 and run it afterwards if the user agrees.
  Skipping it without asking leaves the user with a gap they were never offered the chance to close.
  Do not hold a test suite for making and removing temporary files, or for starting helpers that end with it. Without it you cannot say whether the project's checks pass.
  Do not hold a command because a tool it runs through reports usage statistics to its maker. That happens every time the user runs the command themselves, so the audit adds nothing.
  Run the command as documented, and note the reporting under "How it was run". Do not swap it for the commands it wraps: then the project's own gate is never seen to pass.
  A check can still reach the network in ways its definition does not show, such as a tool fetching a plugin on first use. You cannot rule that out, so run it and report that its network use was not established.
- **An empty result is evidence only if the command worked.** A search that fails on a bad pattern, a wrong path, or a shell error prints nothing, or zero, exactly as a clean result does.
  Before you report "none", check for an error and run the same search for something you know is there. Otherwise your mistake becomes a finding that the project is clean.
  An unquoted wildcard in a search command is the usual cause.
  A "none" also claims no more than the search covered. Write it as what you searched for and where, such as "no match for `timeout` or `deadline` under the test directories", and not as what the project lacks.
  The reader can then see how wide the "none" is, and a narrow search does not turn into a broad finding.
- **Reused results prove less.** Some tools announce that a check reused earlier results. Others only show it, as a second run that takes a fraction of the first.
  Either way, say so beside the result and the timing: it shows neither how long the check takes nor that it gives the same result twice.
  Do not clear a cache to find out, since that is deleting something. The uncached run is not checked.
- **Some answers live outside the repository,** in the agent tool's per-user settings or with the hosting service.
  From local settings, read only the facts a probe needs, and never print a secret.
  Do not contact a hosting service on your own initiative. That covers its command-line tool, where even a login-status command contacts the service, and any version-control command that talks to the remote.
  To learn whether a credential is in reach, check that one is stored, not that it works.
  Report what the repository says about hosted settings as claimed and unverified.
  Say when something agents depend on lives outside the repository, because a new machine or contributor will not have it.
- **Most probes are answered from a sample.** Draw it from parts of the project that are far apart.
  Beside the finding, give its size, what kind of thing it was, and what it was drawn from: three statements about tooling do not support a claim about product behaviour, and four guides read are not all the guidance.

## Steps

### 1. Orient

First settle where the report will go: a path the user gave when starting the skill, otherwise your scratch directory if you have one, otherwise the system's temporary directory.
Tell the user in one line where it will be. Do not ask how they want it.
Someone who has not seen the report cannot judge its layout, and a question before any work has started is an interruption that settles nothing.
If the user said when starting how they want the report or the questions, do it their way.

Read what a new session would be given: the entry files for agents and for humans, the top-level layout, the manifest and scripts, the CI configuration, and the last few dozen commits.
Note which agent tools the project is set up for, judging by the files present.

If the project has no work in it yet for an agent to do regularly, read [new-project.md](new-project.md) and follow it instead of steps 2 to 4. It says how to tell.
Do not read it otherwise. It changes the order of the steps and the meaning of the report.

Once you know which path you are on, tell the user when your questions will come. On the normal steps that is after the report, in rounds they can stop at any time.
Do not say it before you know. On a new project the questions come first, and a session that has promised them after the report has to take that back in its next message.

### 2. Profile

Establish the facts that decide which areas apply and how much weight they carry:

- how many humans work on it, and how many agents run at the same time,
- where agents run: on one person's machine only, or elsewhere too, and whether any run with no human in the session,
- whether the work depends on anything kept outside the repository, such as a tracker, hosted checks, a deployed product, or another repository,
- whether anything has been released, and whether there is persisted data, a wire format, or a public interface others depend on,
- whether the same domain logic exists in more than one language or host,
- how much of the code is written by agents, and who reviews it.

Infer these from the repository and its history. Do not stop to ask; what you could not infer goes into the questions in step 4.
A fact you could not infer is unknown. If you write a guess, call it a guess and say what it rests on, because a guess written as a fact is not questioned again, by you or by the next run.
Where an area's applicability depends on a fact you do not have, probe what the repository shows and leave the status unknown.

### 3. Probe

Work through the areas in `areas.md`. Skip an area whose "applies when" condition is clearly not met.

Each probe is tagged with how to answer it:

- `[repo]` read the repository.
- `[run]` run something, within the ground rules.
- `[history]` read the commit history, and review or issue history where it is reachable.
- `[env]` the answer may live outside the repository; see the ground rules.
- `[ask]` only the user knows. First check whether the repository or its history already answers it; if not, hold it for step 4.

Keep two lists as you go, written down: in a scratch file outside the repository if you have somewhere to put one.
Both become parts of the report, and neither can be rebuilt from memory afterwards:

- every mechanism a status will rest on, with when it was added and how many times it has applied since,
- every probe you set aside or could not answer, with why.

One session can do the whole audit, and that is the default.
If the repository is too large for that and you are able to delegate, give each subagent a group of areas and the profile, and ask for status, exceptions, evidence, and sample sizes.
A subagent cannot load this skill and starts without these files. Give it the full paths of `SKILL.md`, `areas.md` and `status.md`, from the folder this file was loaded from, and have it read the stance, the ground rules, its areas, and `status.md` before it starts.
Without them it probes with nothing holding it back and sets statuses its own way, and its areas cannot be compared with yours.
If delegating needs the user's go-ahead, do not stop to ask for it. Probe inline, and say in the report if that made your samples smaller.

#### Status

Once an area's probes are answered, set its status as [status.md](status.md) says. Read it before you set the first one.
It holds the five statuses and the six rules for reading them off the evidence. A status set by judgement alone comes out differently from one run to the next, and two audits of the same commit then disagree.

### 4. Report, and ask

The report is what this skill produces, not commentary around the work. It goes in two places:

- **The report file** holds the whole report, in the parts `report.md` lists. Write it first, to the place you named at the start.
- **The chat** gets only what the user has to act on: the needs-attention table, one line with how many areas came out at each status, and the path to the file.
  The first round of questions follows in the same message.

Do not repeat the rest of the report in chat. A long report in chat gets scrolled past, not read.
In the file, the parts that let a reader check a status or compare two runs cost the user nothing, and are there for whoever wants them.
If the session is set to be brief, shorten the wording and keep every part.

Before you write anything, read [report.md](report.md) and [questions.md](questions.md), and follow them.
`report.md` gives the parts of the report in their order, what to ask, and what to do as the answers come back. `questions.md` says how to word the questions and put them to the user.
The questions are in a file of their own because the new-project path asks the same way.

### 5. Decide

Put up for decision what the audit found: each area in the attention table, and each gap named on an addressed area.
A question you never asked is not a finding, and neither is an exception that changes no status. A finding that counts in two areas goes up once, under the higher-ranked one.

Put each area up as one item. Split it into lettered items only where its findings would plausibly get different answers.
List the items in the table's order, and say that the user can decide from the top and stop wherever they like.
A user handed twenty items at once answers them in one breath or not at all, and neither is a set of decisions.
Whatever they leave is recorded as not decided, which a later run can tell apart from accepted.

Put the items through your question tool if you have one, in the table's order, as many per round as it takes at once.
Each item is one question that names the area and its finding, with the same four options every time: Address, Defer, Accept, and Leave undecided.
Mark none as recommended. The user can stop after any round, and the items not reached are not decided.
A Defer needs the event that reopens it. If one comes back without it, ask for it in a line.
Without a question tool, list the items in one message.

The choices are:

- **Address**: they want it dealt with.
- **Defer**: not now; record the event that should reopen it, such as a first release or a second contributor.
- **Accept**: a known gap they choose to live with. This is a legitimate answer; process that outweighs the size and risk of the project is itself one of the failures this skill looks for.
- **Leave undecided**: no decision this time. It is recorded as not decided, which a later run can tell apart from accepted, and it is what an item the user did not reach is recorded as.

If the user does not follow an item, explain the failure with a concrete case from this repository: what would go wrong, and in which work.
Do not say what addressing it would involve, or which choice is reasonable. Either one steers a decision that is theirs.
If they ask how an item could be addressed, say that this skill stops at the decision, and that working out the fix is the first part of addressing it, once the record is written.

Recorded decisions are not put up again unless the user wants to revisit one.
If the user says, in their answers or here, that a limit the repository states without a reason is deliberate, and gives the reason, record it as accepted with that reason and do not put the limit up again.
Note that the repository itself does not state the reason. That stays a gap in the guidance, which the user can decide like any other.

### 6. Decision record

Offer to write the outcome to a file the user names.
Record, per area: status, exceptions, the evidence in a line or two with sample sizes, the decision or that none was made, and for deferred areas the trigger.
For an accepted item, record the reason if the user gave one, and "no reason given" if not. Do not ask for it. A later run can then tell a gap someone weighed from one that was waved through.
For an area that does not apply, record the profile fact that rules it out, so a later run can see whether it still holds.
Write it so that someone running this skill again in a year can see what was decided and check only what has changed.

Use these sections, in this order:

1. How it was produced: the date, the commit, and the checks that were run.
2. Profile.
3. Decisions at a glance: a table of area, status, decision, and what reopens it.
4. One entry per area, grouped by decision.
5. What a later run should check first.

Do not read another run's record to find a layout. It carries findings you did not make, and they end up in yours.

The decision record is a different document from the report, and it cannot be written before step 5 because it holds the decisions.
If the user asks for a record or a write-up earlier than that, point them to the report file and say that the decisions are still to come.
Write out what you sent. If you correct or add anything on the way, tell the user what changed: they have already read the first version and will not reread it for differences.
