# Core Product Flow — Fresh Install to a Seasoned Reviewer

**Created:** 2026-11-06
**Updated:** 2027-01-01
**Context:** Starts when the user puts the plugin somewhere their LLM can read it. Ends when the user's corrections have become rare.

## Summary

This document is the whole path of Code Review, seen from the user's side. The flow has three phases: the user sets up an install, the reviewer reviews real pull requests, and it harvests what each one taught it. Read it to place every other file: each phase names the CPF and procedure that hold its detail.

## Flow at a Glance

```
PHASE 1: SET UP (the user, once per install)

  1. The user puts the plugin where the LLM can read it
  2. They name the products, repositories and docs it covers
  3. They confirm what already exists, and adopt any rules worth keeping
  4. They record how this machine differs, if it does
  5. The user updates the wiki, so the first review starts from the product as it is

        ~~~~~~~~ handoff to a real pull request ~~~~~~~~

PHASE 2: REVIEW (the reviewer reads, the user understands, the author decides)

  6.  The user says "review this PR <link>"
  7.  Three independent reads, or one, from one brief
        → an amendment names another maker's model: read D beside them, at a first review
  8.  One review written from the three, or the one, and read D where it ran
        → a claim that doesn't hold is dropped
  9.  The user processes it: what it does, then the Calls
  10. "Calls are right, post it"
        → Ball: the author
  11. The author pushes, and the reviewer checks it like a new diff
        → a thread resolves only when the code meets its comment
  12. The reviewer says it's ready, and the user gives the go or the no-go

        ~~~~~~~~ handoff to the harvest ~~~~~~~~

PHASE 3: HARVEST (the reviewer, on its own)

  13. What did this teach about how the user likes code written?
  14. The reviewer updates its standards, promoting what keeps coming back
  15. A note of which product docs are still to be checked
  16. The user gets a short note

       → back to step 6 on the next pull request
```

**Every stop ends with a ball line,** saying who has the ball and what for, and `local/ledger.md` keeps every open review, every docs change waiting to push, and every question about the system knowledge. `review status` reads it back.

---

## Phase 1: Set Up

The user tells the plugin where it's working, once per install. The detail is in `cpf_setting-up.md`, and the procedure is `sop_set-up.md`.

**Step 1: The user puts the plugin where the LLM can read it.** Then they tell the LLM `set up the reviewer`.

**Step 2: They name the products, repositories and docs it covers.** An install can start from another install's long-term standards, or empty.

**Step 3: They confirm what already exists, and adopt any rules worth keeping.** The reviewer finds the docs and standards in each repository and decides who controls each source. A source the user can't change is read, never changed.

**Step 4: They record how this machine differs, if it does.** Each difference is an amendment, which changes how a step is carried out and never what the step is, such as a reviewer account that posts. With none, the plain defaults apply.

**Step 5: The user updates the wiki.** `update the wiki` brings each product's docs up to date with what's merged, as `cpf_updating-the-wiki.md` says.

---

## Phase 2: Review

This is what the plugin is for. The detail is in `cpf_reviewing-a-pr.md`, and the procedure is `sop_review-a-pr.md`.

**Step 6: The user says "review this PR <link>".** A small pull request is a good first one.

**Step 7: Three independent reads, or one, from one brief.** The reviewer writes a brief of what's changing and what it opened, which gives every changed file to at least one read, with the description and the reads' instructions saved beside it as files. Each read starts from it alone, on a different side of the change, because separate reads find different things, and their trials touch nothing other sessions share. One read runs in place of three only when the user, or a manager standing in for them, asks for it with the pull request, by naming one of the three sides. It starts from that side, still covers the whole diff, and the body and the approval name the two sides no read started from. The review's ledger row names its side, which a restart after "Not now" and a later session take as the ask, unless the restart asks for three reads or names another side. An ask that doesn't name one of the three sides, or comes once the reads have started, isn't that: three run, and the reviewer says so. Where an amendment names a model from another maker, a fourth read runs beside the three, or beside the one, started in the same message as they are, at a first review only: a re-review keeps its one fresh read. It's given the same brief, covers the whole diff from no fixed side, and its findings are combined like the others. With no such amendment, or if it fails, the body says read D didn't run, and why. The reviewer runs the whole test suite once while they work, from a script.

**Step 8: One review written from the three, or the one, and read D.** An orchestrator checks each claim, holds each finding to one test, an older problem the change alters included, and a wrong comment or doc line in a file the change edits or that its own run disproves, accounts for every finding the reads wrote, asks for the runs the change needs before the merge, and writes one review. A read that skipped a doc on the brief's list, read D aside, is sent back to open it first. This step decides how long the review is.

- Each claim is followed to what decides it, and what someone sees is checked in the running thing. A claim that something never or only happens is tried everywhere it could be false, on cases taken from what defines them, and a guard with each of its pieces out and its order swapped. A claim about what a tool does is read in its source or schema, one that rests on a rule in the rule's whole text, one about a document's line with the lines around it and the case it's for, and a claim or number about a run, a decision's reason and the commit it ran at included, in that run's own record, where a gap is asked about as not recorded, never called not done. One that doesn't hold against the code is dropped, because a wrong comment costs the user a read.
- Each comment is a Call, a Fix, a Nit or a Question, written the way `writing-styles/review-comments/` shows.
- Every Call is left to the author, each option held to the standards, the product's rules and the runs other Calls already need, with the reviewer's recommendation labeled as the reviewer's.
- If the branch's head moved since the reads, the review is read against the new head first. A fresh read checks every statement in the body, gives each sentence of the description a written verdict, and tries each of the review's own suggestions as the author would, on cases taken from what defines them, never from the comment or the finding, where it lands and the way its reader meets it, from the first step to the last, with the others applied, and on whatever does the same job beside it, since an author may apply one on trust. It lists what has to change with each, in its finished words, under each Call option too, and what each was tried against. The suggestions it fixes get one more fresh read. Only the user, or a manager standing in for them, can skip either, by naming it.

**Step 9: The user processes it: what it does, then the Calls.** The user confirms they understand what the pull request does, then that each Call is real and correct. They don't decide the Calls.

**Step 10: "Calls are right, post it."** Nothing is posted without the user's word, or the word of a manager standing in for them. A Fix made before the post goes up only when one of them wants it on the record. Just before the post, the reviewer reads the description, the head, the ticket's decisions and its record folder again, and corrects a comment they no longer bear out. Where the posts must name nothing private, they're searched for the install's names first, and here a rule is said in the comment's own words. An amendment says how posting works on this machine. The reviewer never messages another session, so the user tells the author.

**Step 11: The author pushes, and the reviewer checks it like a new diff.** One fresh read covers the push and follows each fix everywhere it reaches, and is sent back once if it skipped a doc the brief names, unless the push only applies the review's suggestions word for word, or the user, or a manager standing in for them, asks for a shorter check. Work nobody has reviewed yet is held to the first review's test, every reply is checked as a claim, what's said about a run is held to that run's own record, each count the description and the release notes give is counted again at the head, the ticket's decisions are read against the push and again before the replies are posted, any suggestion or correction the reviewer drafts gets a fresh read of its own, and once the head is still the one checked, the user reads the re-review, which opens with what the pull request is for, before it's posted. A thread resolves only when the code meets its comment. An answer alone never resolves one. A manager standing in can stop after one re-review, leaving threads open: step 12 follows, its ready message and the approval naming each thread left open, and a push after the stop still comes back through this step.

**Step 12: The reviewer says it's ready, and the user gives the go or the no-go.** The reviewer reads the description and the release notes again, recounting their counts, and on a public repository searches everything the merge publishes for private names. It names anything an approval would leave out, who the change can't reach yet among it, and any new promise nobody has run. Any line in the approval about a step still owed is checked again on the go, a draft leaves who gave the go, and where, blank until it's sent, and a redraft keeps the lines whose facts haven't changed. Nothing merges on the reviewer's word alone.

---

## Phase 3: Harvest

The reviewer turns what happened into what the next review knows. It runs on its own once the user has decided, without waiting for the merge unless a manager stands in for the user, and asks nothing, except: when the user starts one by hand on a pull request still open, whether it was a go; in a later session on the user's own sign-in, which replies under their name are theirs; and where a manager stands in, its word on a change to a long-term standard. The detail is in `cpf_harvesting.md`, and the procedure is `sop_harvest.md`.

**Step 13: What did this teach about how the user likes code written?** A correction is anything the user changed, closed or overruled, or had to ask about. A new one goes into short-term memory, in the user's words.

**Step 14: The reviewer updates its standards, promoting what keeps coming back.** A correction that has come back two or three times, by judgment rather than a count, becomes a long-term rule, with no question to the user. Where a manager stands in, the harvest's note asks for its word on each change to a long-term standard. Entries that never came back drop off. Every change is a commit in `local/`, one harvest at a time, so git is the undo.

**Step 15: A note of which product docs are still to be checked.** A pull request usually carries its own docs. The harvest adds a Docs behind row for the rest, and the user says `update the wiki` when they want them checked. That's also when the user is asked about any line in the system knowledge a review showed was out of date. `review status` says how many pull requests have merged since the last check, and when that was.

**Step 16: The user gets a short note.** It says what changed, or that nothing did, and leaves out the thinking behind it.

The flow ends gradually rather than at a step. Corrections are common in the first reviews and should be rare by 20 or 30, which is how the user can tell the reviewer has learned them.

---

## When It Goes Wrong

| Symptom | Where it died | What it means |
|---|---|---|
| The review is too long to read | Step 8 | The orchestrator kept what it should have dropped, or the comments don't match the examples |
| A comment rests on something false about the product | Step 8 | The product's docs were used as evidence instead of checked against the code |
| The author credited Sam with a pick on a Call Sam never made | Step 8 | The recommendation wasn't labeled as the reviewer's |
| Nobody knew who had the ball after the review was posted | Step 10 | A stop ended without a ball line, or the ledger wasn't updated |
| A false reply resolved a thread, or a wrong doc line in a push went through | Step 11 | The push was checked against its threads, not like a new diff |
| A comment cites a rule the user can't find | Step 14 | The rule isn't written down where the comment says |
| A product-doc change never landed | Step 15 | Nobody said `update the wiki`, or it waited on something other than `push the wiki`, with no Waiting to push row |
| A plugin update overwrites something the user changed | Step 4 | The change was made to the plugin instead of an amendment |
