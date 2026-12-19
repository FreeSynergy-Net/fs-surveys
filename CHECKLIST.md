# fs-surveys checklist (14.12.2026)
Program = description only (§12): forms, manifest, words, icon names, sample data, packaging. Modules: fs-module-survey (main 30774af, forms file on main), fs-module-decision (main 19d113d), lib fs-lib-tally (main fba8c82). Cut: decided 07.12.2026 (CUT-decisions-surveys).
- [ ] Module state: ds-4-participation of fs-module-survey is not on main; c7 owns the chain now; land it or card it.
- [x] 15.12. Rename the bare survey keys question.* / logic.* / response.* to survey.* in fs-module-survey.
- [ ] Capability keys survey.* / decision.* in interfaces data/capabilities.txt (0.7.1, additive, c3); next/0.7.0 has the topic `surveys` only. Check names against the `surveys` contract (surveys.capnp is a DRAFT, no free-busy / date-poll kind).
- [x] 15.12. Forms file for the module survey (it has none).
- [ ] Real forms in this repo, only after the two items above: survey list, question designer, answer form, result view, decision list, date-poll grid. No forms are invented before.
- [ ] Old shell fs-decisions (no main, no code logic): mark "replaced by fs-surveys + fs-module-decision" (§12); delete the old code only with the program landed.
- [ ] fs-kernel-forms still carries the old surveys core (fs-forms-core, -server, -client, -simple, -bin): moves into the modules, then leaves the kernel (owner c2/c3).
- [ ] Sample data: one survey with all question kinds, one date poll, one decision linked to a task (as data).
- [ ] Anonymous answers: separate box, no log/time, shuffled; results only in batches >= minimum group size (security: full test + Opus review before V1, §4 hard limit 2).
- [ ] Open from the cut: question kinds and decision kinds as registry objects (no enum chains); ballot shapes stay an enum of four.
- [x] 15.12. Module revs in scaffold.toml (survey 30774af, decision 19d113d, tally fba8c82) are real revs now; replace by tags once tagged.
- [ ] Packaging incl. Windows MSI smoke test; opens as `fs-surveys`.
- [ ] Forms still not built here: survey designer (add / move questions, commands exist as survey.question.*, owner c2 forms), answer form for people who answer (c2 forms; needs the person module ports Marking and Delivery, c3), value entry form (c2), a rule who may SEE an open survey (module survey, c3).
- [ ] UNVERIFIED layout: block names "detail" and the placement "detail-2", frame/navigation words and the frontend standard name "surveys-list" are not checked against fs-kernel-forms (owner c2); check with the block catalog when it runs.
- [ ] Host cards for this layout: a row opens a survey and gives its id as scope to sources 2 and 3 (H2); "New" asks name and way before survey.create (H1) (owner c2).
- [ ] Sample data: point to the module's sample survey "Summer festival" (fs-module-survey catalog/sample.toml) once the host can seed from a module sample; not copied here.
- [ ] Opens on the real host (16.12.2026) with `scope` on the three sources; two things are left out until the host can do them: the row-open action (an `[[action]]` needs a command; a row that opens a form has no word yet; owner: forms) and the block `detail` is not in the components contract (owner: components). Sample rows are the generator's, not surveys.
- [ ] The `[[message]]` rows at the end of the forms file copy texts/*.mf2 so the window shows words, not keys (16.12.2026); delete them when the host reads the text objects of `texts/` (CUT-text-objects reader; owner: forms)
- [ ] Bring `decision` back into scaffold.toml (module and forms) when fs-module-decision has a service, its `decision.*` keys (6 missing: record, link, unlink, delete, restore, purge) and forms (dropped for the working version 0.0.4).
- [ ] Words still say "Surveys and decisions" (scaffold summary, packaging desktop entry and frontend metainfo are generated from it): change the summary and regenerate with fs-blueprint while `decision` is out.
- [ ] Answering by others, anonymous answers and the designer (ds-4-participation of fs-module-survey) are out of the first release; the FULL review of the ballot box and the anonymity lanes comes before V1 (card in fs-module-survey).

