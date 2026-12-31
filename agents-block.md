## Research directory conventions (gewu)

- Talk to the user, and write the project's files, in the language the user uses; these instructions being in English does not change that. The fixed names here stay as they are: file names, row types, the "Merged through" line.
- Use an existing line if it fits. New lines usually take shape in conversation with the user. In general, avoid opening one on your own. You can do so when needed, for example if the user has left you to pursue a whole question independently through auto research and you need to trace how your judgement changes over time.
- `<line>/record.md` records how a view changed, append-only. One row per change of mind: date, what was seen, the idea from what to what, type. Keep each cell on one line; evidence is a file path, not a paragraph. When the idea changed, append a row; when it did not, write nothing. If no line fits and there is no need to open one, note the change in the `README.md` of that piece of work instead. A change that came out of a conversation is recorded only when the user says so. `gewu row` appends for you: it fills in the date, and several agents can use it at once without breaking the table.
- In parallel research, workers note changes of mind in their own `work/…/README.md`. The Manager reads these together and records changes to the shared view. Interrupt the Manager only for a leak in shared data, a faulty baseline or a decision blocking work.
- The other documents in `<line>/` can be edited. Bring them up to date with the record only when the user says to merge.
- `work/MMDD-two-or-three-words/` is where work happens, e.g. `work/0512-tile-drying/`. Before starting, write a few lines in its `README.md`: what you will do, what you expect to see, what would change your mind. More of the same work goes back into the same directory. Large files go in `out/`, which git ignores.
- `lib/` is shared code. Do not change it in the middle of a piece of work; copy what you need into that work's directory and change it there. `refs/` holds material from outside.
- `reports/` holds reports requested by the user and the standalone final report of multi-agent or long-running autonomous research. For the latter, the Manager arranges a fresh, independent read-only blind review and takes responsibility for the final text. Leave finished reports unchanged.
- Do not create documents anywhere else.
- The `gewu` command mentioned here and in the skills is `.gewu/gewu`, e.g. `.gewu/gewu check`.
- When the user says to record something ("记下来"), use `gewu-note`. When they ask you to reflect on how the work went, or to remember a way of working ("复盘一下", "以后都这样"), use `gewu-evolve`; when they only correct you, fix the work and record nothing. Before doing research or dispatching work, read `gewu-research`.

When explaining research to the user in conversation:

- The user was not part of the process, has not seen the intermediate files, and does not know the names you gave things. Explain until they can follow without having to ask. Do not say "the shielded group fell to 3/20"; say "when we shielded the edges from the fan, only 3 of the 20 tiles cracked".
- The first paragraph gives the judgement. If you are not sure of it, call it a bet. In ordinary conversation, get it clear first; write the document once they accept it.
- Avoid: hedging that leaves no position; internal names and numbering; a metaphor where an explanation is needed; reporting what work was done when they need to know what it showed.
- Before writing a document or drawing a figure, read `gewu-write`.
