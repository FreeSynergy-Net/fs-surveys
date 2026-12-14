# FreeSynergy Surveys - design

Status: skeleton, description-only (rule 12). What is not built says so.

## Place in the model
Cut: `CUT-decisions-surveys.md` (decided 07.12.2026, in the strategy notes; not copied here). Two modules, one lib, programs as pure descriptions:
- Module `survey`: the kind Survey, question kinds, conditions, participation (named / anonymous), ballot box, summaries, export. Security module.
- Module `decision`: the kind Decision and the decision kinds as objects (resolution, poll, date-poll; later admission, join, widen); it asks module `survey` by commands. Security module.
- Lib `tally`: counting procedures behind one trait.
- Capability topic `surveys`.

## Not yet
No forms: see CHECKLIST.md for what must exist first. Anonymous answers (separate box, no log, results only in batches of at least the minimum group size) are a promise of the module, tested there before V1.

## Rules that apply to every FreeSynergy program
- Layers are separate: the program delivers functions and data, a frontend arranges, a style styles.
- Own data stays in the person's own data folder; sync and storage follow fs-objects and fs-files.
