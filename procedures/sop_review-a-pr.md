# SOP — Review a Pull Request

**Created:** 2026-11-06
**Updated:** 2026-12-22
**Purpose:** Review a pull request with three independent reads, walk the user through it until they can put their name on it, post it, and see it through to their final approval. What the user sees is `docs/cpf_reviewing-a-pr.md`.

---

## Trigger

The user says `review this PR <link>` or `review PR <number>`, in the repository of the product being worked on, or asked for if that isn't clear. Begin Phase 1.

The user says `re-review <pull request>`. Begin Phase 5.

The user says `review status`. Read `local/ledger.md`, and for each open review check `gh pr view <number> --json state,headRefOid,mergedAt`. Say in a line each what's waiting on whom: a new head is ready to re-review, a merge before the re-review goes to Phase 5's merged-first step, an approved review whose harvest hasn't run gets it now, or once it merges if a manager runs it, and a Docs behind row whose pull request has merged is ready for `update the wiki`. Then, for each product with one, say how many pull requests have merged since the commit its docs are synced through, and that commit's date. Last, say how many unanswered System questions wait for `update the wiki`.

**Every stop ends with a ball line,** saying who has the ball and what for, such as "Ball: the author. Waiting on their push. Say `re-review #212` when they've pushed." The ball is the author's, the user's or a manager's. At each one, update the review's row in `local/ledger.md` (pull request, head reviewed, ball, next, with which re-review it is and anything dropped), adding it if there isn't one, and commit `local/`. The reviewer never messages another session. When the author is a session, the user tells it.

---

## Phase 1 — Get Ready

No input needed at this step.

1. Read `local/amendments/README.md`. Steps that name a default say which amendment replaces it.
2. Make one copy of the code per read, never using the checkout the user works in. Find the checkout in `local/product/README.md`, then `git -C <checkout> fetch origin`, `git -C <checkout> worktree add --detach ../<repo>-review-<number>-<session>-a origin/HEAD`, then `-b` and `-c`, and `-d` for the reviewer's own checks, where `<session>` is unique to this session. In each, `git fetch origin pull/<number>/head`, `git checkout --detach FETCH_HEAD`, install dependencies, and build what the checks depend on. With no checkout, or one the user or a manager has ruled out, clone the repository into this session's temporary folder and add the worktrees from there. A repository with no row in `local/product/README.md` gets one at the harvest.
3. **What's changing.** `gh pr view <number> --json title,body,baseRefName,headRefName,commits,state,mergedAt`. Take the changed files from `git diff --stat origin/<base>...HEAD` in worktree `-a`, since GitHub's list stops at 100. If it names a ticket and the ticket's decisions are written down, read them. Compare the plan's lines with them, and name any that differ in the brief.
4. **What's known.** Open each at its README and follow its routing to the areas the pull request touches: the product's docs, from its row in `local/product/README.md`; `local/coding-standards/long-term/README.md`, which names what every review reads; `local/system/README.md`; and every References row that covers this repository. Read `local/coding-standards/short-term.md` in full, and copy into the brief the rule line of each entry that bears on this change. The reads don't open the file.
5. **Write the brief** for the reads in `review-<number>/`, a folder made for this review in the session's temporary folder, which a manager may share. Every file this procedure names goes there. The brief holds the pull request, the ticket and where its decisions are written down, each doc opened and each skipped, with why, and any check left out because it can't read the change. A folder is skipped only once a search finds nothing in it about the change's subject. For every changed file it names a read that opens it in full, and the same for what the change rests on outside the diff: the ticket's plan, the output of a run the pull request records, and anything that draws or copies what changed, such as a design lab. It also gives the reads a folder with no spaces in its path for anything they run, and never sends them into the user's checkout, even to read. It names the only files in the review's folder a read may open, by full path, each opened to see that it isn't empty, at every re-review too.

## Phase 2 — Three Reads

No input needed at this step.

Run three independent agents, each given this plugin's path, `local/`, the brief and its own worktree. None sees another's findings. A read opens every doc the brief names, in full, and lists any it didn't. `local/amendments/reads.md` says how on this machine. Default: subagents, if the client has them.

Each read starts from a different side, and still covers the whole diff:

- **The data:** what's stored, sent and read back.
- **The screen.** This read tries several things at once, such as two rows leaving together, and every order of a few quick taps and their answers, with one failing or none. The result is held to what the person asked for, not only to what the server has. With no screen, it runs the change as its caller does, such as walking the steps against a tool's real answers, through an interruption, a clash, a wrong id, and a tool it calls that isn't built yet, as right after the merge.
- **What the team runs,** such as tests or the release. This read takes out each guard the change adds, one at a time, and runs the tests it touches. One that breaks none is a case with no test.

In a repository of procedures there's nothing to build or test. Instead, each read follows the changed procedures on made-up folders and runs their commands there. The three sides are the data, meaning the files the procedure reads and writes, what the user is asked, and how a change lands. A finding changes behavior when an LLM following the text would do something different.

When a pull request changes only documents of another kind, the three sides are the facts, each held to the code, the settings, the live thing or the other documents it describes, the person following the document, and how a change to it lands and who relies on it.

While the reads work, the reviewer runs the build, typecheck, lint and all tests once, in worktree `-d`. Undo anything a lint script changed. Rerun a failure in a part the pull request doesn't touch: if it passes alone, note both results; if it fails again, it's a finding. Note any check that can't run here, and the runtime's version, such as `node -v`. The reads don't see the results.

Each read starts from the brief, then reviews, and writes its findings to `read-<a|b|c>.md` in the review's folder, one section per finding:

1. **Run whatever checks its own trials need,** any test it wants included.
2. **Read the diff in the order the code runs**, from the read's own side, for what the standards and the product's docs expect, for whether the code does what the person needs, for whether every claim in the description holds, its Terms included, and for any document the change leaves wrong.
3. **Check every claim before writing it down.**
   - A claim about behavior, the description's included, is traced from where the person or caller starts, not from the function the comment sits on, through to what decides it. A test is followed to its last step, and a library through the app that hosts it and each platform's own part. A claim that two things give the same result is tried where they could differ. A claim that something never or only happens, that nothing else does it, or that there's no way out is tried on every way in and every other control on the screen, in code the change doesn't touch too, and in the tools it runs with, read from those tools' own code and logs.
   - A claim about what someone sees or hears is checked in the running thing, such as a live page opened in a browser, not worked out from its code. When any claim can only be tried in a stand-in, such as a rehearsal script or saved markup, what the stand-in supplies that the real thing wouldn't is checked and said. What can't be opened or stood in for is a Question.
   - A claim that code can change safely, and any code or command a finding recommends, is tried in the worktree, then undone so `git status` is clean. One that fails is fixed or dropped. One that would write outside the worktree and the folder the brief gives isn't run, and its How I checked says so.
   - Before a Question, run the read-only checks that bear on it, and say what they showed under What's happening. Never call anything that writes, never touch production, and never rebuild or restart what the user runs.
4. **Label each finding** as a Product call, a Code call, a Fix, a Nit or a Question, with what's wrong and how it was checked. Don't weigh importance.

## Phase 3 — One Review

No input needed at this step. Read the writing style and its examples first: `writing-styles/review-comments/ws_review-comments.md`, then `examples/`.

1. **Cover what was skipped, then combine.** Before combining, read the diff against each doc that a read skipped, unless another read opened it in full, and name those docs in Phase 4. Then list every finding in the reads' files, in `findings.md`, and combine the same finding: keep the clearest, and carry over anything another read had that it lacks. Before step 9, mark each one on the list kept, merged into another, named for the user as step 6 says, or dropped, with the rule in this phase that drops it. "Unlikely", "no worse than before" and "the change works around it" aren't rules.
2. **Settle disagreements.** Check the claim again in a worktree. One the user has to settle becomes a Call.
3. **Check every kept claim again** as Phase 2 step 3 says, including any code or wording written while combining. A claim that doesn't hold is dropped.
4. **Set each kind:**
   - A finding that contradicts a recorded decision is a Call that names the decision, never a Fix. When the decision was made with this case in view and its reason still holds, the finding is dropped instead. A note that something was found and left alone isn't a decision. Where the code is right and the recorded decision is worded too narrowly, the Call recommends rewording the decision.
   - A finding the code answers, but someone has to accept, such as a cost the change leaves behind, is a Call. Naming the cost meets the test. A Question is only something the reviewer couldn't find out.
   - Anything held only in short-term memory is a Nit or a Question, never a Fix or a Call.
   - A rule from a References row that hasn't been adopted is at most a Question, quoting it. An adopted one that conflicts with a long-term standard is a Code call the first time it comes up, unless its row records the answer. The harvest writes the author's decision there.
   - A comment that applies a rule names it and quotes the line.
5. **Hold each Fix and Call to the test.** It goes out only if one of these is true. The number of reads that found it doesn't count.
   - Code this pull request wrote has a defect, however rare, for anyone who depends on it: the person using the product, a client or caller, whoever runs it, or its security. That holds even if something similar existed before.
   - It falls short of what the pull request's description says it does, including its summary.
   - A check the reviewer or a read ran fails.
   - It breaks a long-term standard about what the code does.
   - It leaves a document the install points to, a comment or a test name wrong. A line true in only one state is wrong unless it names the state. One that's only incomplete doesn't meet this.
   - It would lead the next person to change this code into a bug. A name that could be better isn't enough.
6. **Separate what this change didn't cause.** A problem in code this pull request didn't write, outside what its description promises, isn't a comment, unless the change alters what the problem does, such as a failure that was loud and is now silent, or one that now reaches more people. Such a problem is held to step 5 as if this pull request wrote it. A line in `local/system/` that the change shows is wrong or out of date, where the code is right, isn't a comment either, since it isn't the author's to answer. Name each of the rest for the user in Phase 4, and note a `local/system/` line in the review's ledger row for the harvest.
7. **Keep the Questions that bear on the test,** including whether a check that couldn't run here passed. List every folder or suite a Question about checks covers, from the repository, not from memory. New behavior a long-term standard says should have a test, and has none that would fail without it, goes in one Fix per pull request, listing each case. Where the standards say that behavior doesn't get a test, it's nothing to raise.
8. **Keep every Nit that holds.** A Nit is a preference, a standard about how code reads, or anything else that only tidies, such as a misplaced comment. It's never a defect.
9. **Write the body** as `examples/body.md` shows. It opens with a whiteboard paragraph in the reviewer's own words, from the code it read, never the description's: the problem the person has today, and how this changes it. It says something hasn't happened, or isn't anywhere, only if someone looked.
10. **Write each comment** as its example shows, to `review.json` in the review's folder, in the shape GitHub's reviews API takes: `event: COMMENT`, the head as `commit_id`, the body, and each inline comment with `path`, `line` and `side: RIGHT` on a line in the diff, which can be an unchanged line inside a hunk. A finding outside the diff goes on the nearest changed line and names the file and lines it's about. A Question always gets its own thread, on the nearest changed line. So does a finding about the description. Put comments in the order the person meets the changes, then the ones they never see, such as tests and docs. Check each comment's `line` against its file's `@@` ranges in `git diff`.
11. **A fresh read of the review's own suggestions.** Run one agent, as Phase 2 does, with the brief, worktree `-b`, and `review.json` added to the files it may open, and nothing from the reads. It writes `read-suggestions.md`. It checks every statement in the body against the code. It applies each suggestion, a remedy a Question names or points to and each Call's option included, as the author would, and checks it against everything it reaches:
   - **Code:** in every state it can run in, beside the code it copies, and on every way out, the failure of anything it adds included. A setting is tried missing, blank and set, in each place it can be set. A flag is run through everything that should have cleared it. A check is tried with each older check beside it taken out, one at a time, to see that a test fails. Code that orders saves is run through every order they can land in. Code that orders or labels a list is tried where two groups in it meet, and when it's for one person, some people and everyone. Something that blocks, moves or adds to a screen or a journey is checked against what's there at rest and the steps after it. A suggestion includes a test for each half of a guard, and for a field it adds to a log line, where the line is written.
   - **Wording:** against every case of the code or source it describes, not only the finding's, the review's other comments, and how a reader would take it. It's read in the sentence and paragraph it lands in, with every other suggestion there applied too. A false line that isn't needed comes out, instead of gaining its exceptions. A rewording accounts for each word of the old line it drops, and when it turns on one word, the comment says which. Each word that widens a claim, such as most, every, whatever or such as, has its count or its cases. A procedure, a command or a test flow is also followed from its first step to its end, with what has to be in place before it, such as a release it relies on, and what to do until it is. Following it covers the steps after it, whatever later runs on what it leaves, what it prints and leaves on screen, a stop and a resume, a second person picking it up, a conflict, and the way back. When it can't be run here, the suggestion says what its run should show at the end.
   - **Both:** against everything that reads what it changes, every caller, count and shared fixture included. It's tried too on whatever does the same job beside what it changes, such as the next rule, step or screen, and says what changes there. Something that removes, replaces, turns off or puts back is tried on what was there before: the case only an old test held, whatever else a guard, a shared flag or a sentence covers, and what was changed since the screen opened. Words for what a library does are read in its source. A Call's option names what it keeps. Every suggestion names what has to change with it, worked out for each comment by itself: each comment, doc, message and test name it makes wrong, found by searching for the old words, with any copy outside the repository, such as a website's draft; each line of the pull request's description it makes wrong; the tests and coverage entries the repository asks for when behavior is added; and any test runs in progress that it would make start over.

   The reviewer corrects the body, and fixes each suggestion in `review.json` or drops it, checking the fix as Phase 2 step 3 says and its line as step 10 does. The reviewer holds each fix to the checks above, wording and code the fresh read offers included, and tries that code on inputs its own example doesn't show. When several comments that go out change one paragraph, or one line of the description, the first gives the whole finished text, and the others point to it. A dropped suggestion is listed in Phase 4 with the dropped findings.

## Phase 4 — Process

> ⏸️ **GATE → User.** "The review of #<number> is ready. Process it?"

On a yes, walk it in this order, one message each:

1. **What the pull request is for:** the body's whiteboard paragraph.

   > ⏸️ **GATE → User.** Say it's understood, or ask until it is.

2. **The Calls,** each with the problem as the reviewer sees it, the decision the author has to make, the reviewer's recommendation with its reasoning, and the alternative. The user confirms each Call is real and correct, and doesn't choose. After the Calls, in a line each: the counts of each kind, read from `review.json`, with the title of each Fix and Question, and its path; any outside fact the pull request or a Fix rests on, such as a dependency's version range, with what the reads checked it against; what was opened and skipped; what this change didn't cause, each with where it's recorded, or that it isn't, once the repository's issues or the user's tickets have been searched, and whether every case was looked for or only what the reads came across; and each dropped finding, with the rule that dropped it. With no Calls, this is one line and the counts.

   > ⏸️ **GATE → User.** "Calls are right, post it", or name a Call that's wrong, a dropped finding to bring back, or say not now.

A Call named wrong is rewritten or dropped, and shown again. A finding brought back is written as Phase 3 says. "Not now" leaves it unposted, removes every worktree this session made, and its ledger row says so; `review PR <number>` starts it again.

On "post it", post it as a comment review, never an approval: `gh api repos/<owner>/<repo>/pulls/<number>/reviews --input <file>`. `local/amendments/posting.md` says how on this machine, such as a reviewer account. Default: the user's own GitHub sign-in. If a post errors, list the pull request's reviews before trying again, since it may have gone through. Remove worktrees `-b`, `-c` and `-d`. Keep `-a` for Phase 5. Ball: the author.

**What was settled before the post.** A Call already answered goes out with its answer, as `examples/call-code.md` shows. Its thread resolves once the code and the description match the answer, and stays open if a manager says the user will rule on it. A Fix already made is checked at the new head, which the review then names, and isn't posted. The gate's message and the approval say what was corrected. A pull request whose purpose changes before the post is read again in full by one fresh read, from a brief rewritten with the new decisions and without the first draft. The review is then written and checked again as a new one, and a Call already answered that still applies goes out with its answer.

**If it merged before any review,** post nothing on it. On "post it", the user sends the author the body and comments, rendered from `review.json`, the fixes come as a new pull request, reviewed as any other, and Phase 7 runs at the merge commit.

## Phase 5 — Re-Review

No input needed until the gate. A new session makes worktree `-a` and writes the brief again, as Phase 1 says. Post no new review.

1. **Update.** In worktree `-a`, `git fetch origin pull/<number>/head` and `git checkout --detach FETCH_HEAD`, reinstall dependencies if the lockfile changed, and run the local checks; the fresh read doesn't run them again. Add the decisions made since the brief was written to it. A check only the author can run, such as an end-to-end test on a device, is reported as the author's report. Post only once the pull request shows the new commit: `git ls-remote` gives the same one for the branch and for `refs/pull/<number>/head`.
2. **One fresh read of what changed.** Run one agent, as Phase 2 does, on the diff since the last checked head and every reply since, with the brief but not the earlier review. It gets worktree `-b`, made as Phase 1 says. Remove it once the read is done. It follows each fix everywhere it reaches: every place a changed component shows, both ends of a gesture, every way out of a state the fix adds, and the tests that drive it. A push that only applies the review's own suggestions word for word is read by the reviewer instead, who applies them to the last checked head and compares the files, and the message says so. So are any words the author added beside it in the description alone. Any other push gets the fresh read, however small: an addition, a test, or the author's own wording. Only the user, or a manager standing in for them, can ask for a shorter check. The message and the approval then say what it left out, and the commit the full checks last ran at.
3. **Check it like a new diff.** Every reply is a claim: open each place it says changed. A reason disproved anywhere is grepped for every copy, docs and descriptions included. Every document the push writes or leaves is read against the code. Every result the author reports is held to the long-term standards. A finding that was already dropped stays dropped, unless the read brings something new.
4. **Work through the threads.** List them with `gh api graphql -F o=<owner> -F r=<repo> -F n=<number> -f query='query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){reviewThreads(first:100){nodes{id isResolved path line comments(first:50){nodes{databaseId author{login} body}}}}}}}'`. Reply with `gh api repos/<owner>/<repo>/pulls/<number>/comments/<databaseId>/replies -f body=<text>`; open a new thread with `gh api repos/<owner>/<repo>/pulls/<number>/comments -f body=<text> -f commit_id=<head> -f path=<path> -F line=<line> -f side=RIGHT`; resolve with `gh api graphql -F id=<thread id> -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}'`. A thread resolves only when the code meets its comment, or a Question's thread says what happened. An answer alone never resolves one. A reply that relays the user's decision, and a Question the author can't answer, stay open until the user confirms, defers or skips it at the gate. The reviewer's own reply is a claim too: open each place it names before posting it. A reply names who decided from the record, never by default. Where someone stands in for the user, such as a manager, their relay is the confirmation. A change that doesn't match its comment gets a reply, and stays open. A new defect or Nit opens a new thread, written as Phase 3 says, unless step 5 says otherwise. A false claim of the review's, or a defect in its suggestion, is corrected on its thread. Every suggestion or correction drafted here gets Phase 3 step 11's fresh read before the gate, from a file of the drafts, in worktree `-b` made again. A change marked as not changing behavior that now does is named. A Call answered or a Fix made before it's posted is handled as Phase 4 says.
5. **From the second re-review on,** a new finding opens a thread only if someone would lose work or data, be stopped, be told something false, or be exposed to a security problem, after no more than one failure. Work the push adds that no round has reviewed, such as a second procedure, is held to the first review's test instead: its Fixes, Calls and Questions open threads, and its Nits go in the gate's message. Anything else new is named in the gate's message. If it's a defect, the approval names it too, as one that doesn't hold the approval. A defect in the review's own suggestion still goes on its thread, which resolves if it's below this bar. The user can have any of the rest posted.

Then one message, ready whenever the user comes back: the whiteboard paragraph, then what the pull request does now, only where it changed; how each Call landed, what the author decided and whether the code does it; any new Calls, as Phase 4 shows them; anything waiting on the user's word, such as a relayed decision; then each new Fix or Nit in a line, with what it would prevent and whether it holds the approval; then the count of threads resolved, with a line only for each thread left open and why.

> ⏸️ **GATE → User.** "Right, post it", or name what's wrong. With new Calls, it's their acknowledgment too.

Post the replies, new threads and resolves. Repeat this phase each time the author pushes, until every thread is resolved or left open on the user's word. Ball: the author again, or the user for the go, as Phase 6 says.

**If the author merged first,** Phase 6 doesn't run. Compare what was checked with what merged, post nothing, tell the user what the merge covers and leaves out, and go to Phase 7 at the merge commit.

## Phase 6 — Approve

**On a public repository,** first search everything the merge publishes at the checked commit for private names: the diff, every commit message, the branch name, the title, the description, the review's own posts and the approval's body. `local/amendments/sanitize.md` says how on this machine. Default: search for every product, company, person, account and ticket named in `local/`, and for paths and keys. A name it finds goes to the user before the ready message, and they decide what to do about it. The ready message says what was searched and found, and any later push is searched again before it merges.

Once the reviewer thinks it's good to go, read the whole description against the commit and what's live now, and again if main is merged in later. If a line is no longer true, say so in place of the ready message, with no new thread: the ball is the author's. Then tell the user the pull request is ready, in one message: the whiteboard paragraph, the commit checked, what an approval would leave out, each new promise in the docs or the description that was only traced in the code and never run, with how to run it, each open Question with what it checks and how to try it, and each Call left open for the user to rule on.

> ⏸️ **GATE → User.** Read the code and give the go or the no-go, say what still needs changing, or say not now. What still needs changing goes to the author, and Phase 5 runs again. A no-go goes straight to Phase 7. "Not now" waits.

On a go:

1. Check it hasn't merged, and the pushed head matches what was checked: `git diff <checked commit> <pushed head>` is empty, or each difference is named and accepted. When the only new commit is a merge of main, compare the pull request's own diff against main instead, before and after, file by file. Any other change goes back through Phase 5.
2. `local/amendments/approving.md` says whether the reviewer's account approves, at that commit, with a body saying what it covers and doesn't, every number in it counted at that commit, such as files from `git diff --stat`. The body never says when to merge, and each line about a step still owed is checked again on the go, by whoever sends it, since it may be done by then. Default: the user approves it themselves.

## Phase 7 — Hand to the Harvest

Once the user gives the go or the no-go, run `sop_harvest.md` straight away, or when a manager says, as Notes says, in worktree `-a` at the approved commit. Then remove every worktree named `<repo>-review-<number>-*`, whichever session made it, since the review is done. No input needed at this step.

## Notes

- **The reviewer never edits the code, commits or pushes on the author's behalf.** Its posts are the review, its replies, new threads, resolving threads, and any approval an amendment allows.
- **Checks only the user can run.** A user can defer a check only they can run ("I'll run the end-to-end tests later") or skip it ("skip it"), and with it the Questions only that check can answer. Neither is a pass, and neither covers a Question the code could answer. Each such thread gets a reply that says it wasn't checked, and when it will be if it's still owed, and is resolved. The approval names it. A Question waiting only on the user doesn't hold back the ready message.
- **Never remove a worktree another session made,** except this pull request's own once it's harvested. `local/amendments/worktrees.md` says how worktrees are removed on this machine. Default: `git worktree remove <path>`.
- **Every write to GitHub in Phases 4 to 6 is made by the session the user is talking to.** A read can be an agent, and writes can't be delegated to one, except to a manager's reviewer.
- **Where a manager stands in for the user,** running the ticket with the reviewer as its agent, that reviewer runs every phase, keeps the ledger and makes the writes. Every gate but the go is the manager's: it may take the walk in one message, skip a gate, or answer one in advance, and the reviewer's report says which. It's shown every comment and reply in full, in one place, since it rules on each: in the message if its brief asks for that, and otherwise in a file it can open, rendered from `review.json`, with a line per comment in the message in place of Phase 4 step 2's titles. When it says to post nothing new, every post waits, a correction to the review's own suggestion included. A Question the manager settles itself is resolved, with a reply that says it was the manager's ruling. The go is still the user's own, and the manager sends the approval on it. The harvest runs when the manager says the pull request has merged, and a change to a long-term standard waits for its word.

The output of this procedure is a review, and its examples are `writing-styles/review-comments/examples/`.
