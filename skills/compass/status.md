# Status

How to set the status of an area, once its probes are answered. `SKILL.md` sends you here in step 3.

The status says how exposed the project is to the failure named at the top of the area. It is a fact about the repository as it stands.
Whether the project chose that exposure, and whether the user has anything to decide, are separate questions with their own places in the report.
Mixing them makes two audits of the same commit disagree.

Work the status out the same way each time. The probes are how you find out; they are not counted.

1. Read the "Goes wrong" line as worded. Most lines name more than one failure, such as guidance that "goes stale, contradicts itself, does not reach the task it applies to, or costs more context than it earns".
   Take each failure separately. Something that guards against one says nothing about the others.
2. For each failure, look for a kind of work this project regularly does in which it would happen with nothing in its way, or nothing but a written request.
   If you find one, name it, so the reader can check your status instead of trusting it.
   If you cannot name one, the area is not partial. What you found is an exception.
3. Read the status off the table.

| Status | Meaning |
| --- | --- |
| Addressed | Every failure the line names has something in its way, and that something is enforced or the history bears it out. |
| Partial | At least one named failure can happen in a regular kind of work, with nothing in its way or only a written rule that nothing enforces. |
| Missing | Nothing stands in the way of any of them, whether or not one has happened yet. |
| Not applicable | The profile rules the area out. |
| Unknown | You could not determine it. Say what would settle it. |

Use only these statuses. Six rules keep them the same from one run to the next.

## The six rules

**Not having happened is not a guard.**
The status says what stands in the way of a failure, not whether it has shown up yet.
The user may say a failure rarely happens, or the history may show no instance of it. If nothing enforced, followed, or read by a human accounts for that, the failure is unguarded: the work has gone well so far, and nothing would notice the day it does not.
Put the good record in the finding, where it bears on the ranking. It does not change the status.
Before you write partial, name the failure that does have something in its way, and what that is. If you cannot, the area is missing.
Missing is not a verdict on the project. A repository that was never set up for agents will have several such areas, and calling them partial hides which areas have something to build on and which have nothing.

**The kind of work decides, not the count.**
A shortfall on something the "Goes wrong" line does not name, or in a one-off situation such as one stale branch, does not change the status.
List it under the area as an exception: a **gap** (nothing covers it), a **recorded decision**, or **not checked**.
One instance of a named failure is different. If it is in work the project does all the time, with nothing in its way, the area is partial, and the instance counts as the failure having happened when you rank the report.
An instance counts only if it is a failure in the project's own terms. Before you call an omission a failure, check what the project says the thing is for: a document that sets out to leave some detail out is not stale for lacking it.

**A chosen exposure is still an exposure.**
If a project forbids agents from starting the product and says why, agents still work blind on whatever they cannot run, so the feedback loop is partial.
Write "Partial, by recorded decision", list the area with the recorded decisions, and do not put it up for decision unless it also has a gap the decision does not cover.
Something that makes up for the failure afterwards, such as a human checking what the agent could not see, is the cost of the decision. It is not a guard, so it does not raise the status.

A limit stated without a reason is a written rule, and is open for the user to decide. Where the reason covers only part of a limit, split it.
Whether a reason is stated decides which list the limit goes on and nothing else. A rule with no reason that still leaves the agent able to do the work does not make the area partial.

**A person can be the guard.**
In a small project, what stands in the way of a failure is often a human reading every change before it lands.
Count that when the reading comes before the change lands, not after the failure, and the history or the user's answer bears out that it happens.
It guards only failures that consist of a change landing. An agent that pushes unasked, uses a credential, or acts on text it fetched has done so before anyone reads anything.
Do not count it for a failure the history shows getting past it.
Count it when the user says they read all or most of what lands, and not when they say some.
Count it only for the kind of thing they say they read. Someone who reads the documents and not the code guards a wrong statement in a document, and not a weakened test.
Reading a change means reading its changed lines. The list of files it touched shows where and not what, and the agent's account of it, in chat or in a commit message, comes from the author and leaves out what the author did not notice.
Write "Addressed, by the human's review", and quote their word for how much, since "most" guards less than "all" and the reader should see which it was.
The label shows how many areas rest on one person's attention, which stops holding when changes come faster than they can be read or a second person joins.
Before the user has said how much they read, you usually cannot know this. Give the status as it stands without the review, and say on the area's line that the question could move it.

**A mechanism counts for what it does, not for being there.**
An enforced one, which runs in a check or a gate without anyone having to remember it, counts from the day it was added.
One that depends on being followed counts only where the history shows it followed. Otherwise it is a written rule, and where it is the only thing in the way of a failure, the area is partial.
Look up when each was added and how many cases it has had, for the mechanisms table: looking at a mechanism does not tell you how much history is behind it.
A case is an occasion on which it had to act: a change through the gate, a commit through the hook, a task under the rule. The number of tests in a suite is not its cases.

**One finding can count in two areas.**
Each area is judged on all the evidence that bears on its failure, whichever area's probe turned it up.
Where agent permissions are set answers a probe about asking too much or too little and another about what an agent is able to do; it counts in both.
Write the evidence out once, under whichever area ranks higher in the report, and point to it from the other.
