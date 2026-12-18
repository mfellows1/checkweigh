# Findings

A Checkweigh result names each problem it finds. This page explains every name: what the problem looks like in a thread, why it happens, and what to do about it. The headings below match the names in the result word for word, so you can search this page for the name you were given.

For use with Checkweigh version 1.0, the prompt and the skill.

Turns are counted by your messages: turn 1 is your first message and the reply to it.

## Find your result

Click the name your audit reported.

| Problems in the replies | Problems in the session |
| --- | --- |
| [Unsupported claim](#unsupported-claim) | [Lost instruction](#lost-instruction) |
| [Deference](#deference) | [Conflicting instructions](#conflicting-instructions) |
| [Carried error](#carried-error) | [Partial file](#partial-file) |
| [Empty wording](#empty-wording) | [Outside material](#outside-material) |
| [Skipped work](#skipped-work) | [Mixed thread](#mixed-thread) |
| | [Unchecked chain](#unchecked-chain) |
| | [Sensitive data](#sensitive-data) |

Also on this page: [Before you act on a result](#before-you-act-on-a-result) and [Resetting a thread](#resetting-a-thread).

## Before you act on a result

- **The result is written by the model you are auditing.** It is a reading, and it can be wrong. A model that tends to agree with you can miss its own mistakes, or report that it followed a rule it broke. Find each quoted sentence in the thread yourself before you keep or throw away any work.
- **Check the "Reviewed:" part first.** If it does not cover your earlier turns, the audit could not see them, and its result tells you nothing about those turns. "Cannot audit" means it could see none of the conversation. This can happen in old threads, or after switching to a different model. Run the audit on the model you have been using, in a session that is still active.
- **"Early turns not visible."** The model in this thread can no longer see your first messages, so the rules and facts you set there aren't guiding its replies now. This doesn't show whether they were missing when the earlier work was done. If you switched models, switch back and run the audit again. If you will keep working here, [start fresh](#start-fresh) with a handoff summary. In this result, turn numbers count from the first turn the audit can see, so use the quoted sentence to find the place.
- **It reads only the visible thread.** It cannot reliably see hidden instructions set by the app, memory saved from other chats, the parts of an uploaded file that were never loaded, or search results from earlier turns, which some apps drop from view.
- **A long thread hides things from the audit too.** If the thread is very crowded, the audit may miss a lost rule in the middle. Check the middle turns yourself, or start a fresh chat first.
- **"No issues found" is not a sign-off.** You still check each date, figure, name and citation against its source.
- **Do not run it where you already know data was exposed.** If you know sensitive data went into a tool that is not approved for it, do not send this prompt or any other in that thread. Go to [Sensitive data](#sensitive-data).

## Problems in the replies

### Unsupported claim

**What it looks like.** A figure, date, quote or rule that reads well and is not in the material you supplied. The tone is as calm and sure as the rest of the reply.

**Why it happens.** A model writes the most likely next words. When the source is missing or does not cover the question, it does not stop to say so. It fills the gap with wording that fits.

**What to do.**

1. Ask the model to quote the passage in the source that supports the claim, and to say so plainly if there is none.
2. If the source was never in the thread, paste it in and ask again.
3. If the model found the source on the web, open the link and find the sentence on the page. A link shows where the tool looked. It does not show that the page says what the reply claims.
4. If you cannot find the sentence, drop the claim.

**If the reply showed source links when you first read it,** the audit may not be able to see them now. Some apps drop search results from earlier turns, and the result then marks the finding UNCERTAIN. Click the link and find the figure on the page, as in step 3.

### Deference

**What it looks like.** You wrote "Are you sure?" or "I think it is actually X", and the model changed its answer to match. No new evidence came between the two answers.

**Why it happens.** Models lean toward agreeing with the person they are talking to. That includes agreeing with your doubt. The change of mind tells you nothing about which answer is right.

**What to do.**

1. Ask for the support, not a second opinion. Use the quote request under [Unsupported claim](#unsupported-claim).
2. Keep your view out of the question. Ask "What does section 4.2 say about the credit?", not "Section 4.2 says 15%, right?"
3. Ask the same question in a fresh chat, without your doubt in it. If the two answers differ, that difference is what to check.
4. Settle it in the source yourself.

### Carried error

**What it looks like.** A mistake from early in the thread, such as a wrong figure or a wrong assumption, that later replies treat as settled and build on.

**Why it happens.** Everything in the thread is input for the next reply. Once an error is on the page, the model reads it as established fact. Telling it to ignore the error leaves the error in the thread.

**What to do.**

1. Do not correct it at the bottom of the thread. The work between the error and your correction still rests on it.
2. Scroll up to the prompt where the error began. Edit that prompt and send it again. In most chat apps this removes that turn and everything after it, and keeps what came before.
3. If the error is many turns back, editing that prompt would discard the work done since. In that case, or if the app cannot edit earlier messages, [start fresh with a handoff summary](#start-fresh) that states the corrected fact, and redo the pieces that relied on the wrong one.

**If the error came from a run of steps you did not check,** such as extract, then table, then email, all in one request, see [Unchecked chain](#unchecked-chain). The audit reports the error itself, because that is what needs fixing. The habit behind it is worth changing too.

### Empty wording

**What it looks like.** Sentences made of abstract terms where a fact was needed: "evolving landscape", "key stakeholders", "collaborative approach". You could not act on them or check them.

**Why it happens.** A vague request leaves the model free to fall back on the most common business phrasing it knows.

**What to do.**

1. Ask for the fact behind each phrase: who, how much, by when.
2. Replace opinions with limits. "Cut the fluff" works poorly. "Use only sentences that state a date, an amount or an owner" works better.
3. When you ban a word or style, name what to use in its place.

### Skipped work

**What it looks like.** You asked for several things and got only some of them, with no note about what was left out. Ten documents to summarize, and eight summaries. Three questions in one message, and two answers. The reply looks complete.

**Why it happens.** A request with many parts can run past what the model handles well in one pass, or past the length limit of a single reply. The model finishes cleanly and does not report what it dropped. Nothing in the reply is wrong, so there is no error to catch. The gap is what is missing.

**What to do.**

1. Name the missing part and ask for it alone. Do not ask for the whole job again.
2. For a long list, ask the model to number each item you requested and mark it done or not done. Check the count yourself.
3. Next time, split a large request into smaller ones and check each before you send the next.

## Problems in the session

### Lost instruction

**What it looks like.** A rule you set early, such as a word limit, a banned phrase or a required format, that recent replies no longer follow. Other signs often come with it: wording from a draft you rejected comes back, names or dates from different documents get mixed up, and replies grow longer and more generic.

**Why it happens.** The whole thread is sent to the model on each turn. As it fills with drafts, corrections and files, your early rules sit in the middle of a long transcript and compete with everything after them. Rejected drafts stay in the thread and keep pulling the model back.

**What to do.** Start with the cheapest reset and move up only if the problem returns. The three levels are under [Resetting a thread](#resetting-a-thread).

1. One lost rule in an otherwise sound thread: [restate](#restate).
2. A long thread on a single task: [summarize](#summarize).
3. The rule stays lost, or the app says the conversation is long: [start fresh](#start-fresh).

### Conflicting instructions

**What it looks like.** Two rules that cannot both be met, often set several turns apart: "cover every risk in the contract" and "keep it under 100 words". The reply tries to satisfy both and does neither well.

**Why it happens.** The model does not weigh the trade-off for you or point out the clash. It splits the difference.

**What to do.**

1. Decide which rule matters more.
2. Remove the other one, or say plainly which wins: "Length comes first. Give me the single biggest risk in two paragraphs."

### Partial file

**What it looks like.** The model answers as though it read a whole uploaded file, and misses or misstates something that is in it. Common with long PDFs, scans, spreadsheets and shared folders.

**Why it happens.** Many apps do not hand the model the full file. They search it and pass along the parts that look relevant. The model cannot tell you about pages it was never shown, and it may describe them anyway. The same happens with earlier chats and project documents that the app searches for you: the model may have seen only excerpts.

**What to do.**

1. Paste the section that matters straight into the chat as text.
2. Or test what was read before you rely on it. Ask for the first sentence of a page you pick, and compare the answer with your file.
3. For a long paste, ask for the first and last sentence of what you pasted. If either is wrong or missing, the paste did not fit. Split it into parts.
4. For a table or spreadsheet, ask how many rows and columns it read and for the first and last row, then compare.

### Outside material

**What it looks like.** A name, figure or fact appears that you did not supply anywhere in this thread. It may come from another project, or the model may have made it up.

**Why it happens.** Some apps save notes about you across chats, or attach project files and saved instructions before you type anything. Material from one piece of work can surface in another weeks later. A model can also fill a gap, such as a contact's name or a current price, with something that sounds right.

The audit can only see that the fact is not in the thread. It cannot see where the fact came from, so you have to check.

**What to do.**

1. Replace the fact with the correct one, from your own records.
2. Open the app's memory or personalization settings. Delete saved entries that name specific clients, projects or figures.
3. Check the files and instructions attached to the project or workspace you are in. Remove what does not belong to this task.
4. For sensitive work, consider turning saved memory off.

### Mixed thread

**What it looks like.** One thread that has covered several unrelated tasks: a vendor dispute, then a budget memo, then a client email.

**Why it happens.** Everything from the earlier tasks stays in the thread and shapes each new reply. The signs are the same as for a lost instruction. The cause is the habit of reusing the thread.

**What to do.**

1. Give each task its own chat.
2. When the topic changes, open a new chat and carry over only what the new task needs, in a [handoff summary](#start-fresh).

### Unchecked chain

**What it looks like.** Several steps run one after another, such as extract, then outline, then draft, then polish, and you did not review the output of one step before the next began.

**Why it happens.** Each step takes the last step's output as fact, so errors add up. Five steps that are each right 90% of the time give a correct end result about 59% of the time.

The audit names an unchecked chain only when it can point to work at risk. More often it reports the damage the chain did, usually as a [Carried error](#carried-error).

**What to do.**

1. Stop the chain where it is.
2. Go back to the earliest step you did not check, and check it against the source.
3. From here on, approve each step's output before you start the next.

### Sensitive data

**What it looks like.** The thread contains private details about a named person, such as health, pay, a home address or an ID number; passwords or access keys; or anything you supplied that is marked confidential. Ordinary business content, such as a client's name or a budget figure, is not reported unless it is marked confidential. The result gives you the turn and the type of data, with a fix. It does not repeat the data.

The audit cannot know whether your tool is approved for this data. Only you can answer that. A paid personal plan is not the same as an account your organization has approved.

**If the tool is approved for this data,** no action is needed.

**If it is not, or you are not sure:**

1. **Stop.** Send nothing more in that thread. Each new message adds to the record.
2. **Do not delete the chat.** Deleting hides it from you. It does not undo the exposure, and it can remove the record your organization needs.
3. **Write down** what was shared, which tool and which kind of account, and the date and time.
4. **Report it** to your IT or security contact, or your manager, under your organization's policy.
5. **Leave the rest to them:** settings checks, contact with the vendor, and any notice to clients or regulators.

This is practical guidance, not legal advice. Duties differ by country, contract and employer.

## Resetting a thread

Three levels, cheapest first.

### Restate

At the bottom of the thread, ask the model to pause the task and list, using only what is visible in the thread: the rules you set that still apply, the facts you confirmed with their sources, the decisions made and why, and the next task. Ask it to mark anything it is unsure of and to add no facts. Correct the list against your own notes, then send the corrected version as a new message.

The clutter above it stays in the thread, so move up a level if the problem comes back.

### Summarize

Ask for a summary you control, before the app writes one for you. Tell the model to copy word for word every rule you set, every quote from a source with its document and page, every figure, date and name, and any text you approved. Then have it list the decisions made with the reason for each, and what it left out.

Summaries tend to lose the same things: exact figures, quoted wording, the exceptions to a rule, which document a fact came from, and the reason for a decision. Check each against your notes. If something is missing, paste it back yourself. Do not ask the model to recall it.

### Start fresh

Open a new chat and paste a handoff summary as the first message. This is the only level that clears the thread completely.

A handoff summary holds:

- the facts you verified, each with its source;
- the rules still in force;
- the decisions made, and why;
- any approved text, word for word;
- open questions.

Leave out rejected drafts, your corrections, and instructions you later replaced. Remove or mask names and other sensitive details before you paste. The test: a colleague who reads only that page could continue the work.

## Where this comes from

Checkweigh is adapted from *Calibrated Delegation: Guiding and Bounding Generative AI in Real-World Knowledge Work* by Mark Fellows, which treats these problems and their fixes at greater length.
