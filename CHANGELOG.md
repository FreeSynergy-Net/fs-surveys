# Changelog

Version = tag.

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
