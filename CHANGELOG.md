# Changelog

Version = tag.

## 0.0.4

Working version, only lightly tested, may change.

- Needs the module package `fs-module-survey` (the survey module has a service now), so the window works on a real machine and not only with sample data.
- Only the creator sees and changes a survey. Answering by others, anonymous answers, the designer and decisions are not offered yet.
- Until the person module brings the Marking and Delivery ports, every answer counts as an AI answer and no token is issued.
- The module `decision` is dropped from the package for now (it is a library without a service and no form of this window uses it).
- Floor: `starter_min` is 0.14.0 (the released starter that knows the survey keys); 0.7.0 would refuse the commands.

- Release prep: `[ci].release` and the callers use the tool main fad781c4; the generated files (`.gitattributes`, check and windows callers) are regenerated and the `packaging/` files (desktop entry, frontend metainfo, layout) are added by the blueprint. No change of behaviour. Checked only with sample data on the released fs-starter 0.7.0 (the list shows placeholder rows and the block `detail` is refused by the host); not run against installed modules. Written with the help of Claude Sonnet 5.5 (Anthropic).

## 0.0.3

Working version, only lightly tested, may change.

- Release fix: the callers and `[ci].release` use the tool sha 9ce464ed (all inner references of the release workflow now point to the catalog that knows the modules `survey` and `decision`); v0.0.2 produced no assets and is not used. No change of behaviour.
- The window shows sample data only, because the survey module has no package yet (the survey and decision modules are libraries without a service); checked only with sample data on the released starter 0.7.0.

## 0.0.2

No assets, not used (its release run failed on a stale pin of the release tool).

- Version 0.0.2 (no assets, not used): Needs fs-starter 0.7.0 or newer; the scaffold gets the `[contract]` and `[ci]` blocks and loses the misplaced `rev` lines and the library `tally` (a dependency of the module, not of the program); opens with sample data only, because the survey module has no package yet (the survey and decision modules are libraries without a service); checked with sample data on the released starter 0.7.0. Written with the help of Claude (Anthropic).

- Interim `[[message]]` rows in the forms file so the window shows words, not keys (CHECKLIST.md has the card that removes them). Written with the help of Claude (Anthropic).

- The forms description opens against the real host (starter main 0.7.0, forms 0.9.0): `scope` added to the sources, the row-open action left out (card in CHECKLIST.md). Written with the help of Claude (Anthropic).

## 0.0.1

- Skeleton: blueprint, texts en/de, checklist; no forms yet, nothing visible; not tagged. Written with the help of Claude (Anthropic).
- 15.12.2026: first forms: a survey list, one survey and its result, with a menu to create, publish, close, reopen and archive (Written with AI help, Claude Sonnet 5.5).
