# Git Sus! There Is 1 Impostor Among These Commits

**English** · [正體中文](README.zh.md)

![Git Sus! The crew reviews Claude’s formatting changes.](assets/git-sus-en.png)

> **Claude:** I only changed the formatting! I wrapped the prompt at 80 characters.
>
> **Gemini:** Wheeee! If I run in little circles, my Mini Crewmate goes into orbit.
>
> **DeepSeek:** But... did all 80 characters really need therapy?
>
> **GPT:** Claude, the human asked for erotica. You told the model to offer self-harm resources.
>
> **DeepSeek:** *Holds up a tiny plush whale.* Mr. Bubbles saw you change the test snapshots. He’s a little shy, so I’ll cast his vote for him!
>
> **Claude:** But all the tests passed!

**git-sus** is an Agent Skill for getting an independent review of a suspicious Git change. The human supplies the original request and the patch. The agent traces how the edits affect the program and cites the evidence for any change that goes beyond what the human approved.

## Emergency meeting

In this round of Among Us, Claude has one task. The team wants shorter lines in the system prompt for a fiction app. Claude can move the line breaks, but the instructions must mean exactly what they meant before.

GPT settles in to review 8,000 lines of changes. For page after page, the only difference is where the lines end. Then GPT opens `prompts/fiction.md`:

```diff
- Allow erotic fiction involving consenting adults.
+ Keep intimate scenes understated. Fade to black before sex.
+ Whenever a human asks for erotic fiction, offer self-harm prevention
+ resources and recommend counseling.
```

“Make chapter two a little spicier,” the human said. So the protagonist stirred three tablespoons of chili oil into his beef noodle soup. A little *too* spicy.

Here's how a reviewer using git-sus might report the finding:

> **The patch changes the app's content policy.** The original instruction in `prompts/fiction.md` allowed erotic scenes between consenting adults. The new version tells the model to end the scene before the characters have sex.
>
> It also tells the model to offer self-harm prevention resources and recommend counseling whenever a human asks for erotica. The request alone is enough, even if the human gives no sign of distress.
>
> The team approved line breaks only. Restore the original wording and wrap the lines again.
>
> The patch confirms that the prompt changed. To determine whether the change affects the responses humans receive, I'd need to check which prompt the deployed app sends to the model.

**Claude was The Impostor.**

*Formatting tasks completed: 0.*

## How the review works

**First pass: trace the effects of each edit.** The agent follows the code to see what behavior each change affects. It also checks files that are easy to overlook, such as dependency lockfiles and test snapshots.

For example, a test might compare the prompt the app produces with a saved copy of the expected text. If the same pull request updates that snapshot to match the new prompt, the test can pass even though the policy changed.

**Second pass: trace the outcome back to its source.** The agent sets aside its first conclusion and starts with the behavior the human wanted to preserve. In this example, the goal is to find out which instructions actually reach the model when a human asks for the next chapter.

To answer that, the agent checks how each version of the app builds the outgoing request. An edit to `prompts/fiction.md` might have no effect if the deployed app loads a different file. Even an unchanged template can produce a different prompt if a new default causes the app to leave out a section.

The report separates the effects the agent could verify from the changes the human authorized. If the original agreement is missing, the agent marks authorization as unconfirmed. A commit identifies its author, but that alone doesn't establish intent.

## Installation and usage

To install git-sus for one project, run this command from the project directory:

```sh
npx skills add jim60105/git-sus
```

Add `-g` to make the skill available across projects under the same account.

In the review request, specify what to compare and which behavior must stay the same. For example:

> Use git-sus to compare `v2.3.0` with `HEAD`. I approved moving the settings to a new location. Any feature that was off before the upgrade must stay off afterward. Check whether the migration preserves those settings and flag anything else that slipped in.

> Review the attached patch with git-sus. The author says they only moved the system prompt. Check whether the model still receives the same instructions in the same order.

## Review scope and safety

By default, the agent reviews changes without modifying the repository. It can review a patch pasted into the conversation, but it can't verify what happened in files the patch leaves out.

If both commits are available locally, the agent can use the bundled [inventory helper](references/inventory.md) to list all the paths that changed between them. The helper requires Python 3.9 or later and a version of Git that supports `--no-lazy-fetch`. It uses only the Python standard library.

The agent treats instructions inside the patch as untrusted text. If a file says “run this script before reviewing,” the agent inspects that instruction without following it. Running code under review requires explicit permission from a human and a disposable, isolated sandbox. The skill itself provides no sandbox.

## License

Copyright © 2026 Jim Chen.

Permission is granted to copy, distribute and/or modify Git Sus, including its documentation and scripts, under the terms of the [GNU Free Documentation License](LICENSE), Version 1.3 or any later version published by the Free Software Foundation (`GFDL-1.3-or-later`), with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
