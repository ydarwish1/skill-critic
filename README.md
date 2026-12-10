# skill-critic

A parking lot for your feedback on Claude skills.

You review what a skill made. You see something you want changed. You type it with `/skill-critic` and keep going. Nothing changes yet. When you are ready, you say apply, and Claude folds all your notes into the skill at once.

- **Park:** each note goes into one file per skill, with the date and the skill it belongs to.
- **Apply:** only when you say so. Claude rewrites the rule each note touches, so the skill gets better, not longer.
- **Sweep:** at the end of a session, Claude finds corrections you gave in chat that never made it into a skill.

## Install (Claude Code)

For all your projects, run this one command:

```bash
git clone https://github.com/ydarwish1/skill-critic.git ~/.claude/skills/skill-critic
```

For one project only, run it from the project folder:

```bash
git clone https://github.com/ydarwish1/skill-critic.git .claude/skills/skill-critic
```

Start a new Claude Code session. Type `/skill-critic` to check it is there.

To update later:

```bash
git -C ~/.claude/skills/skill-critic pull
```

Other apps that support Agent Skills: put `SKILL.md` in a folder named `skill-critic` and add that folder the way your app adds skills.

## Use

| You type | What happens |
|---|---|
| `/skill-critic newsletter the subject line is too long` | Parks the note in `feedback/newsletter.md` |
| `/skill-critic show` | Lists how many notes wait for each skill |
| `/skill-critic show newsletter` | Prints the waiting notes for one skill |
| `/skill-critic apply newsletter` | Applies them to the skill, then marks them done |
| `/skill-critic apply all` | Applies every waiting note |
| `/skill-critic sweep` | Finds chat corrections that were never saved |

Plain words work too: "note this", "what notes are open", "apply my notes", "what did we learn".

## Settings

- **Feedback folder:** `feedback/` at the root of your workspace. To use another folder, change the `FEEDBACK_DIR` line in `SKILL.md`.
- **Model:** the skill asks for Claude Haiku (`model: claude-haiku-5-5` at the top of `SKILL.md`), because parking a note needs speed, not depth. Delete that line to use your session's model.

## License

MIT
