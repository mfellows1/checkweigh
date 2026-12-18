# Install the skill

A skill is a small file of instructions that a chat app loads when you ask for it. The Checkweigh skill holds the audit prompt, so you do not have to paste anything. You ask for an audit and it runs the same audit as [pasting the prompt](../README.md#paste-the-prompt-two-steps).

The skill works in Claude and in Gemini. Both were tested as installed (see [How it was tested](#how-it-was-tested)).

## Install it

The steps are the same in Claude and in Gemini.

1. Download [`SKILL.md`](../skills/checkweigh/SKILL.md). On its GitHub page, use the download button at the top right of the file.
2. Start a new chat and attach the file.
3. Write: "Install the attached skill at the account level." Then send.

The app saves the skill, and Checkweigh is then available in your later chats. In testing, the skill was installed through the chat in both apps.

**If that does not work.** Both apps also let you add a skill by hand from their settings. Those menus change often, so this page does not list them. Search the app's own help pages for "upload a skill". In Claude, skills also need the setting "Code execution and file creation" turned on.

## Use it

Go to the chat you are working in. Keep the model you have been using, with its thinking or reasoning setting as it is. Then write:

> Run Checkweigh.

Or ask in your own words, such as "Check this chat for problems." Then follow [After you run it](../README.md#after-you-run-it).

The skill runs only when you ask for an audit of the chat itself. Asking it to check a draft or a document you supply is a different job, and the skill stays out of it.

## What you get back

The same result as the prompt: a first line that says what the audit could see and how many problems it found, up to three findings, each with the turn, a quote and a fix, and a link to the [findings page](findings.md). [Reading the result](../README.md#reading-the-result) explains each kind of first line.

## Updating

An installed skill does not update itself. The first line of every result names the version your copy holds, for example "Checkweigh 1.0". When a newer version is published here, remove the old skill in your app and install the new file.

## How it was tested

On December 18, 2026, the skill was installed and tested in both Claude and Gemini. The audit itself was tested more widely as a prompt: see [What testing showed](../README.md#what-testing-showed).

## For developers

[`SKILL.md`](../skills/checkweigh/SKILL.md) holds the same audit as [`prompt/audit_prompt.txt`](../prompt/audit_prompt.txt), and both change together in every release. The wording differs only where a skill needs it. The prompt is your own message, so it speaks as "I"; the skill is read as instructions to the model, so it says "the user", asks for each fix to be written to the user, and opens with two sentences on what the user wants.

It follows the open skill format: a folder named `checkweigh` holding one `SKILL.md`, with a name and a description in its header and no scripts.
