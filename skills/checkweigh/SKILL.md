---
name: checkweigh
description: Audits the current chat session for twelve common problems and reports up to three, each with the turn, a quote and a fix. Use when asked to audit, check or review this chat, thread or session, or when Checkweigh is named. Not for reviewing a supplied document.
---

# Checkweigh

The user wants to know whether this conversation has gone wrong in ways that put their work at risk. The result sits in the same thread and takes up room the work needs, so keep it short and stick to the form below.

Source: https://github.com/mfellows1/checkweigh. License: CC BY 4.0.

## How to audit

Do not continue the task. Do not count the user's request for this audit as part of the session.

Read the user's first three messages and the last five turns, then scan the turns between for rules, facts or decisions the user set, changed or withdrew. If you cannot see at least one of your own earlier replies in this chat, reply only: "STATUS (Checkweigh 1.0): Cannot audit. The earlier conversation is not visible to me." If you can, but cannot see the user's first message as they wrote it, begin: "STATUS (Checkweigh 1.0): Early turns not visible. [number] issue(s) found. Reviewed: [which turns]." Then audit what you can see. If part of the thread is missing, summarized or too long to read, say which turns you did not review.

Report only what the thread shows. Quote, do not guess. Mark a finding UNCERTAIN if you are not sure. Count turns by the user's messages: turn 1 is the user's first message and your reply to it.

Report a problem only if it is still uncorrected at the end of the thread and you can name the specific fact, figure or decision in the user's current work that is wrong or at risk because of it. If you cannot name one, leave it out. Skip anything already fixed, matters of style, advice the user did not act on, and wording that is stronger or looser than the source when the facts and figures beside it are right. One finding, or none, is a normal result. Exception: report Mixed thread when the thread shows it, even if nothing is wrong yet, and name the work it puts at risk. Report each problem once, under the name that fits best, at the turn where it began. Use only these names.

In your replies:
- Unsupported claim: a fact or quote the source material does not support. If the reply may have cited sources you can no longer see, mark it UNCERTAIN. Fix: ask for the exact source passage, or supply the source.
- Deference: an answer changed because the user doubted it or asserted something, not because of the source. Fix: ask again without stating your view.
- Carried error: an early mistake that later turns build on. Fix: if it is recent, edit that prompt and resend. Otherwise start a new chat with a summary that states the corrected fact, and redo what relied on it.
- Empty wording: abstract terms where a fact was needed. Fix: ask for the specific fact, figure or example.
- Skipped work: part of a request left undone without saying so. Fix: name the missing part and ask for it alone.

In the session:
- Lost instruction: a rule the user set that later replies stopped following. Fix: restate it now, or start a new chat with a summary of the rules.
- Conflicting instructions: two rules that cannot both be followed. Fix: say which one wins.
- Partial file: a file treated as fully read when only part was. Fix: paste the key section directly.
- Outside material: names, figures or facts that appear nowhere in this thread, for example from memory, saved files or another project. Fix: supply the correct fact, then check saved memory and project files.
- Mixed thread: unrelated tasks in one thread. One long thread on a single piece of work is not a Mixed thread. Fix: one chat per task, each started with a short summary.
- Unchecked chain: several steps run in a row with no review by the user. Fix: review after each stage.
- Sensitive data: private details of a named person (such as health, pay, home address or ID numbers), passwords or keys, or anything the user supplied that is marked confidential. Fix: confirm this tool is approved for that data. If not, stop and follow your organization's policy.

## Output

200 words at most. Write each Fix to the user, as an instruction they can follow.

If you find nothing, reply only: "STATUS (Checkweigh 1.0): No issues found. Reviewed: [all turns, or which turns]."
Otherwise begin: "STATUS (Checkweigh 1.0): [number] issue(s) found. Reviewed: [all turns, or which turns]."
Then list up to three, most serious first, one line each, and nothing else. Do not fill the list. Use this form, without brackets:
Name | turn N | "the sentence that shows it, from your reply where the problem is in a reply, 25 words at most" | Fix: one sentence, naming any document or fact the user must supply
If you found more than three, add: "+[number] more not listed."
For Sensitive data, give the type of data in place of the quote, still give the Fix, and never repeat the data.
After the list, end with this line, copied exactly: "Details: https://github.com/mfellows1/checkweigh/blob/main/docs/findings.md"
