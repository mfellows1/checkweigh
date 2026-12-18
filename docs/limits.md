# Limits

Checkweigh is a quick reading of a chat session by the model you have been working with. It is useful because it is quick and runs where the work is. It is limited for the same reasons.

## The model is checking its own work

The result is written by the same model that wrote the replies. Models tend to agree with the person they are talking to. They can miss their own mistakes, or report that they followed a rule they broke. Treat each finding as a lead to check, and find each quoted sentence in the thread yourself.

## It sees only what the app shows the model now

- **Long threads.** Apps condense or drop the early turns of a long thread. In testing this happened in ChatGPT, Claude and Gemini. The result says "Early turns not visible" when the model notices, but it may not always notice.
- **Old threads and switched models.** The audit may see little or none of the conversation. Run it in a session you are still working in, on the model you have been using.
- **Now is not then.** What the model sees now may not be what it saw when the work was done. A partial view does not show whether the earlier work was affected.
- **Search results.** Source links and search results from earlier turns are often dropped, so a claim that was sourced can look unsupported. Such findings should be marked UNCERTAIN.
- **Files, project documents and earlier chats.** These are often searched, not read in full. The audit can report it when the model admits this, but it cannot read what was never loaded.
- **Hidden instructions and saved memory.** Instructions set by the app, and memory saved from other chats, are not reliably visible to the audit.

## It is not a fact-check

The audit compares the replies with what is in the thread. It does not look facts up. A wrong figure that nothing in the thread contradicts can pass. Sometimes the model flags a claim from its own knowledge. Treat that as a lead, not a correction.

## It reports a short list

It lists three findings at most, most serious first. Long working threads often have more, and the ranking is rough. Ask for the rest: the model looks again and may name different ones. The same thread can give different results on different runs or models.

## Some findings are judgement calls

Mixed thread is reported when tasks look unrelated, even before anything has gone wrong. Whether two tasks belong together is yours to decide. Turn numbers are approximate when early turns are not visible.

## It adds to the thread

The audit and its reply become part of the conversation. A model can hold only so much of a conversation at once, and the audit takes some of that room: the prompt is about 750 words and the result up to 200. Any thinking the model does to produce the result, and any follow-up such as asking for the findings not listed, adds to your usage too (often counted in tokens) and counts toward your plan's limits.

In a long thread, that extra text can bring forward the point where the app condenses or drops early turns. The audit's wording can also shape later replies. So run it when you have a reason to, not after every turn, and take it out afterwards: in most apps, editing the audit message into your next real request removes the audit and its reply.

If you know sensitive data went into a tool that is not approved for it, do not run the audit there. See [Sensitive data](findings.md#sensitive-data).

## Where it was tested

English-language knowledge work, in the ChatGPT, Claude and Gemini apps and through their APIs, in December 2026. Apps and models change often, and results may differ.

Checkweigh is not legal, compliance or security advice.
