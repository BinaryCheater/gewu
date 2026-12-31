# Session transcripts of the four tools

All are JSONL, one JSON object per line. Find the session file, search it for a phrase you remember, confirm the time and the speaker, then have a script write that field into the file. Do not copy by hand.

Take only the user's messages and the text the agent addressed to the user. Tool input and output, thinking, and compaction summaries do not count as original text: a summary was generated afresh, and tool input includes whatever the agent has just written to a file itself.

## Claude Code

- Location: `~/.claude/projects/<directory>/<session>.jsonl`. The directory name is the path the session was started in, with `/` and similar characters replaced by `-`. Each worktree therefore has its own.
- Current session: environment variable `CLAUDE_CODE_SESSION_ID`.
- User messages: `type` is `user`, text in `message.content`, which is either a string or a list of `{"type":"text","text":…}`. Skip lines where `isMeta` or `isCompactSummary` is true, and `tool_result` items in the list.
- If `origin.kind` is `peer` or `task-notification`, it came from another agent or a background task, not from the user.
- What the user typed while the agent was working: `type` is `attachment`, `attachment.type` is `queued_command`, text in `attachment.prompt`.
- The user's answers in a choice dialog: `toolUseResult.answers`.
- Agent replies: `type` is `assistant`; take the items in `message.content` whose `type` is `text`.
- Every line has `uuid` and `timestamp`.

## Codex

- Location: `~/.codex/sessions/YYYY/MM/DD/rollout-<time>-<session>.jsonl`.
- Current session: environment variable `CODEX_THREAD_ID` (the name exists in the program; not confirmed inside a session).
- Text: `type` is `response_item`, `payload.type` is `message`, `payload.role` is `user` or `assistant`, text in `payload.content[].text`.
- `role` `user` also covers the `AGENTS.md` and environment notes that are added automatically and that the user did not say. Only messages with `user.text` in `payload.internal_chat_message_metadata_passthrough.content_item_kinds` are the user's.
- `type` `compacted` is a compaction result; do not take it.

## pi

- Location: `~/.pi/agent/sessions/--<path>--/<time>_<session>.jsonl`.
- Current session: environment variable `PI_SESSION_FILE` is the full path of the file.
- Text: `type` is `message`, `message.role` is `user` or `assistant`, text in `message.content`; take the items whose `type` is `text`.
- Every line has `id` and `parentId`. Sessions can fork, so one file may hold several branches.
- `type` `compaction` is a compaction summary; do not take it.

## Antigravity (`agy`)

- Location: `~/.gemini/antigravity-cli/brain/<session>/.system_generated/logs/transcript_full.jsonl`. The `transcript.jsonl` beside it truncates long text; do not use it. The desktop version keeps its files under `~/.gemini/antigravity/brain/`; their structure has not been checked.
- Current session: environment variable `ANTIGRAVITY_CONVERSATION_ID`.
- User messages: `type` is `USER_INPUT`. Agent replies: `type` is `PLANNER_RESPONSE`. The text of both is in `content`.
- Every line has `step_index` and `created_at`.

## What was checked

On 2026-12-30, real files from all four tools on one machine: Claude Code 2.1.358, Codex 0.180.0, pi 1.12.0, agy 1.6.6. pi's format is also documented in `docs/session-format.md`, which ships with it. No official description of agy's log was found; only one two-line sample was seen, so long sessions and compacted ones are unchecked.
