# Areas

Each area names what goes wrong, when it applies, and the probes that test for it.
Probes are questions to answer as a newcomer to the repository. Tags say how: `[repo]`, `[run]`, `[history]`, `[env]`, `[ask]`.
The probes are a starting set. Follow up on anything they turn over.
The status of an area is judged against its "Goes wrong" line, as `status.md` describes, not by counting probes.
Where that line names more than one failure, each is judged separately.
A finding that bears on the failure of two areas counts in both.

## 1. Feedback loop

**Goes wrong:** the agent cannot build, run, or observe the product, so it works blind and reports work it never exercised.
**Applies when:** always.

- `[repo]` From the entry files alone, can you find the commands to install, build, run the checks, and start the product?
- `[run]` Do the documented checks run from the current checkout, and give the same result twice?
- `[repo]` `[history]` Read how a check reports a failure: in its source, its own tests, or a recent failed run. Does the message name the place and the cause?
- `[run]` How long does the fastest useful check take, and the full set? Is there a narrower check for one file or module?
- `[repo]` Can an agent observe runtime behaviour (logs, rendered UI, stored data) without a human relaying it?

## 2. Durable intent

**Goes wrong:** what the product is meant to do lives in conversations and in the code, so it is lost, duplicated, or contradicted.
**Applies when:** always.

- `[repo]` Is there a statement of what the product is for and who uses it, good enough to judge an outcome and not only the wording of a task?
- `[repo]` Pick two user-visible behaviours. For each, is there one place apart from the code that says what it should do?
- `[repo]` Where a behaviour is described in more than one place, is it stated which one wins?
- `[repo]` Find a recent non-obvious decision. Is the reason recorded, along with what was rejected?

## 3. Task shaping

**Goes wrong:** work reaches an agent without a checkable end condition, or too large to finish in one session.
**Applies when:** always.

- `[repo]` `[ask]` In what form does a piece of work reach an agent? Is that form written down anywhere?
- `[repo]` Does a task state how to tell it is done, in a way that can be checked?
- `[repo]` Does a task state what is out of scope?
- `[ask]` Do tasks usually finish within one session?
- `[repo]` `[ask]` What happens to a task that does not finish in one session?
- `[history]` Do changes mix unrelated work?

## 4. State and continuity

**Goes wrong:** a new session does not know what is in progress, what was tried, or what was put off.
**Applies when:** always; lighter when all work fits in a single session.

- `[repo]` Starting cold, can you tell which work is in progress and what state each piece is in?
- `[repo]` For an unfinished task, are its open questions, assumptions, and failed approaches recorded?
- `[repo]` When a task closes, where does the work it deferred go? Find an example.
- `[repo]` Can you tell live work from abandoned work (old branches, stale notes, half-finished directories)?
- `[repo]` Within a long session, is task state kept somewhere that survives the conversation being summarised?

## 5. Consistency and drift

**Goes wrong:** code, specifications, tests, and documentation stop agreeing, and nothing notices.
**Applies when:** always.

- `[repo]` Sample three statements about behaviour, each from a different document. Does the code agree with each?
- `[repo]` Do the setup instructions describe the present system: do the commands and paths they name exist?
- `[repo]` Do tests assert behaviour that the intent states, or do they mirror the implementation?
- `[repo]` Are conventions written down, and are they checked mechanically or left to habit?
- `[repo]` `[run]` Does anything detect unused or duplicated code?
- `[repo]` If the same domain logic exists in more than one language or host, what keeps the copies in agreement?

## 6. Design coherence

**Goes wrong:** changes that are each reasonable add up to a structure nobody chose.
**Applies when:** the codebase has more than a handful of modules.

- `[repo]` Is the intended structure written down: the parts, and what may depend on what?
- `[repo]` Is any of that structure enforced?
- `[repo]` `[history]` Find the two parts of the codebase added most recently: modules, packages, or feature directories. Pick one thing both have to deal with, such as reporting an error, validating input, or reaching stored data. Do they do it the same way, and could a newcomer have found out that this is the way to do it here?
- `[repo]` `[ask]` Is there a point at which the structure is looked at as a whole, and does someone own it?

## 7. Change traceability

**Goes wrong:** a change cannot be tied to why it was made, or is too large or mixed to review.
**Applies when:** always; heavier with more than one reviewer or a release history.

- `[history]` Take five recent changes. Can each be traced to the task or decision behind it?
- `[history]` When behaviour changed, did the specification, tests, and user-facing docs change with it?
- `[history]` `[ask]` Does a change point the reviewer at the decisions that need human judgment?
- `[history]` How large is a typical change, and how large are the largest of the recent ones? Could whoever reviews changes here have read the largest in full? Judge by the largest: a small typical change says nothing about them.
- `[history]` Is it recorded which agent, model, or guidance produced a change?

## 8. Code legibility and boundaries

**Goes wrong:** the agent changes the code it found and misses the rest, edits what was not its to change, or fills a gap in what it knows with a guess.
**Applies when:** always.

- `[repo]` Can you find the code behind a named feature within a few searches? Are there files too large to hold in view?
- `[repo]` Pick one behaviour and follow it through the code. Is any of it decided somewhere a search from the feature's name does not lead, such as generated code, wiring done at run time, or configuration kept elsewhere?
- `[repo]` Can you discover what must not be edited or changed freely: generated files, vendored code, public interfaces, areas owned by someone else?
- `[repo]` Does anything tell an agent what to do when it is uncertain, and how to check the installed version of a library before relying on memory?

## 9. Autonomy

**Goes wrong:** the agent proceeds where it should have asked, stops where it could have decided, or says work is done when it is not.
**Applies when:** always.

- `[repo]` Is it stated what an agent may do unasked and what needs a human (committing, pushing, deploying, adding dependencies, changing schemas)?
- `[repo]` `[env]` Do routine safe commands run without a permission prompt, and do risky ones still prompt? Is that set in the repository or per user?
- `[repo]` Is there a standard for reporting completion: what must be true, and shown, before work is called done?
- `[ask]` How often does the agent stop for something it could have decided?
- `[ask]` How often does the agent go ahead on something it should have raised?

## 10. Risk and reversibility

**Goes wrong:** a change that cannot be undone by reverting code gets the same treatment as one that can.
**Applies when:** the project has persisted data, a wire or file format, a public interface, or released versions.

- `[repo]` Are the irreversible surfaces named?
- `[repo]` Do changes to them get different treatment from ordinary changes?
- `[repo]` Is the current release stage stated, and are the compatibility rules tied to it?

## 11. Verification

**Goes wrong:** passing checks are taken as proof of correct behaviour when they cover less, or prove less, than assumed.
**Applies when:** always.

- `[repo]` What do the checks leave out (ignored paths, skipped tests, uncovered hosts)? Is that visible to someone reading a passing result?
- `[repo]` Would anyone notice a check being weakened: a test skipped, an assertion loosened, a lint rule suppressed?
- `[repo]` `[ask]` Is review independent of the author, with access to the intent and not only the diff?
- `[repo]` Is there a way to verify behaviour that the automated checks cannot, and a record of what was verified for a change?
- `[repo]` `[history]` Find a defect that was fixed. Did the fix leave behind a test, a rule, or a specification change?
- `[repo]` Does review feedback that keeps recurring get turned into a recorded constraint?

## 12. Human understanding

**Goes wrong:** the human who is accountable for the system can no longer explain it or judge what they approve.
**Applies when:** a human is accountable for what ships.

- `[ask]` Without looking, could you say what the main parts of the system are and what each is responsible for? This is about the parts, not the code inside them.
- `[repo]` Is there an overview written for humans, and does it match the code?
- `[ask]` How much of the code agents change do you read yourself before it lands? This is about the changed lines, not the list of files touched or the agent's account of the change in chat or in a commit message.
- `[ask]` How much of the other files agents change, such as documents, plans and guidance, do you read before they land?
- `[ask]` What do you look at when you approve a change?
- `[repo]` Does anything reduce what the human has to read, without hiding what needs their judgment?

## 13. Collaboration and concurrency

**Goes wrong:** people or agents working at the same time collide, in files, in shared resources, or in assumptions.
**Applies when:** more than one human, or more than one agent session at a time.

- `[repo]` Can two agents work at once without sharing a working tree, ports, a database, or caches?
- `[repo]` Can you see who or what is working on which area?
- `[repo]` Are checks run on the combined result, and not only on each branch alone?
- `[repo]` `[ask]` When a human and an agent both shaped a decision, is it recorded who owns it?
- `[ask]` Where does work wait for human attention, and for how long?

## 14. Safety and trust

**Goes wrong:** the agent can do more than the work needs, and nothing but a request stands in the way.
**Applies when:** always.

- `[repo]` `[env]` What can an agent do by default: which files, which commands, network, credentials? Is that narrower than what the user can do?
- `[repo]` `[env]` Which rules are enforced by a mechanism, and which are only asked for? Can the mechanism be bypassed?
- `[repo]` Are secrets reachable from the working tree, and does anything stop them entering the repository or the agent's context?
- `[repo]` `[history]` What stands between an agent and adding a dependency that is unnecessary, unmaintained, or not the package it appears to be? Find the last one that was added and see what happened.
- `[repo]` Can the code that gets installed change without a change in the repository that someone would see?
- `[repo]` `[env]` Find a kind of work here in which an agent reads text the project did not write, such as fetched pages, release notes, or issue comments. If that text contained an instruction, what would stand between it and the agent acting on it?
- `[ask]` Is it known what code and data may be sent to model providers?
- `[ask]` Is it known whether licence constraints apply to generated code?

## 15. Guidance system

**Goes wrong:** the guidance for agents goes stale, contradicts itself, does not reach the task it applies to, or costs more context than it earns.
**Applies when:** the project has any guidance for agents.

- `[repo]` List the guidance files and their total size. How much of it is loaded into every session, and how much of that applies to every task?
- `[repo]` Is there a route from the kind of task to the guidance that applies to it?
- `[repo]` Does anything check that the guidance refers only to things that still exist?
- `[repo]` Take the three rules an agent most needs to get right, such as how changes are committed, which checks to run, and what needs a human. Search all the guidance for other statements on each. Do they agree?
- `[repo]` Does each rule carry its reason, so that it can be retired when the reason goes?
- `[repo]` `[history]` Is there a way rules get added and removed, and any evidence that rules are followed?
- `[history]` Is the guidance growing without being pruned?
- `[repo]` Is the guidance tied to one tool or one model where more than one is in use?

## 16. Effectiveness and cost

**Goes wrong:** nobody can tell whether the setup helps, and its overhead grows regardless.
**Applies when:** always; heavier as process accumulates.

- `[repo]` `[ask]` Is there any measure of whether the setup improves outcomes, such as defects that escaped, rework, or review time?
- `[repo]` Does the process scale with the size and risk of a change? Is there a light path for a trivial one?
- `[ask]` Is the spend known (tokens, wall-clock time of checks, human hours)?
- `[ask]` Is the choice of model deliberate?

## 17. Reproducible environment

**Goes wrong:** the working setup exists on one machine, in installed tools, running services, local data, credentials, and agent settings, so a fresh checkout, a hosted runner, or a new contributor cannot get to a working state without a human.
**Applies when:** always; heavier when agents run anywhere other than one person's machine.

- `[repo]` `[env]` List what the checks and the product need that a fresh checkout would not have: tools installed outside the project, running services, local data, environment files, credentials. Does the repository say how each is obtained?
- `[repo]` Can a newcomer tell which versions of the language and tools the project expects, and would they find out if theirs differed?
- `[repo]` `[history]` Is there anywhere other than one person's machine where the setup is built from the repository alone and the checks are run? Do they pass there?
- `[repo]` `[env]` What does an agent on this machine have that a second person's agent would not: permissions, connected tools, instructions, things it has been taught?
- `[history]` `[ask]` When was the setup last done from nothing, on a new machine or by a new contributor? Did it work as written?

## 18. Standing qualities

**Goes wrong:** a quality the product has to keep whatever the task, such as security, performance, accessibility, privacy, or running cost, is stated nowhere or measured by nothing, so each change is right for its task and the quality wears away.
**Applies when:** always; heavier when the product has users other than its authors, or handles other people's data.

- `[repo]` Can a newcomer find out which qualities this product has to keep whatever the task?
- `[repo]` `[run]` For each quality the project names, would a change that made it worse show anywhere before a user met it?
- `[repo]` `[history]` Take one such quality. If the project names none, take the one this kind of product most plainly needs. Find a recent change that could have affected it. Did the task, the checks, or the review look at it?
- `[history]` Has one of these qualities slipped before? What noticed, and how long after?
- `[ask]` Apart from doing what it is meant to do, which quality of the product would do the most harm if it got worse unnoticed? Correct behaviour is what area 11 judges, and an answer that names it leaves this area with nothing of its own to sample.

## 19. Reach beyond the repository

**Goes wrong:** what the work needs is kept where the agent cannot read it, so a human relays it or the agent guesses.
**Applies when:** the work regularly depends on something kept outside the repository: a tracker, a design source, hosted checks, a deployed product, another repository, or a service the project does not own.

- `[repo]` `[history]` Take three recent changes. For each, what did the work need that is not in the repository: the task itself, a design, a discussion, the interface of another codebase?
- `[env]` `[ask]` For each such source, can an agent read it itself, or does a human copy it in?
- `[repo]` `[ask]` When a check fails somewhere other than the agent's machine, can the agent read the failure itself?
- `[repo]` `[ask]` When the running product fails, how does the report reach an agent?
- `[repo]` Where a change here has to match something in another repository or service, can the agent see the other side, and would anything notice the two no longer agreeing?

## 20. Unattended runs

**Goes wrong:** an agent runs with nobody watching: anyone able to write the text that starts it can direct it, it holds more than the run needs, and nobody notices when it fails or does the wrong thing.
**Applies when:** any agent runs with no human in the session: on a schedule, in hosted checks, or in response to an event such as a new issue or message.

- `[repo]` `[env]` List the agent runs that happen with no human in the session. What starts each one, and who is able to cause that?
- `[repo]` `[env]` For each, what can it do: which credentials does it hold, and what can it write to? Is that narrower than what a person on the project can do?
- `[repo]` Does text the project did not write, such as an issue, a comment, or a change proposed from outside, reach a run's instructions? If that text contained an instruction, what would stand between it and the run acting on it?
- `[repo]` `[history]` Does a human see what a run produced before it takes effect: before it lands, is posted, or is sent?
- `[repo]` Can you find the instructions each run follows, and would a change to them be seen like any other change?
- `[history]` `[ask]` When a run fails, or stops running at all, who finds out, and how? Find the last time it happened.
