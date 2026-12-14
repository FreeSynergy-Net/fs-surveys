# FreeSynergy Surveys - description package

fs-surveys is a **description package**: it holds no program code. It is the program for asking and deciding together. A survey collects answers to questions (feedback, registration, a date poll); a decision records what a group decided, by which kind and procedure. The work is done by the modules `survey` (repo `fs-module-survey`: questions, answers, ballot box, results), `decision` (repo `fs-module-decision`: decision kinds, link to tasks) and the counting lib `tally` (repo `fs-lib-tally`).

- `scaffold.toml` - the blueprint: program `surveys`, the modules `survey` and `decision`, the lib `tally`.
- `texts/` - words (en, de).
- Opens as `fs-surveys`.

Part of [FreeSynergy](https://github.com/FreeSynergy-Net). Dual licensed `MIT OR Apache-2.0`. Written with the help of an AI assistant (Claude).

## State

Description only, in preparation. **Nothing is visible yet**: there are no forms, because the module `survey` has no forms file and the interfaces have no `survey.*` / `decision.*` command keys yet. Not run, not released (no tag). Open items: `CHECKLIST.md`. Design: [DESIGN.md](DESIGN.md).
