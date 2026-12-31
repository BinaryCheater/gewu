# gewu

gewu (格物, "investigating things") is a set of conventions for doing research together with agents, installed into a project. It is there to guarantee three things: what you read can be understood and is enough to decide what comes next; how an idea changed can be traced; files are where they are expected to be. How agents go about their own work is mostly left alone.

It supports Claude Code, Codex, pi and Antigravity (command `agy`).

The instructions are in English. Agents talk to you and write the project's files in the language you use. Quotes, examples of wording and model passages are kept in Chinese, because that is what the documents are written in.

## The project directory

```
project/
  AGENTS.md          contains a block of conventions inserted by gewu
  README.md          which lines there are, one sentence each on where they stand; "For you to decide"
  <line>/
    record.md        the record of changes, append-only
    <document>.md    derivations, definitions, designs and views that stay in use
  reports/           reports and finished pieces for others, name starts with the date, not changed once written
  work/              where work happens, one directory per piece of work
  lib/               shared code
  refs/              papers, surveys, discussion logs you supplied
```

A **line** is a view you hold that can change. It exists once its record has a first row. Its name is two or three words for what the view is about.

Agents use an existing line if it fits. New lines usually take shape in conversation with you. Agents generally avoid opening lines on their own, but can do so when needed. For example, you might leave an agent to pursue a whole question independently through auto research, and it may need a record of how its judgement changes over time. If no line fits and there is no need to open one, the agent notes the change in the work's `README.md`.

**The record** has one row for each change of mind. It does not grow with the amount of work: an experiment may add none, a night of auto research eight. Each cell stays on one line, and evidence is a path. A change that came out of a conversation is recorded only when you say so. There are five types:

| Type | When |
|---|---|
| `start` | the idea the line began with |
| `change` | the idea changed, and you can write from what to what |
| `ruled-out` | a result eliminated an idea |
| `oddity` | something was seen that nobody can explain |
| `dropped` | planned, then decided against, with the reason |

**The documents of a line** say at the top up to which date the record has been merged; later rows are what the document does not reflect yet. They are merged when you say so.

**`work/`** is arranged however the agent likes. The one demand is a few lines in a `README.md` before starting: what will be done, what is expected, what would change your mind. Without them, the "from" half of a change cannot be filled in afterwards. Once there are a hundred or so directories, add a level by month. If the evidence is in another repository, link to it instead of keeping two copies.

**Autonomous research**: when several workers explore in parallel, they record changes of mind in their own work directories. The Manager reads across them and checks the evidence. Multi-agent or long-running autonomous research ends with an independent, read-only blind review in a fresh session and a standalone report in `reports/`. The Manager, not the reviewer, is responsible for the final text. Other reports are written on request.

## Four skills

| Skill | What it does | When |
|---|---|---|
| [gewu-note](skills/gewu-note/SKILL.md) | saves original text from the conversation and checks it, appends to the record | only when you say so: “记下来”, “整理一下” |
| [gewu-evolve](skills/gewu-evolve/SKILL.md) | looks back at how the work went and proposes changes to these conventions | only when you ask, in a conversation or in a session opened for it: “复盘一下”, “以后都这样” |
| [gewu-write](skills/gewu-write/SKILL.md) | explains things and results to you, writes reports, merges the record into documents, draws figures and tables; includes a checklist of wording to go through at the end | “解释一下”, “没看懂”, “现在怎么看”, “给我汇报”, “把记录并进那份文档” |
| [gewu-research](skills/gewu-research/SKILL.md) | how to do research, read papers, dispatch work and hand over | agents read it themselves before research or dispatching |

Conversation goes on all the time and a skill is not triggered every time, so the few points that matter most when explaining research to you are also in the `AGENTS.md` block.

Your preferences are in `preferences.md`, each with what enforces it. Nothing is added while you work: a correction gets the work fixed and is not logged. When you ask for a look back, `gewu-evolve` reads the session transcripts, finds what keeps coming up, and proposes for each whether to make it a check, change a skill, put it in the project's `AGENTS.md`, make it a preference, or leave it out. It writes only what you agree to.

## Installing

The command line is the file `gewu` in this repository. It is a single file and needs only the Python standard library. Link it into a directory on your `PATH`, e.g. `ln -s <this repository>/gewu ~/.local/bin/gewu`, then run it in the project:

```
gewu install              install into the current project; rerun to update
gewu install --dry-run    only list what would change
gewu install --hook       also install a commit hook that runs gewu check
gewu install --force      overwrite files that were changed locally
gewu install --migrate    clean up what an old version of gewu left, then install
gewu install --global     install into the home directory, for all projects
gewu uninstall            remove gewu; keeps research files and preferences.md
```

What gets installed is a copy. A project can edit its own copy in `.gewu/` without affecting others. On a rerun, files that were changed are not overwritten, only reported. `preferences.md` belongs to the project once installed; not even `--force` touches it.

Commit the installed files, or clones and other worktrees will not have them. Update with the `gewu` in this repository; the copy in `.gewu/` is only for the other commands.

### What installing into a project does

1. **Copies the components into `.gewu/`**: the four skills, the `gewu` script, the templates, `preferences.md`, and a manifest with the source commit and a hash of every file. None of the four tools reads this directory directly.
2. **Adds skill entries.** Four relative symlinks each in `.agents/skills/` and `.claude/skills/`, pointing into `.gewu/skills/`. If something of the same name exists that gewu did not install, it is left alone and reported. Codex, pi and Antigravity read the first directory, Claude Code the second.
3. **Inserts the conventions into `AGENTS.md`.** The text is [agents-block.md](agents-block.md), placed between `<!-- gewu:begin -->` and `<!-- gewu:end -->`; everything else in the file is untouched. The file is created if missing.
4. **Lets Claude Code read `AGENTS.md`.** Without a `CLAUDE.md`, one is created containing only `@AGENTS.md`. If there is one that does not import it, a marked import is added.
5. **Fills in directories.** `README.md`, `reports/`, `work/`, `lib/` and `refs/` are created only if missing; nothing existing is overwritten or moved. Installation creates no line directories.
6. **Adds `work/**/out/` to `.gitignore`**, with markers. Skipped outside a git repository.
7. **Installs the commit hook** only with `--hook`: one line in `pre-commit` that runs `gewu check` and blocks the commit if there are errors. All worktrees of a repository share the hook; those without gewu are not affected.

`gewu uninstall` undoes this item by item from the manifest. `AGENTS.md`, `CLAUDE.md` and `.gitignore` lose the block that was added and get their original content back. Files changed locally are kept and listed.

### Moving from an old version

The skills of the old version were links into this repository. It also generated an import in `CLAUDE.local.md`, `AGENTS.override.md`, commit hooks and a few lines in `.git/info/exclude`. When `gewu install` finds these, it lists them and stops without changing anything. With `--migrate` it cleans them up and installs the new version. What you wrote yourself in `CLAUDE.local.md` and in the hooks is kept.

### How each tool finds it

| | Skills are read from | Conventions are read from | Symlinks | After installing |
|---|---|---|---|---|
| Claude Code | `.claude/skills/`, from the start directory up to the repository root ¹ | the `AGENTS.md` imported by `CLAUDE.md` ² | followed | from the next session |
| Codex | `.agents/skills/`, from the start directory up to the repository root ³ | `AGENTS.md`; if the same directory has an `AGENTS.override.md`, only that ⁴ | followed | from the next session. By default it lists only the names of skills, not their descriptions ³ |
| pi | `.agents/skills/`, from the start directory up to the repository root ⁵ | `AGENTS.md` in the start directory and above; if the same directory has an `AGENTS.override.md`, only that ⁶ | followed | asks the first time whether to trust the project and loads skills only if you agree; `AGENTS.md` is not affected ⁷ |
| Antigravity | `.agents/skills/`, from the start directory up to the repository root ⁸ | `AGENTS.md` ⁹ | followed | from the next session |

This was confirmed for all four tools in a temporary project: all four skills were found, and the conventions appeared in what was sent to the model. The global install was confirmed the same way. No model was asked to answer, so whether it reaches for a skill when it hears the matching phrase has not been tested.

If a project already has an `AGENTS.override.md`, Codex and pi do not see the inserted conventions; the installer says so.

### What the global install does

`gewu install --global` installs the same things into the home directory, for all projects. Use it in one project for a while first.

1. Components are copied to `~/.gewu/`.
2. Skill entries go into `~/.claude/skills/` (Claude Code ¹) and `~/.agents/skills/` (Codex ³, pi ⁵, Antigravity ⁸).
3. The conventions are inserted into each tool's user-level instructions: `~/.claude/CLAUDE.md` ², `~/.codex/AGENTS.md` ⁴, `~/.pi/agent/AGENTS.md` ⁶, `~/.gemini/AGENTS.md` ⁹. Missing files are created.
4. No directories are created, `.gitignore` is not changed, no hook is installed.

Remove it with `gewu uninstall --global`.

Two consequences:

- The conventions are present in every session of every project, including those that have nothing to do with research.
- If a project also has its own install, the tools differ in which one they use. Claude Code uses the global one, so changes to the project's copy have no effect; pi and Antigravity use the project's; Codex lists both. Do not use the two kinds of install together.

### Sources

Checked on 2026-12-31 with Claude Code 2.1.358, Codex 0.180.0, pi 1.12.0 and agy 1.6.6.

Method: `HOME` pointed to a temporary directory, with a fake key and the model address set to a fake server on the same machine that recorded the requests. The skill lists come from the `skills` Claude Code prints at startup, `codex debug prompt-input`, pi's RPC command `get_commands`, and `available_commands_update` in `agy acp`. For Codex the conventions were also read from `codex debug prompt-input`, without the fake server.

1. [Claude Code: Skills](https://code.claude.com/docs/en/skills).
2. [Claude Code: Memory](https://code.claude.com/docs/en/memory). Since 2.1.277 it reads `AGENTS.md` directly when there is no `CLAUDE.md`; when there is one it reads only that, hence the import.
3. [Codex: Build skills](https://learn.chatgpt.com/docs/build-skills). Since 0.176.0 the skill list comes without descriptions, so Codex can judge when to use a skill only by its name and the conventions in `AGENTS.md`. To let it see the descriptions, set `omit_skill_descriptions = false` under `[features]` in `~/.codex/config.toml`. The installer does not change that file.
4. [Codex: Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md). It reads at most 32 KiB in total.
5. `docs/skills.md`, shipped with pi.
6. Same, `docs/configuration.md`, section Context files.
7. Same, `docs/security.md`, section Project trust. The check used `-a` for trust; with `-na` the skills are not visible.
8. [Antigravity: Agent skills](https://antigravity.google/docs/skills).
9. [Antigravity: Rules](https://antigravity.google/docs/rules). Files over 24,000 bytes are truncated; the installer warns about this.

## Commands

Once gewu is installed in a project, agents use `.gewu/gewu`, the same script as the one in this repository.

- `gewu check` first shows where things stand: which lines there are and how many rows each has, how many rows each document has not merged yet, which directories in `work/` no row refers to. Then it lists errors and warnings. It does not look at what is inside `work/`.
  - Errors: stray documents in the root directory; a directory in `work/` that is misnamed or has no `README.md`; a question as a heading in a report or a line document; a file about to be committed that is over 5 MB, except images, PDFs and web pages. With errors the exit code is 1.
  - Warnings: what looks like a title, footnote or long text inside a figure; neighbouring sections with the same subheadings; malformed rows in a record; large files not staged yet.
- `gewu quote-check <file>` confirms that every quoted passage can be found word for word in the transcript it names, ignoring differences in whitespace. Only what the user and the agent said counts; tool input and output and compaction summaries do not.
- `gewu row <line> --saw 'what was seen' --from 'old idea' --to 'new idea' --type change` appends a row to that line's `record.md`. The date is filled in, and newlines and vertical bars in cells are replaced. Type `change` needs both `--from` and `--to`. Several agents appending at once take turns. A line that does not exist is created, so get the name right.

## This repository

```
gewu               the command line, a single file
agents-block.md    the conventions inserted into AGENTS.md
preferences.md     the default preferences that are installed
skills/            the four skills
templates/         templates for the project README and record.md
```

`materials/` is not in git. It holds the demos, comparisons and discussions from when gewu was designed.
