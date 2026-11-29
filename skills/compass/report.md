# Report

What the report holds and what to ask, on the normal steps. `SKILL.md` sends you here in step 4; the new-project path has its own report.

Call each area by its number and name in `areas.md` everywhere: in the report, in the list for decision in step 5, and in the decision record.
The order of the table shows the ranking, so do not number its rows. Where one area has several things to decide, letter them under the area's number.
A second numbering leaves the user answering "item 9" about something the report called row 8 and the record calls area 10.

## Parts

The report has these parts, in this order.
The first two are what the user has to act on, so they come first. The rest is reference: it lets a reader check a status, and lets two runs be compared.

1. **Needs attention.** A table of the areas that are partial, missing, or unknown. One row each: area, status, the kind of work in which the failure would happen, finding.
   Order it by what the gap costs this project: first the areas where the failure has already happened, then the areas that stop an agent from checking its own work, then the rest.
   The commit history, the project's own written account of an incident, and the user's answer all count as showing that a failure happened. Say which you are relying on, and whether you found the change itself.
   A failure the project has since put something in the way of counts only for what that leaves open. It shows the project dealing with the problem, not living with it.
   One instance puts one area in the first group: the area whose failure it most plainly is. Any other area it bears on keeps its status, names that row, and is ranked on what else it has.
   One bad change that fills four rows reads as four failures.
2. **Questions.** Each question and go-ahead in the words you asked it, and the area it settles, with the answer in the user's words once it comes back. See below.
   Do not shorten either. The answer was given to those words, and a reader shown a shorter form cannot tell what the user was answering.
3. **Details.** For each partial or missing area, a few lines: where you looked, what you found with paths or commits and sample sizes, and why it matters in this project.
   For each unknown area: what the repository did show, what is missing, and which question settles it. The answer should be able to settle the status without probing again.
4. **Recorded decisions.** For each: what was decided, where it is recorded, what it costs, and the status it leaves the area in.
   An area that is partial only by a recorded decision appears here and not in the table, since there is nothing new to decide.
5. **Addressed.** A line for each area: what stands in the way of the failure, what you verified yourself and on what sample, what you are taking from a mechanism merely being there, and any exceptions.
   An addressed area with a gap stays here, with the gap named. The gap still goes up for decision in step 5.
   This is the only place a reader can see how much an "addressed" rests on. If a question you are asking could still move the status, say so.
6. **Does not apply.** The areas the profile rules out, each with the fact that rules it out. A single probe the profile rules out goes here too.
7. **Not checked.** Every probe you did not answer, by area, with the reason. A probe the report leaves out reads as a pass.
   The reason is one of three: a rule forbids it or makes it wait for the user's go-ahead, only the user can answer and you did not ask, or it is too large for this session.
   If none of those holds and the check is a search or a file read, do it instead of listing it.
   This matters most where a status rests on it: "only review guards this rule" tells the user less than the same sentence followed by whether the rule holds in the code today.
8. **Mechanisms.** A table from the first of your two lists, one row for each mechanism a status rests on:
   what it is, when it was added, how many cases it has had, whether it is enforced or only written, and which areas rest on it.
   A status that rests on a mechanism missing from this table rests on something whose age you did not look up.
9. **Profile.** The facts from step 2, with each guess marked as one.
10. **How it was run.** Each check you ran, with its result, its timing, whether it reused earlier results, and whether its network use was established.
    Each command you held for the user's go-ahead. That the version-control status did not move.
11. **Coverage.** A small table: for each area, how many probes it has and how many you answered, asked, did not check, and left out because the profile rules them out.
    To get the counts, go down `areas.md` one probe at a time and find where each one landed.
    The probes missing from a report are the ones its writer was not thinking about, so rereading the report does not find them. Counting does.
    Do the count before you write any of the report, although it comes last. A probe it turns up can change a row or add a question, and those are the first things you write.
    A probe you answered only in part counts as not checked. The last two counts are the probes that parts 7 and 6 list for the area, so set them side by side before you send.
    A table that disagrees with those parts was counted from memory.

Keep proposals out of every part.

## What to ask

Ask for the profile facts you could not infer, the `[ask]` probes, the go-ahead for any command you held, and what has gone wrong with agents on this project so far.
That last answer ranks the report better than anything you can infer.

Word and put them as [questions.md](questions.md) says.

## After the answers

As answers come back, run anything the user agreed to.
When the questions are done, update the report file. In chat, restate only the rows whose status, exceptions, or finding changed, and re-order the table if the user's account of what went wrong changes the ranking.
A go-ahead that got no answer is a no. The command stays under not checked.
Where a status now rests on the user's account and on nothing in the repository, say so beside it, and check that the answer speaks to the failure the area names.
"Everything shipped" says the outcomes are fine; it does not say anyone can tell whether the setup is why.
An answer that bears on several areas counts in each of them, like any other finding.
For the account of what has gone wrong, go down the "Goes wrong" lines and write beside the answer, in the questions part, each area you counted it in. Filed under one area, it leaves the others looking sound.
When an answer moves a status, tell the user in chat, in a line, what you took it to mean, such as "I am taking 'most' to mean most of the changed code".
An answer that can be read two ways tends to get the reading that settles most, and a user who does not open the file never sees which reading you took.
An answer that shows the question was not understood settles nothing. Put the question once more in plainer words, and leave the status unknown if that does not settle it.
