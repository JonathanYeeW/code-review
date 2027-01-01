# Core Product Flow — A Pull Request Handed Over to a Final Approval

**Created:** 2026-11-06
**Updated:** 2027-01-01
**Context:** Starts when the user hands the reviewer a pull request. Ends when the user gives the go or the no-go, and the pull request moves on to its harvest.

## Summary

This flow is Phase 2 of `cpf_code-review.md`, in detail, seen from the user's side. The reviewer reads the pull request three times, or once when asked, with one more read by another maker's model where an amendment names one, and writes one review, the user processes it and says to post it, and the author responds until the user approves. Read it before handing over a pull request. The steps are `../procedures/sop_review-a-pr.md`.

## Flow at a Glance

```
PHASE 1: READ (the reviewer, alone)

  1. The user hands over a pull request
  2. The reviewer loads what it knows, and writes a brief
  3. Three independent reads, or one
       → an amendment names another maker's model: read D beside them, at a first review
  4. Every claim checked before it's written down
       → a check that can't run here: a Question, or named for the user

        ~~~~~~~~ handoff to the orchestrator ~~~~~~~~

PHASE 2: WRITE (the orchestrator, alone)

  5. Each finding held to one test
       → a problem this change didn't cause or alter: named for the user
       → a claim that doesn't hold, or a finding that fails the test: dropped
  6. One review written, every Call left to the author

        ~~~~~~~~ handoff to the user ~~~~~~~~

PHASE 3: PROCESS (the user)

  7. "The review is ready. Process it?"
  8. What the pull request does, until the user understands it
  9. The Calls, acknowledged as real and correct
  10. "Calls are right, post it"
       → not now: nothing is posted
       → Ball: the author

        ~~~~~~~~ handoff to the pull request's author ~~~~~~~~

PHASE 4: RE-REVIEW (the author, then the reviewer, then the user)

  11. The author pushes, and the user says re-review
  12. The push is checked like a new diff
  13. The threads are worked through
        → the code meets its comment: resolved
        → it doesn't, or only an answer came: a reply, and it stays open
  14. The user processes the re-review and says to post it
       → loops 11–14 until the reviewer thinks it's good to go, or a manager stops it after one

        ~~~~~~~~ handoff to the user ~~~~~~~~

PHASE 5: APPROVE (the user)

  15. The user gives the go or the no-go
        → merged first: the reviewer checks what merged, and says what it leaves out
```

**Every stop ends with a ball line,** saying who has the ball and what for, and updates the review's row in `local/ledger.md`, committed in `local/`'s own repository. A manager's hold on its own commits doesn't reach `local/`, which is never pushed. `review status` reads the ledger back and says what's waiting on whom. The reviewer never messages another session. When the author is a session, the user tells it.

---

## Phase 1: Read

The reviewer works alone, and changes nothing that anyone else can see.

**Step 1: The user hands over a pull request.** They say `review this PR <link>`.

**Step 2: The reviewer loads what it knows, and writes a brief.** It starts from what's changing and works outward, using each README as an index and opening only what it needs.

- **What's changing:** the pull request and its ticket, since a recorded decision is a product call already made. The plan's lines are compared with the decisions, and any that differ are named in the brief.
- **What's known:** the product's docs, the coding standards and the system knowledge for the areas the pull request touches, and any References row that covers this repository. The reviewer reads the short-term standards in full, and the brief carries the ones that bear on this change.
- **The brief** names the ticket and where its decisions are written, every other record a comment may quote, such as another ticket's plan, added when a comment comes to quote it, which the comment then names as its source, each document opened and each skipped, with why, and any check left out because it can't read the change. It names each doc whole, never some of its lines for a read to open. A folder is skipped only once a search finds nothing in it about the change's subject. For every changed file it names a read that opens it in full, and the same for what the change rests on outside the diff: the ticket's plan, the output of a run the pull request records, and anything that draws or copies what changed, such as a design lab. What's outside the repository, the description aside, is named by its live path, never copied, and read again at each round and before each post. The reviewer writes two files beside it before the reads start: the pull request's description, written at the head and again at each re-review, and the reads' instructions, which each read's prompt names instead of pasting them. It also gives the reads a folder with no spaces in its path for anything they run, and never sends them into the user's checkout, even to read. It names the only files in the review's folder a read may open, by full path, each opened to see that it isn't empty, at every re-review too. Every read starts from it, the user sees it at step 9, and each re-review adds the decisions made since.

**Step 3: Three independent reads, or one.** Each read has its own copy of the code, from a fresh clone when there's no checkout to use, and sees nothing of the others' work, because separate reads find different things. The reviewer runs the whole suite once while they work, from a script it writes, with each command written out and any package the brief keeps out of the checks left out of each by name, runs every check even after one fails, reads the first failure before the rest, and notes the runtime's version, and the reads don't see its results. Each read runs whatever its own trials need and reads the diff in the order the code runs, checking that every claim in the description holds, its Terms included. A read opens every doc the brief names, in full, and lists any it didn't.

Each read starts from a different side, the data, the screen or what the team runs, and still covers the whole diff. One read runs in place of three only when the user, or a manager standing in for them, asks for it with the pull request, by naming one of the three sides. It starts from that side, still covers the whole diff, and the body and the approval name the two sides no read started from. The review's ledger row names its side, which a restart after "Not now" and a later session take as the ask, unless the restart asks for three reads or names another side. An ask that doesn't name one of the three sides, or comes once the reads have started, isn't that: three run, and the reviewer says so. The read from the screen tries several things at once and in every order. The one from what the team runs takes out each new guard, to see whether a test notices. With no screen, or in a repository of procedures, the reads run the change the way its caller does, including right after the merge, before anything it calls is built. When a pull request changes only documents of another kind, the three sides are the facts, each held to the code, the settings, the live thing or the other documents it describes, the person following the document, and how a change to it lands and who relies on it.

**Read D.** Where an amendment names a model from another maker, a fourth read runs beside the three, or beside the one, started in the same message as they are, at a first review only: a re-review keeps its one fresh read. It's given the same brief, description and instructions, covers the whole diff from no fixed side, and has its own copy of the code. The amendment says how it runs on this machine. Its findings are combined like the others, and it isn't sent back, since it keeps nothing between runs. With no such amendment it doesn't run, and with none, or if it fails, the body says read D didn't run, and why.

**Step 4: Every claim checked before it's written down.** A wrong comment costs the user a read, and it can be applied by someone who trusts it.

- A claim about what the product does, the description's included, is traced from where the person starts, not from the line it sits on, through to what decides it. A test is followed to its last step, and a library through the app that hosts it and each platform's own part. A claim that two things give the same result is tried where they could differ. A claim that something never or only happens, that nothing else does it, or that there's no way out is tried on every way in and every other control on the screen, in code the change doesn't touch too, and in the tools it runs with, read from those tools' own code and logs. A claim about what a tool or library does, such as what a call writes, is read in its source or schema, and a claim that rests on a rule, an exception included, is read in the rule's whole text: whom it binds and what it's there for. A claim about what a document's line says or why, a reason a suggested line gives included, is read with the lines beside it and held to every other line of the document it's in, and a line taken from a general list, such as a package's needs for every meeting, is tried on the one case it's written for. A reason a reply relays from the user or a manager is such a claim, read before the reply carries it, and one its source contradicts goes back to whoever ruled first. The cases come from what defines them, never from samples the read picks: every kind a grammar, a schema or a list of routes names, every way off a screen while it saves, and today set to each day of the week for a test that picks a day or depends on today. A claim that the change refuses nothing it used to accept is tried by running the old code and the new over the same made-up inputs. How I checked says which kinds weren't tried, and so does the read's file for a claim that held.
- A claim about what someone sees or hears is checked in the running thing, such as a live page opened in a browser, not worked out from its code. When any claim can only be tried in a stand-in, such as a rehearsal script or saved markup, what the stand-in supplies that the real thing wouldn't is checked and said. A claim or a number about a run, such as a wait, a count or what a recording shows, a suggested wording's included, is read from that run's logs, pictures and recordings, a time from the log's timestamps, and a frame a second pulled from a recording a read can't watch. So are a reason a recorded decision or the brief gives for how a run behaves, and the commit a run is said to be at, which is the one its record names. What the record doesn't show is worded as not recorded, and asked as a Question, never as not done. A figure worked out from a layout says what it assumes until a picture of the real thing checks it. What can't be opened or stood in for is a Question.
- A claim that code can change safely, and any code or command a finding recommends, is tried in the read's copy, then undone. One that fails is fixed or dropped. A claim that each piece of a guard or check is needed, the change's or a suggestion's, names each piece in How I checked and takes each out alone, tries it reordered where its order could matter, such as an index's two fields checked by a test that ignores key order, and a check narrowed from a looser one, such as a wildcard made exact, is run against what the looser one matched in the last run's record. A trial changes nothing others share and messages no one. It's kept as a diff file in the folder the brief gives, and undone with `git checkout -- <path>` and any new file deleted, never with `git stash`, which every worktree of a repository shares. An outside tool is tried only on a process the read started, by its id, with an address named and a hard stop set, never by listing other processes' environments. A read reports only to whoever started it, or by the route its amendment names, and never messages a session.
- What can't be checked here, such as an end-to-end test that needs the user's device, becomes a Question, or is named for the user.

---

## Phase 2: Write

This phase decides how long the review is. Reads find everything they can, and the orchestrator decides what's worth the author's time.

**Step 5: Each finding is held to one test.** The orchestrator first lists the ticket's record folder again, as the brief names it, and adds to the brief each run that has landed there since the brief was written, a run it said hadn't happened included: a finding written against that run's absence is checked again against the run's record. Then it sends each read but read D that left a doc on the brief's list unopened, or opened it in part, back once to open it in full and read the diff against it. A read sent back gives its second pass in its reply as well as in its file. A finding that reaches the reviewer only in a reply auto mode marked with a warning, or only as a blocked hand-back, is kept only once the reviewer traces it in the code itself. A write auto mode refuses isn't reworded or rerouted to get past it. What it was for is told to the user, or a manager standing in, who may allow it or skip that read by naming it, as step 6 says, and step 9's line on what was opened and skipped and the approval name it as not run. Then it reads the diff itself against any doc that no read opened in full, and names those docs at step 9. It lists every finding in the reads' files, and before the review is written marks each one kept, merged into another, named for the user, or dropped, with the rule that drops it. "Unlikely", "no worse than before" and "the change works around it" aren't rules. Then each finding's kind is set:

- A finding that contradicts a recorded decision is a Call that names the decision, never a Fix. When the decision was made with this case in view and its reason still holds, the finding is dropped instead. A note that something was found and left alone isn't a decision. Where the code is right and the recorded decision is worded too narrowly, the Call recommends rewording the decision.
- A finding the code answers, but someone has to accept, such as a cost the change leaves behind, is a Call. Naming the cost meets the test. A Question is only something the reviewer couldn't find out.
- Anything held only in short-term memory is a Nit or a Question, never a Fix or a Call.
- A comment that applies a rule names it and quotes the line, or, where the posts must name nothing private (step 10) and the rule is from the install, names it and says it in the comment's own words.

Then it goes out only if its claim still holds when checked again, and one of these is true.

- Code this pull request wrote has a defect, however rare, for anyone who depends on it: the person using the product, a client or caller, whoever runs it, or its security. That holds even if something similar existed before.
- It falls short of what the pull request's description says it does, including its summary.
- A check the reviewer or a read ran fails.
- It breaks a long-term standard about what the code does.
- It leaves a document the install points to, a comment or a test name wrong. A line true in only one state is wrong unless it names the state. One that's only incomplete doesn't meet this.
- It would lead the next person to change this code into a bug. A name that could be better isn't enough.


The number of reads that found a Fix or Call doesn't decide whether it goes out. Everything else is dropped, with three exceptions: every Nit that holds, a Question that bears on the test, and one Fix listing the tests a standard says new behavior should have. A Question about checks lists every folder or suite it covers, from the repository, not from memory. That includes each run the repository asks for before a merge, and the run the change rests on, such as a new index's first build on a real database. When a recorded decision puts a run after the merge, ask for it anyway if there's a way to run it sooner that the decision didn't consider and turn down. The Question names that way, and anything shared it would change, such as a staging database. Dropped findings, and problems this change didn't cause, are listed for the user at step 9. An older problem is held to the test as if this pull request wrote it when the change alters what the problem does, such as a failure that was loud and is now silent, or one that now reaches more people. A code comment or document line that's wrong, in a file the change edits or where the change's own run, such as its tests or its E2E record, shows it wrong, is held to the test too, and its comment recommends fixing it in this pull request. A line in the system knowledge that the change shows is wrong or out of date is listed at step 9 too, since it isn't the author's to answer, and is left for the harvest.

**Step 6: One review written, every Call left to the author.** It follows `writing-styles/review-comments/`: a body that opens with a whiteboard paragraph in the reviewer's own words, from the code it read, never the description's, and one comment per finding. The body says something hasn't happened, or isn't anywhere, only if someone looked, at the head reviewed: a brief or a manager saying a run hasn't happened is read in the ticket's record first. A Question always gets its own thread, on the nearest changed line. So does a finding about the description. Comments go in the order the person meets the changes, then the ones they never see, such as tests and docs, and each goes on a line inside the diff's hunks.

First, the reviewer lists the ticket's record folder again, as step 5 does, and checks the branch's head on GitHub: if it moved since the reads, the review is read once against the new head as step 10 does before the post, every comment's line checked again and the body naming both commits. A head that moves after that is named at step 7. Then a fresh read, which saw none of the reads, checks every statement in the body, and lists every sentence of the description, its Terms included, with held or not and why, with each Call's options applied one at a time. It applies each of the review's own suggestions as the author would, a remedy a Question names or points to and a Call's options included, and checks it against everything it reaches: every state (a blank setting, a flag left from earlier, and an older check beside it taken out), whatever does the same job beside it, what the thing it changes already did, every case of what it describes, the finished text it lands in, read the way its reader meets it as the list below says, each word of the old line it drops, a procedure, a command or a test flow from its first step to its end (what has to be in place before it and what to do until it is, what it prints and leaves behind, and whatever later runs on that), the failure of anything it adds, everything that reads what it changes, each word that widens a claim, every other line that says the old thing, the pull request's description and copies outside the repository included, the tests and coverage entries the repository asks for when behavior is added, and any test runs in progress that it would make start over. What has to change with a suggestion is worked out for each comment by itself. Each line it makes wrong is given its finished words, never only its place or a short form, and a copy the repository keeps word for word with it, such as a flow's copy of a procedure's rule, found from the repository's own rules on copies, is given the whole sentence. A Call's option names what it keeps, and is held to what already decides its shape: the long-term standards, such as one on what a function does, the product file's rules, and the holds and runs another Call's options already need. The fresh read takes each suggestion's cases from what defines them, never from the comment or the finding: every step that adds to a time or a count the suggestion gives, at its longest, every order saves can land in, every event that changes a count or a queue or replaces what the code reads while it runs, one already past when a listener is added included, every place a guard applies, found by searching the code, and everything its scope words take in. A false line that isn't needed comes out, instead of gaining its exceptions, and a comment whose wording turns on one word says which. Under each suggestion, `read-suggestions.md` lists what it was tried against, a line for each kind, with "none" where a kind doesn't apply:

- each state the code runs in, and each other comment that changes what it describes
- for wording: its finished text read alone, as a sentence; each "such", "it" or "this" for what it now points back to; the sentence and paragraph it lands in, with every other suggestion there applied; Markdown rendered, such as by `gh api markdown` once the text has had step 10's search where the posts must name nothing private; and a shell block pasted into an interactive shell, such as `zsh -fi`, not only run as a script
- for words that name a commit, a count or a time: the next push, and every other suggestion of the round applied
- for a code comment it writes: the repository's standard for comments, and the file's width
- for behavior it adds, a Call's option included: each test and coverage entry the repository asks for, each traced to the code that decides each clause of the entry, and a test at each place a shared rule it adds applies
- for each Call option, applied alone: what already decides its shape, as above, and each of the review's comments and each line of the code, docs and description it makes false, with the finished words that replace them
- for each older copy it names: the words that replace it
- for a suggestion to a procedure: each step after it, on a first run and on a later one; each kind of session that loads it, with the tool or session it names missing; each write the step makes; and each git command it adds, run on a branch made for the trial and deleted after
- for a section of a document it names: the document that holds it, and what else that section lists

The fresh read tries again a suggestion with any of these missing. Code the fresh read offers is tried on inputs its own example doesn't show, and the reviewer adds the same list under each fix in `read-suggestions.md`. Then one more fresh read, as above, tries only the fixed suggestions, listed by comment in `fixes.md`, with `review.json` and not `read-suggestions.md` among the files it may open, and writes `read-fixes.md`. The reviewer checks what it finds as this paragraph says, and nothing reads the review a third time before the post. With nothing fixed, it doesn't run. Only the user, or a manager standing in for them, can skip either read, and only by naming it: a yes to the wording, or a cap on the reads, isn't that, and the reviewer runs it and says so. The author may apply a suggestion on trust, so a wrong one costs more than a wrong finding. When several comments that go out change one paragraph, or one line of the description, the first gives the whole finished text, and the others point to it. Every Call is left to the author, with the reviewer's recommendation labeled as the reviewer's, such as "The reviewer's recommendation, not decided by Sam."

---

## Phase 3: Process

The user's name goes on the review, so they understand it before it's posted. They aren't asked to decide anything in it.

**Where a manager stands in for the user,** running the ticket with the reviewer as its agent, that reviewer runs every phase, keeps the ledger and makes the writes. Every gate but the go is the manager's: it may take the walk in one message, skip a gate, stop re-reviewing after one with threads left open, or answer one in advance, and the reviewer's report says which. It's shown every comment and reply in full, in one place, since it rules on each: in the message if its brief asks for that, and otherwise in a file it can open, rendered from `review.json`, with a line per comment in the message in place of Phase 4 step 2's titles. When it says to post nothing new, every post waits, a correction to the review's own suggestion included. A Question the manager settles itself is resolved, with a reply that says it was the manager's ruling. A finding it overrules before the post goes out the same way: posted, with a reply opening "Overruled by the manager:" and its ruling, and resolved. A ruling the reviewer has seen fail, such as an option the comment's own check already showed breaking, goes back to the manager, with what failed, before the post, and goes out as the manager rules then. A reply that relays a ruling gives the ruling alone as the manager's, and marks anything the reviewer adds as its own, such as "The reviewer adds:". The go is still the user's own, and the manager sends the approval on it. The harvest runs when the manager says the pull request has merged, and a change to a long-term standard waits for its word, which the harvest's note asks for.

**Step 7: "The review is ready. Process it?"** The review waits for the user, who may be away when it's done.

**Step 8: What the pull request is for, until the user understands it.** The reviewer shows the body's whiteboard paragraph, and the user says it's understood, or asks until it is. Every walk, in a re-review and at the approval too, opens with that paragraph, so a user coming back cold knows what the review is about.

**Step 9: The Calls, acknowledged as real and correct.** Each Call comes with the problem as the reviewer sees it, the decision the author has to make, the reviewer's recommendation and the alternative. The user isn't choosing, since the author decides. They're confirming each Call is real and correct, because a Call can block a pull request. Then, in a line each: the counts, read from the review as written, with the title of each Fix and Question; any outside fact the pull request or a Fix rests on, such as a dependency's version range, with what the reads checked it against; what was opened and skipped; what this change didn't cause, each with where it's recorded, or that it isn't, once the repository's issues or the user's tickets have been searched, and whether every case was looked for or only what the reads came across; and each dropped finding, with the rule that dropped it.

**Step 10: "Calls are right, post it."** Or the user names a Call that's wrong, which is rewritten or dropped and shown again, a dropped finding to bring back, or says not now, which posts nothing. Just before it posts, the reviewer fetches the description and the head again, reads the ticket's decisions and lists its record folder, and corrects any comment that something changed since the reads makes wrong, saying so after the post. On a public repository, or one whose brief or plan says its shared files name nothing real, the posts are searched for every product, company, person, account and ticket the install names, and for this machine's paths and keys, and a name found goes to the user before the post. It posts as a comment review, never an approval, from the user's own GitHub sign-in unless an amendment says otherwise. Ball: the author, and the user tells them the review is up. A pull request that merged before any review gets no post: the user sends the author the review, and the fixes come in a new pull request, reviewed as any other.

- A Call already answered goes out with its answer, naming who decided. Its thread resolves once the code and the description match the answer, and stays open if a manager says the user will rule on it.
- A Fix already made is checked at the new head, which the review then names, and isn't posted. When the user or a manager wants it on the record, it's posted anyway. In a first review it goes on the commit the reads read, and the body names that commit and the one the fix was checked at. In a re-review it's a new thread at the new head, naming the commit it was found at. Once the fix is checked, a reply says what fixed it and who accepted the finding, and the thread resolves. The gate's message and the approval say what was corrected.
- A pull request whose purpose changes before the post is read again in full by one fresh read, from a brief rewritten with the new decisions and without the first draft. The review is then written and checked again as a new one, and a Call already answered that still applies goes out with its answer.

---

## Phase 4: Re-Review

The author owns the code. The reviewer owns its review, and never edits the code, commits or pushes on someone's behalf, or uses `git stash`.

**Step 11: The author pushes, and the user says re-review.** The author applies the Fixes and Nits, decides each Call and replies to the Questions. The user says `re-review <pull request>`.

**Step 12: The push is checked like a new diff.** A response commit can be wrong in the same ways the first one was. The reviewer runs the checks from the script, then one fresh read covers what changed and every reply, from the brief, without seeing the earlier review. It has its own copy of the code, so what it tries can't disturb the checks. A fresh read that left a doc on the brief's list unopened, opened it in part or only searched it, is sent back once, however small the push, and the reviewer then reads the push against any doc still not opened in full and names it in the message. It follows each fix everywhere it reaches: every place a changed component shows, both ends of a gesture, every way out of a state the fix adds, and the tests that drive it. It lists every sentence of the description again, with held or not and why, at the new head. The earlier drafts aren't among the files it may open. A push that only applies the review's own suggestions word for word is read by the reviewer instead, who applies them to the last checked head and compares the files, and the message says so. So are any words the author added beside it in the description alone. Any other push gets the fresh read, however small: an addition, a test, or the author's own wording. Only the user, or a manager standing in for them, can ask for a shorter check. The message and the approval then say what it left out, and the commit the full checks last ran at.

- Every reply is a claim, and each place it says changed is opened.
- A reason disproved anywhere is searched for in every copy, docs and descriptions included.
- Every document the push writes or leaves is read against the code, and so is each of the ticket's decision records, one the code no longer matches named in the message for the user, or a manager standing in, to settle.
- Every count the description and any release notes it drafts give, such as words added or files changed, is counted again at the head, the way the description says it counted. Every result the author reports is held to the standards.
- A check only the author can run is reported as the author's report. It's held to the run's own record first: its log, pictures and recordings. A cause given for a failure starts from the line that failed, and is held against what worked in the same run. With no record to open, the message and the approval say it wasn't seen.
- Which runs a fix needs is worked out again from the fix, by searching the repository's tests for what it changed, never taken from the list made before it.
- A finding that was already dropped stays dropped, unless the read brings something new.

**Step 13: The threads are worked through.** A thread resolves only when the code meets its comment, or a Question's thread says what happened. An answer alone never resolves one, and a reply that relays the user's decision, or a Question the author can't answer, waits for the user's own word. The reviewer's own reply is a claim too: open each place it names, and check it as step 4 says, before posting it. A reply names who decided from the record, never by default. Where someone stands in for the user, such as a manager, their relay is the confirmation.

- A change that doesn't match its comment gets a reply, and stays open. A new defect or Nit gets a new thread.
- When a change rests on a false claim of the review's, or the review's own suggestion has a defect, it's corrected on its thread.
- Every suggestion or correction drafted here gets step 6's fresh reads before the user sees it.
- Before the replies are posted, what they rest on is read again, they're searched as step 10 says, and a Call answered or a Fix made first is handled, both as step 10 says.

The user can defer a check only they can run ("I'll run the end-to-end tests later") or skip it ("skip it"), and with it the Questions only that check can answer. Neither is a pass, and neither covers a Question the code could answer. Each such thread gets a reply that says it wasn't checked, and when it will be if it's still owed, and is resolved. The approval names it. A Question waiting only on the user doesn't hold back the ready message.

**From the second re-review on,** a new finding opens a thread only if someone would lose work or data, be stopped, be told something false, or be exposed to a security problem, after no more than one failure. Work the push adds that no round has reviewed, such as a second procedure, is held to the first review's test instead: its Fixes, Calls and Questions open threads, and its Nits go in the gate's message. Anything else new is named in the gate's message. If it's a defect, the approval names it too, as one that doesn't hold the approval. A defect in the review's own suggestion still goes on its thread, which resolves if it's below this bar. The user can have any of the rest posted.

**Step 14: The user reads the re-review and says to post it.** Once the branch's head on GitHub is still the one checked, or after step 12 again if it isn't, one message, ready when the user comes back: the whiteboard paragraph, what the pull request does now where it changed, how each Call landed and whether the code does what the author decided, any new Calls, anything waiting on the user's word, each new Fix or Nit in a line, with what it would prevent and whether it holds the approval, the count of threads resolved, and a line for each thread left open. The loop runs until every thread is resolved or left open on the user's word. A manager standing in can stop after one re-review, leaving threads open: step 15 follows, its ready message and the approval naming each thread left open, and a push after the stop still comes back through this phase.

---

## Phase 5: Approve

**Step 15: The user gives the go or the no-go.** The reviewer asks once it thinks the pull request is good to go, with the whiteboard paragraph, the commit it checked, what an approval would leave out, each new promise in the docs or the description that was only traced in the code and never run, with how to run it, any Question still open, any thread a manager's stop left open, and any Call left for the user to rule on. The user reads the code and decides, or sends what still needs changing back through Phase 4.

- On a public repository, everything the merge publishes is searched for private names before the user is asked, and again after any later push. A name it finds goes to the user first, who decides what to do about it.
- The whole description and the release notes are read against the commit, each count in them counted again there, what's live now and, for each line about a run, that run's record before the user is asked, and again if main is merged in later. One that's no longer true goes back to the author first, with no new thread.
- The commit on GitHub is compared with what was checked before anything is approved. When the only new commit is a merge of main, compare the pull request's own diff against main instead, before and after, file by file. Any other change goes back through Phase 4. The user approves it themselves, unless an amendment lets the reviewer's account approve on their word. The approval says what it covers and doesn't: each check left out and who the change can't reach yet, such as a session that hasn't loaded it, and what this review didn't do, such as "this review didn't watch the recordings", never that something wasn't done. Every number in the approval is counted at that commit. The approval never says when to merge, and each line about a step still owed is checked again on the go, by whoever sends it, since it may be done by then. A draft made before the go leaves who gave the go, and where, blank until it's sent, and a redraft keeps every line of the draft before it whose fact hasn't changed.
- If the author merged first, nothing is approved. The reviewer checks what merged and says what it leaves out.

Once the user has decided, the harvest in `cpf_harvesting.md` runs.

---

## When It Goes Wrong

| Symptom | Where it died | What it means |
|---|---|---|
| The review is too long to read | Step 5 | Findings went out that fail the test |
| A finding the user wanted never went out | Step 5 | The orchestrator dropped it. Bringing it back at step 10 teaches the next harvest what was missed |
| A problem a read found was in neither the review nor the dropped findings | Step 5 | The reads' findings weren't listed and marked one by one |
| A comment fought a decision already made | Step 2 or 5 | The ticket's decisions weren't read, or the finding went out as a Fix |
| The author's reply said Sam picked an option on a Call Sam never decided | Step 6 | The recommendation wasn't labeled as the reviewer's, not decided by Sam |
| The author applied the review's suggestion, and it was wrong | Step 6 | The suggestion was checked alone, not against everything it reaches, or only in its finding's state, with nothing written per suggestion to show the rest was skipped |
| The review's own corrected text went out wrong | Step 6 | The fresh read's corrections were posted unread, or a yes to the wording or a cap on the reads was taken as skipping the read |
| A suggestion's fix was right, and what it wrote beside it broke a standard, such as a comment too long or a coverage row naming tests that never see the case | Step 6 | Its list of what it was tried against named no standard for what it writes |
| A corrected test or procedure still failed at a step the review hadn't touched | Step 6 | It was followed from the correction, not from its first step, or its list had no line for that step, run or kind of session |
| The same problem was still there on the next screen | Step 6 | The suggestion wasn't tried on what does the same job beside it |
| A Question was never closed | Step 6 | It went in the body, where it has no thread |
| A read reported the description or a quoted record missing, or read without its instructions | Step 2 | It was handed pasted text or a copy, not a file in the review's folder or the record's live path |
| The checks failed on the reviewer's own command, or built what the brief kept out | Step 3 | They were typed in the shell, not run from the script |
| A changed file, or a copy of what changed, was never read | Step 2 | The brief gave it to no read |
| A document the change made wrong was skipped | Step 2 | Its folder was skipped on a guess, not a search |
| A comment said how a screen looks, and it doesn't look that way | Step 4 | It was read from the code or a stand-in, not the running thing |
| A false claim in the description went through | Step 4 | The reads stopped at the first place that agreed with it |
| The docs said nothing else does something, and a tool did | Step 4 | The claim wasn't tried in the tools the change runs with |
| An old problem got worse, and the review only mentioned it | Step 5 | It was taken as not caused by the change, which had altered what it does |
| A case nobody tried was the one that failed | Step 4 | The read picked its own samples, instead of taking the cases from what defines them |
| A bug showed only when two things happened at once | Step 3 | The read from the screen tried one thing at a time |
| A problem every read missed was one another maker's model would have caught | Step 3 | No amendment names a model from another maker, so read D didn't run |
| A small change got three reads, and the user stopped the review | Step 3 | Nobody asked for one read with the pull request, by naming one of the three sides |
| A standard went unchecked | Step 3 or 5 | Every read skipped it, and none was sent back to open it |
| A run the change needed came up only at the approval | Step 5 or 12 | The review didn't ask for it, or a fix reached a test the earlier list didn't have |
| A post came back "Line could not be resolved" | Step 6 | A comment's line was outside the diff's hunks |
| A comment quoted a line or a decision the author had already changed | Step 10 | The description, the head, the decisions or the record folder changed after the reads, and weren't read again before the post |
| The same review was posted twice | Step 10 | A post that errored had gone through, and it was posted again |
| Nobody knew who had the ball after the review was posted | Step 10 | A stop ended without a ball line, or the ledger wasn't updated |
| A thread was resolved on the author's reply, and the reply was false | Step 13 | An answer was taken as the fix. Only code that meets the comment resolves a thread |
| A wrong line a response commit wrote in a doc went through | Step 12 | The push was checked against its threads, not read like a new diff |
| Each re-review found something rarer, and the rounds didn't end | Step 13 | A late finding went out without meeting the bar for the second re-review on |
| A failed run was put down to the wrong cause | Step 12 | The author's account of it wasn't held to the run's own record |
| A fix broke something away from where it was made | Step 12 | The fresh read checked the fix in its one place, not everywhere it reaches |
| A reason the review disproved was still in a doc | Step 12 | It was fixed where the thread pointed, and no one searched for its other copies |
| The leftovers were fixed, and more of the same turned up | Step 9 | The list was only what the reads came across, and didn't say so |
| A private name was published | Step 15 | The final commit wasn't searched before the go |
| The merged description says something that stopped being true | Step 15 | It wasn't read again after the last push, publish or deploy |
| The docs promised something nobody had tried | Step 15 | The reviewer didn't say it was only traced |
| The approval covers code nobody checked | Step 15 | The commit on GitHub wasn't compared with what was checked |
| The approval says something is still owed, and it's done | Step 15 | It was drafted before the go and not read again |
| A wrong comment beside the change was only named for the user, who had it fixed at the final review | Step 5 | It was held out as a problem the change didn't cause, though it was in a file the change edits or the change's own run disproved it |
| A count in the description or the release notes was a round behind the head | Step 12 | It was counted once, not again at each push |
| A reason about a tool or a rule went out wrong, relayed or the review's own | Step 4 | It was taken from memory or a summary, not read in the tool's source or the rule's text |
| A sender had to correct the drafted approval: a line dropped in a redraft, how the go came, or something said not done | Step 15 | The draft was written from the latest round alone, or before the go |
| A number or claim about a run was wrong, the review's own wording included | Step 4 | It was worked out or remembered, not read from the run's record |
| The review's own posts named something private, found only at the approval | Step 10 | The search ran once, at the end, after the posts were public |
| The user asked whether their docs were read | Step 2 or 9 | The brief didn't say what was opened and skipped |
| A suggestion held for the finding's case and broke on another its own words covered | Step 6 | Its cases were taken from the comment or the finding, not from what defines them |
| The review said a run hadn't happened that the ticket's record showed | Step 5 or 6 | The brief's word was taken, and the record wasn't listed again before combining |
| A manager's ruling cost a round, or a relayed one said more than the manager ruled | Step 10 or 13 | A ruling the review had seen fail was built on, or the reply added the reviewer's own words unmarked |
| A read's findings were lost, or a check skipped without the approval saying so | Step 5 | Auto mode blocked a hand-back or a write, and nothing said what to keep or name |
| A claim about a run went out wrong: a decision's reason, the commit it ran at, or a run called not done | Step 4 or 6 | It was taken from the decision, the description or a gap in the record, not read in the record as it stood |
| A line a suggestion or a Call's option made false stayed false once it was applied | Step 6 | It was given the line's place or a short form, not its finished words, or wasn't worked under each option |
| A suggestion read right in the comment and wrong where it landed: a "such" that pointed elsewhere, a list Markdown joined, a shell line an interactive shell misread | Step 6 | Its finished text wasn't read the way its reader meets it |
| A Call's option the manager took cost a round: it broke a standard, repeated a product rule, or saved a hold another option needed anyway | Step 6 | The option wasn't held to the standards, the product file and the other Calls before it was offered |
| A false sentence in the description passed every round | Step 6 or 12 | No read gave each sentence a written verdict, or none did again once a Call was decided |
| A trial dropped another session's stash, put a secret in a log, or a read messaged a session | Step 4 | The trial used something others share instead of its own copy |
| A read skimmed a doc the brief named, and what it held came a round late | Step 2 or 12 | The brief named part of the doc, or the re-review's read wasn't sent back |
| A guard or check passed its trial and failed later | Step 4 | Only some of its pieces were taken out, its order wasn't swapped, or a narrowed check wasn't run against what the old one matched |
| A line the review read or suggested was wrong against the document it sat in, or the case it was copied onto | Step 4 | It was read alone, or in the list it came from |
| A first review took a whole read longer than it needed | Step 3 | Read D was started after the three, not in the same message |
| A review's ledger stop was missing until the harvest | Step 10 | `local/` wasn't committed in its own repository, or waited on a manager's hold |
