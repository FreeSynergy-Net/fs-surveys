# fs-surveys checklist (14.12.2026)
Program = description only (§12): forms, manifest, words, icon names, sample data, packaging. Modules: fs-module-survey (main 0bff6be, no tag, no forms file), fs-module-decision (main bf47480, v0.0.1), lib fs-lib-tally (main 413d43d). Cut: decided 07.12.2026 (CUT-decisions-surveys).
- [ ] Module state: ds-4-participation of fs-module-survey is not on main; c7 owns the chain now; land it or card it.
- [ ] Rename the bare survey keys question.* / logic.* / response.* to survey.* in fs-module-survey.
- [ ] Capability keys survey.* / decision.* in interfaces data/capabilities.txt (0.7.1, additive, c3); next/0.7.0 has the topic `surveys` only. Check names against the `surveys` contract (surveys.capnp is a DRAFT, no free-busy / date-poll kind).
- [ ] Forms file for the module survey (it has none).
- [ ] Real forms in this repo, only after the two items above: survey list, question designer, answer form, result view, decision list, date-poll grid. No forms are invented before.
- [ ] Old shell fs-decisions (no main, no code logic): mark "replaced by fs-surveys + fs-module-decision" (§12); delete the old code only with the program landed.
- [ ] fs-kernel-forms still carries the old surveys core (fs-forms-core, -server, -client, -simple, -bin): moves into the modules, then leaves the kernel (owner c2/c3).
- [ ] Sample data: one survey with all question kinds, one date poll, one decision linked to a task (as data).
- [ ] Anonymous answers: separate box, no log/time, shuffled; results only in batches >= minimum group size (security: full test + Opus review before V1, §4 hard limit 2).
- [ ] Open from the cut: question kinds and decision kinds as registry objects (no enum chains); ballot shapes stay an enum of four.
- [ ] Module revs in scaffold.toml (survey 0bff6be, decision bf47480, tally 413d43d are comments) become real revs once tagged.
- [ ] Packaging incl. Windows MSI smoke test; opens as `fs-surveys`.
