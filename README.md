# FreeSynergy Surveys - description package

fs-surveys is a **description package**: it holds no program code. It is the program for asking and deciding together. A survey collects answers to questions (feedback, registration, a date poll); a decision records what a group decided, by which kind and procedure. The work is done by the modules `survey` (repo `fs-module-survey`: questions, answers, ballot box, results), `decision` (repo `fs-module-decision`: decision kinds, link to tasks) and the counting lib `tally` (repo `fs-lib-tally`).

- `scaffold.toml` - the blueprint: program `surveys`, the module `survey` (the module `decision` is left out of the working version), the lib `tally`.
- `texts/` - words (en, de).
- Opens as `fs-surveys`.

Part of [FreeSynergy](https://github.com/FreeSynergy-Net). Dual licensed `MIT OR Apache-2.0`. Written with the help of an AI assistant (Claude).

## State

Version 0.0.4 (not tagged yet; working version, only lightly tested, may change) needs `fs-starter` 0.14.0 or newer. It opens a first window (survey list, one survey and its result) with sample data only: the block `detail` is not in the host's component contract yet, and the modules `survey` and `decision` have no package. Checked only with sample data on the released fs-starter 0.7.0. Open items: `CHECKLIST.md`. Design: [DESIGN.md](DESIGN.md).
