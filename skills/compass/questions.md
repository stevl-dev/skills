# Questions

How to word the questions and put them to the user. Both paths ask this way: step 4 of `SKILL.md`, and step 1 of `new-project.md`, which says for its own path which questions come first.

## Wording

- Ask only what could change a status, or the order of the report. On the new-project path, read "status" as the group an area falls in.
- Word each question so that it can be answered from its own wording.
  The user may see only the question while answering, and not the table above it.
- Put the question itself first, as one plain sentence. After it, say what you found that makes you ask, if the question needs that, and end with the areas it settles, in brackets.
  A question that opens with area numbers and a finding makes the user read the references before they know what they are being asked.
  For example: "Does any agent run on this repository with no human in the session, such as on a schedule or in hosted checks? No workflow in the repository starts one. (Area 20, unattended runs)"
- Ask for one thing per question. A joined question tends to get half an answer.
- Ask in order of how much each question settles, most first.

## Asking

How you ask depends on the kind of answer a question needs.

- **Closed questions**, whose answer is one of a few, such as yes or no, all, most or some, or which of two documents wins, go through your question tool if you have one.
  Ask them in rounds of as many as the tool takes at once.
  Give the plausible answers as options, and keep them neutral: mark none as recommended, and word none as a fix. Either steers an answer that is the user's.
  Where a question lets the user pick several and "none of these" is a plausible answer, give it as an option of its own.
  A user who selects nothing has answered, but an empty selection can come back to you as no answer at all, and you cannot tell it from a question they passed over.
  If you have to put a question a second time, say that you are asking again and why. Otherwise the user meets the same question twice and cannot tell what became of their first answer.
- **Go-aheads** are asked first, in a prompt of their own, one question for each cause of a hold.
  Where several commands are held for the same thing, such as a download that every build starts with, ask once and list the commands the answer covers. The user is deciding whether to allow the cause, and it is one decision however many commands wait on it.
  Each question says what made you hold the commands and, as far as you can tell, what running them costs the user: a download, a long build, a wait.
  A user may refuse for a reason that has nothing to do with the hold, such as the time. Record a refusal as a refusal, and give a reason for it only if the user gave one.
  A command's result can change what you need to ask next, and go-aheads left at the end of a long list go unanswered.
  They get their own prompt so that they take no places in the first round: a user who answers one round should have been asked a full one.
- **Open questions**, whose answer is an account, such as what has gone wrong with agents so far, are asked one at a time in chat, each with a sentence of context.
  A list of options would put words in the user's mouth. If the answer is vague, ask once for a concrete case.
- **The user can stop after any round.** Say so with the first one.
  Whatever you did not get to goes in the report's not checked part, with "not asked" as the reason, so the user can see what another round would cover.

Without a question tool, ask in one message as a numbered list. More than about eight questions is too many there, so keep the ones that settle the most.
Put the go-aheads together after the numbered questions. A yes or no for each costs the user little, so they do not count toward the eight.

