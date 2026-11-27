# ui-wording

A skill for [Claude Code](https://claude.com/claude-code) that makes it **write the texts inside a program so the person using the program cannot misread them**: messages, buttons, labels, dialogs, and mails the program sends.

An assistant that writes these texts has habits that confuse people. It writes "it" where two things could be meant. It says "Nothing needs to be done" in place of what does happen. It lets internal words such as "build" and "state" reach the screen. It leaves out who did something and what the person can do next. This skill gives the assistant 13 rules against those habits, each with a before and after example.

> **Claude Code** is Anthropic's coding assistant that runs in your terminal. A **skill** is a set of instructions it loads when a task calls for them, or when you type a `/` command.

## The skill

| Command | What it does |
|---|---|
| `/mock-ui-wording` | Loads the 13 rules. Claude Code then follows them for every text it writes, changes or reviews that a user of a program will read. |

Claude Code also loads the skill by itself when a task involves such a text. It is not for chat answers; the sibling skill [speak-well](https://github.com/panuakdet-gmail/mock-speak-well) covers those.

## The rules, in short

| # | Rule | Before | After |
|---|---|---|---|
| 1 | A pronoun needs exactly one possible noun | The app uploads the file once it is ready | The app uploads the file once the file is ready |
| 2 | Name who acts | Your account was closed | Your administrator closed your account |
| 3 | Say what happened, why, and what to do | Sign-in failed. | The password is wrong. Type the password again, or click Reset password. |
| 4 | Say what happens, and avoid the word "nothing" | Nothing more to do. | You can close this page. |
| 5 | True in every case that shows the text | Your payment was declined by your bank (also shown for a lost connection) | The payment did not go through. Check the connection and the card, then try again. |
| 6 | One name per thing | "Waiting requests" in the heading, "pending items" below it | "Waiting requests" in both |
| 7 | Read each word as the user will | This build has no token in the store | This copy of the app cannot sign in. Install the newest version. |
| 8 | Check a name for a second meaning | Enter key… | Enter license key… |
| 9 | Prefer a person as the subject | This request waits for approval | Your manager has not approved this request yet |
| 10 | Limits state the consequence | Free trial until 5 March | The free trial runs until 5 March. After that date, the app opens files but cannot save them. |
| 11 | State the reason and the time | The upload is paused for now | The upload is paused until this computer is on Wi-Fi. |
| 12 | Instructions name the control | Try again | Click Check again |
| 13 | Write for the moment the reader is in | To delete this file, press Delete (after the person already pressed Delete in a mail) | Press Delete once more to confirm. |

The skill file holds the full rules, with the cases where an exception is fine. For example, passive voice is fine in "The file is saved", and a bare "Not found." is fine under the person's own search box.

## What you need

- [Claude Code](https://claude.com/claude-code), Anthropic's assistant for your terminal. Install it first, because the skill runs inside it.

## Installing

Options 1 to 3 are for Claude Code. Option 4 is for other agents such as Codex or Gemini CLI. Pick one.

### Option 1 — ask Claude Code to do it

This is the easiest way, and you do not need a terminal. Open Claude Code and paste this:

```
Please install the Claude Code skills from https://github.com/panuakdet-gmail/mock-ui-wording.

1. Download the repository, with its full history, to a temporary folder.
2. For each folder inside its skills/ folder, look for a folder with the same name in ~/.claude/skills/.
   - If there is none, copy the folder there.
   - If there is one, and every file in it matches a version that was once published in this repository, replace it with the new version.
   - If there is one, and it matches no published version, I have edited it. First move my copy to ~/.claude/skill-backups/<folder name>-<today's date>/. Then install the new version, show me what I had changed, and offer to merge my changes into it.
3. Delete the temporary download and tell me what you installed or updated.
```

Claude Code asks your permission before it changes anything. When it has finished, restart Claude Code.

**To update later**, paste the same prompt again. If you changed the skill yourself, your version is saved first, and Claude Code offers to merge your changes into the new one.

### Option 2 — install as a plugin

Choose this if you want Claude Code to handle updates for you. Inside Claude Code, run:

```
/plugin marketplace add panuakdet-gmail/mock-ui-wording
/plugin install ui-wording@ui-wording-skills
```

To update later, run `/plugin marketplace update ui-wording-skills`. Do not also use Option 1, otherwise the skill is installed twice.

### Option 3 — copy the folder yourself

In a terminal:

```bash
git clone https://github.com/panuakdet-gmail/mock-ui-wording.git
mkdir -p ~/.claude/skills
cp -R mock-ui-wording/skills/mock-ui-wording ~/.claude/skills/
```

Then restart Claude Code. To update, delete the downloaded `mock-ui-wording` folder and run the same commands again. This replaces the installed folder, so any changes you made to it are lost.

### Option 4 — ask another agent to do it

Open Codex, Antigravity, Gemini CLI, or whatever agent you use, and paste this:

```
Please install the skills from https://github.com/panuakdet-gmail/mock-ui-wording for this agent.

1. Download the repository, with its full history, to a temporary folder.
2. Each folder inside its skills/ folder is one skill. Install each folder whole, including subfolders such as assets/, because the instructions use those files.
3. The skills were written for Claude Code, so adapt only the packaging: register each one the way this agent handles reusable skills or commands, so I can run it by name. Do not change the instructions inside each SKILL.md.
4. Before you install each skill, check whether I already have it.
   - If I do not, install it.
   - If I do, and its files match a version that was once published in this repository, replace it with the new version. Ignore packaging changes that an agent made when it installed the skill.
   - If I do, and it matches no published version, I have edited it. First copy my version to a backup folder outside the place this agent loads skills from, and tell me where it is. Then install the new version, show me what I had changed, and offer to merge my changes into it.
5. Delete the temporary download. Then tell me what you installed or updated, and how to run each skill here.
```

**To update later**, paste the same prompt again.

## Using it

Ask for the work as usual. Claude Code loads the skill when the task involves a text that users read:

```
Add an error message for when the upload fails.
```

To review texts that already exist, name the skill and the file:

```
/mock-ui-wording review every message in src/texts.py
```

To make sure the skill is always used in one project, add this line to the project's `CLAUDE.md` file, which holds the standing instructions Claude Code reads in that project:

```
Before writing or changing any text a user of this program reads, load the skill mock-ui-wording.
```

The same file is the place for the project's own fixed words, such as the one name each thing has. Those win over the examples in the skill.

## What it produces

No files of its own. For new work, the texts in your program follow the rules. For a review, Claude Code reports each change as a table, and lists separately any text that is still false in some case:

```
| Key            | Old text                              | New text                                                    | Why                                   |
|----------------|---------------------------------------|-------------------------------------------------------------|---------------------------------------|
| upload.paused  | The upload is paused for now.         | The upload is paused until this computer is on Wi-Fi.       | "for now" gave no reason and no end.  |
| request.wait   | Opens once it is approved.            | The app opens once your manager approves the request.       | "it" could be the app or the request. |
```

When a text exists in two languages, both are changed together. A text that makes its screen overflow is not treated as finished.

## Credits

The rules were collected by the author from a review of the texts in one of the author's own programs. No text from another source is included.

The sibling skill for chat answers is [speak-well](https://github.com/panuakdet-gmail/mock-speak-well), by the same author.

## Licence

MIT, see [LICENSE](LICENSE). It covers the text in this repository. It does not cover the idea of writing clearly for users, which belongs to no one.
