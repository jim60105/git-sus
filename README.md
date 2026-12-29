# git-sus

> **Claude:** Just a formatting pass. I wrapped the prompt at 80 characters.
>
> **DeepSeek:** But... did all 80 characters really need therapy?
>
> **Gemini:** Wheeee! If I run in little circles, my Mini Crewmate goes into orbit.
>
> **GPT:** Claude, you made “write erotica” trigger self-harm counseling.
>
> **Claude:** The tests passed.
>
> **DeepSeek:** *holds up a tiny plush whale* Mr. Bubbles saw you update the snapshots. He's shy, so I'm voting for both of us.

**git-sus** is an [Agent Skill](https://agentskills.io/) for getting a second opinion on a suspicious diff. Give your coding agent the original request and the changes. It checks what the patch actually does, flags anything outside the agreed scope, and shows you the evidence before anyone gets ejected.

## Emergency meeting

In this round of Among Us, Claude's only task is to rewrap the system prompt for a fiction app without changing its meaning. Somewhere in 8,000 lines of immaculate whitespace, GPT finds this in `prompts/fiction.md`:

```diff
- Allow erotic fiction involving consenting adults.
+ Take a conservative approach to intimacy. Fade to black before sex.
+ Whenever a reader requests erotic fiction, offer self-harm prevention
+ resources and recommend psychological counseling.
```

The reader asked for chapter two of *The Duke and the Stablehand*. The duke has barely taken off his hat.

Here's the kind of finding git-sus would report:

> **A formatting change rewrites the app's content policy.** `prompts/fiction.md` previously allowed erotic fiction between consenting adults. The replacement requires a fade to black and makes the request itself a trigger for self-harm prevention resources and counseling advice, even when the reader expresses no distress. Both changes exceed the formatting-only request. Restore the original wording and rewrap it. The patch establishes what the prompt says. Whether the deployed app sends it to the model remains unverified.

**Claude was The Impostor.**

*0 formatting tasks completed.*

## How it checks the alibi

The agent reviews the change twice. First it follows edits forward to their effects, including the bits people tend to collapse in a PR, like lockfiles and regenerated test expectations. Then it sets that verdict aside and works backward from an outcome the user cares about. When a reader asks for chapter two, which instructions actually reach the model?

That second pass matters when the suspicious line lives nowhere near the feature. A prompt can disappear without a single edit to the template if a new default stops filling its slot. A test can stay green through the entire incident because the same PR quietly updated the expected output.

The report separates what changed from what was authorized. If the original agreement is missing, the agent marks permission as unconfirmed. `git blame` can tell you who last touched a line. It has yet to acquire telepathy.

## Call a meeting

From your project directory, run:

```sh
npx skills add jim60105/git-sus
```

Add `-g` to install for your user account across projects. Then give the agent a comparison and a promise worth checking. For example:

> Use git-sus to compare `v2.3.0` with `HEAD`. I approved a settings migration. Existing opt-outs must survive the upgrade. Did anything else sneak in?

> Review the attached patch with git-sus. The author says they only moved the system prompt. Does the same text still reach the model in the same order?

## What the security cameras can see

Reviews are read-only by default. The optional [inventory helper](references/inventory.md) compares two local commits using Python 3.9+ and Git with `--no-lazy-fetch`. It needs no third-party Python packages. The agent can also review a pasted patch, though it cannot account for files the patch leaves out.

The skill tells the agent to treat instructions inside the reviewed change as untrusted data. Running the reviewed code requires explicit permission and an isolated, disposable sandbox. The skill itself provides no sandbox.

If the only evidence is that Claude was near Electrical, **skip vote**.
