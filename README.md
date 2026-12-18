# Checkweigh

A quick check on a working session with an AI chat tool.

You ask for an audit in the chat you are working in, either by pasting one message or, in Claude or Gemini, with a short request. The model reads back through the conversation and reports up to three problems that could put your work at risk. Each comes with the turn where it started, a quote that shows it and a one-line fix. If it finds nothing, it says so in one line.

Checkweigh is for people who use ChatGPT, Claude, Gemini and similar tools for real work: research, analysis, drafting and review. It needs no coding.

## What it looks for

Twelve problems, named the same way every time:

| In the replies | In the session |
| --- | --- |
| Unsupported claim | Lost instruction |
| Deference | Conflicting instructions |
| Carried error | Partial file |
| Empty wording | Outside material |
| Skipped work | Mixed thread |
| | Unchecked chain |
| | Sensitive data |

The [findings page](docs/findings.md) explains each one: what it looks like, why it happens and what to do about it.

The audit reports a problem only when it can name the fact, figure or decision in your work that is wrong or at risk. Matters of style and problems already fixed are left out, so a short result is normal.

## When to use it

- A long session is drifting: replies are getting vaguer, or rules you set early are being ignored.
- You are about to rely on the output: send it, publish it or build on it.
- Something feels off and you cannot say what.

## Two ways to use it

- **Paste the prompt.** Paste the audit prompt into the chat you are working in. This works in any AI chat app and needs no setup. The steps are below.
- **Install the skill.** Claude and Gemini can load Checkweigh as a skill, so it is there whenever you ask for it. See [Install the skill](docs/skill.md).

Both use the same instructions and give the same result.

## Paste the prompt: two steps

1. **Open the chat you are working in.** Keep the model you have been using, with its thinking or reasoning setting as it is.
2. **Paste the audit prompt.** Open [`prompt/audit_prompt.txt`](prompt/audit_prompt.txt), copy all of it, and paste it into your chat as a new message.

## After you run it

These steps are the same for the prompt and the skill.

1. Read the first line of the result, including the "Reviewed:" part. See [Reading the result](#reading-the-result).
2. For each finding, find the quoted sentence in the thread yourself, then follow the Details link to the findings page.
3. When you are done, take the audit out of the thread. In most apps you can edit the message that asked for the audit and replace it with your next real request. That removes the audit and its reply, so they do not shape the replies that follow.

## Reading the result

The first line tells you what the audit could see and what it found. Text in quotes below is what the audit writes.

- **"No issues found."** Nothing in the visible thread met the bar. This is not a sign-off: you still check dates, figures, names and citations against their sources.
- **"[number] issue(s) found."** Up to three findings follow, most serious first.
- **"+[number] more not listed."** There were more. Ask for them in the same chat. For example, type: *List the 2 more not listed, in the same form.* The model does not keep a list. It looks again, which can take a minute, and may name different ones.
- **"Early turns not visible."** The model can no longer see your first messages, usually because the app has condensed a long thread. Turn numbers then count from the first turn it can see. The [findings page](docs/findings.md#before-you-act-on-a-result) says what to do.
- **"Cannot audit."** The model cannot see the earlier conversation at all.
- **"UNCERTAIN"** after a finding's name means the model is not sure. Check it before you act on it.

Always check the "Reviewed:" part. If it does not cover your earlier turns, the result tells you nothing about them.

## What testing showed

Checkweigh was tested in December 2026 in two ways:

- automated runs on 20 invented test threads with problems planted in them, across nine models from Anthropic, Google and OpenAI (more than 500 audits);
- ten real working sessions in ChatGPT, Claude and Gemini.

What that means for you:

- **Run it in a session you are still working in, on the model you have been using.** In an old thread, or after switching models, the audit saw little or none of the conversation.
- **Expect long threads to lose their early turns.** This happened in all three apps. When it does, the model doing your work cannot see those turns now either.
- **Leave thinking on.** Turning thinking off made results worse. Turning it up, or switching to the strongest model, did not catch more.
- **Avoid the lightest, fastest models for this.** The lightest model tested was unreliable.
- **Expect a few seconds to a minute.** Through the API, everyday models took about 7 to 20 seconds and the strongest models 30 to 60 seconds.
- **In long working threads, ask for the rest.** In one real session, asking for the "+2 more" turned up five further real problems.

## What it cannot do

The result is written by the model you are auditing, so it can be wrong, and it sees only what the app shows the model now. Read [Limits](docs/limits.md) before you rely on it.

## Files

| File | What it holds |
| --- | --- |
| [`prompt/audit_prompt.txt`](prompt/audit_prompt.txt) | The audit prompt you paste |
| [`skills/checkweigh/SKILL.md`](skills/checkweigh/SKILL.md) | The skill, holding the same audit |
| [`docs/skill.md`](docs/skill.md) | How to install and use the skill |
| [`docs/findings.md`](docs/findings.md) | What each finding means and how to fix it |
| [`docs/limits.md`](docs/limits.md) | What the audit cannot see or do |

The first line of every result names the version, so you can tell which version of these pages applies. The prompt and the skill in one release always run the same audit.

## Author and how AI was used

Checkweigh is by Mark Fellows.

Mark designed and directed the project. He set its scope and rules, chose the twelve findings, made every decision on the prompt and the skill, and ran the real-session trials.

Claude, an AI model made by Anthropic, was used throughout as a working assistant. It drafted the prompt, the skill and the documents in this repository, including this page, wrote the invented test threads and the test scripts, and scored the automated test runs. The automated tests ran the audit on nine models from Anthropic, Google and OpenAI.

## License and citation

The prompt, the skill and the documents are licensed under [CC BY 4.0](LICENSE): you may use and adapt them, including commercially, if you give credit.

To cite: Mark Fellows, *Checkweigh: a session audit for AI chat tools*, version 1.0, December 18, 2026, https://github.com/mfellows1/checkweigh. A machine-readable citation is in [`CITATION.cff`](CITATION.cff).
