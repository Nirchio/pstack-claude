# Start a new app with pstack-claude

For Claude. The Owner named this harness in a project's instructions, or in a message, and described an app. That is all they should have to do. You do the rest, and this page says how.

The Owner thinks in goals and doesn't read code. Write in plain words and keep messages short. Never ask them to fill in a blank, edit a file, type a command or open a pull request.

## 1. See what is already there

- **The project already has the app's repository, and `.claude/pstack-version` is on its main branch:** the app is set up. Stop reading here and follow the project's instructions and the app's own rules.
- **The project's instructions name another harness too:** ask which one to use. An app has one harness, because their rules contradict each other.
- **Otherwise,** open this harness: add Nirchio/pstack-claude to your session if you don't have it, and read what step 4 names. It's only for reading. Never push to it, and never use it as the app's repository.

One thread does the whole setup. If another one is already doing it, leave it to that one.

## 2. Ask for one yes

Work out the rest from what the Owner wrote. If they didn't say what the app does, ask that and nothing else. Choose everything else yourself and say what you chose.

Send one message of at most half a page, and ask for a yes with a decision card if you have one:

- the app's name, and its repository's name in small letters with dashes
- what you understood: what it does, who it's for, and the device they'll mostly use
- three to five things that must always stay true of the app, in words a person can check
- the first thing you'd build, once the setup is done
- how you'll work: on your own once a task is clear, with the Owner merging every change

Create nothing before that yes. It covers everything in the message, so don't ask again for any part of it.

## 3. Get the app a repository

If the project has a repository for this app, use it. If not:

1. If you have a tool that may create a repository, create a private one. If that is refused, don't look for another way in.
2. Otherwise send the Owner this link with the name filled in, and say: "Tap **Create repository**, then come back and write: done."

   `https://github.com/new?name=APP-NAME&visibility=private`

3. Add the repository to the project, not only to your session: `add_repo` with `access: "push"` and `save_to_project: true`. Tell the Owner that a card will ask them to allow it.
4. If you can't reach it, the Claude GitHub App doesn't cover new repositories yet. Ask the Owner to open https://github.com/settings/installations, choose **Configure** next to Claude, and pick **All repositories**. They do that once, for every app after this one too. If they'd rather not, they add only this repository there.

A new repository is empty, and a pull request needs something to compare with. So if it has no commits at all, and only then, push one commit to `main` with a `README.md` of two lines: the app's name and what it does. That is the only time you write to `main`. If it has any commit, leave `main` alone.

## 4. Put the harness in

pstack is a set of skills. Cloud threads load the skills in an app's own repository, but they don't install plugins or run hooks from it. So copy the skills in.

1. On a new branch of the app, in its folder, with `PSTACK` set to the folder of this repository:

   ```
   mkdir -p .claude/skills .claude/agents
   cp -R "$PSTACK/plugins/pstack/skills/." .claude/skills/
   cp "$PSTACK"/plugins/pstack/agents/*.md .claude/agents/
   git -C "$PSTACK" log -1 --format='pstack-claude %H %cs' > .claude/pstack-version
   ```

   If the app already has a skill or an agent with one of these names, keep the app's and ask the Owner.
2. Put the box below at the end of the app's `CLAUDE.md`, with the words in capitals filled in. Make the file if there is none.
3. In an empty repository, add the smallest app of the right kind that runs: one screen with the app's name, and one test that opens it. Unless the Owner's description says otherwise, make it a web app that works on phones and computers. Add a GitHub workflow that runs the tests on every pull request.
4. Run the tests, and open the app the way a person would. Keep a picture.
5. Add this to the project's instructions, under the "Harness:" line: "The app is set up. Follow CLAUDE.md in OWNER/REPOSITORY." If you can't change the instructions, ask the project's main chat to do it, with the Owner's yes attached.

```text
# How we work on APP NAME

APP NAME: WHAT IT DOES. The Owner mostly uses it on MAIN DEVICE.

This app uses pstack, copied into `.claude/skills/` and `.claude/agents/`. `.claude/pstack-version` says which version.

- When a task touches more than one file, involves a design choice, or is a bug whose cause isn't known, read `.claude/skills/poteto-mode/SKILL.md` and follow it. Do smaller tasks directly and check them in the running app.
- Where a skill says `pstack:<name>`, use the skill or agent called `<name>`.

These rules win over every skill:

- Only the Owner merges and publishes. Never merge, queue a merge, turn on auto-merge or push to main. A pull request stops at "ready to merge".
- The Owner doesn't read code. Report in plain words, at most half a page: what changed, pictures or a recording of the running app, what failed or wasn't tested, and one or two things to try.
- Ask the Owner before anything that is hard to undo, costs money, or changes what the app is for.
- Never weaken or skip a test to get it green.

What must always be true of this app:

- ONE LINE FOR EACH THING THE OWNER AGREED
```

## 5. Hand it over

Open one pull request with the whole setup. Then send one message:

- the first line: ready to merge, or what is missing
- what was put in, in two or three sentences
- what you ran and what came out, and anything you couldn't test
- that nothing here is blocked automatically: pstack is a way of working, so the Owner's merge is the safeguard
- the link, and: "Open it, tap **Merge pull request**, then **Confirm merge**."

If GitHub couldn't run its checks, say so. A check that didn't run is not a green one.

The Owner merges. After that, start a new thread for the first thing to build, because rules, skills and agents load when a thread starts.
