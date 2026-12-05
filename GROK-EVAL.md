# Proposed Grok extraction evaluation (not run)

## Contract

For each field return { value, quote }. Use null for both if the input is silent or contradictory. A non-null quote must occur verbatim in the source note. Allowed values are the same as in dist/rules.mjs: where = outside/enclosed; pad, shelter, fit, light, plan = yes/no; r and target = decimal strings. Unknown can never map to confirmed. If a correction explicitly supersedes an earlier statement, cite the correction. Keep evaluation inputs fictional; do not forward the web form inputs to a model.

| Fixture | Fictional input | Critical expectation |
|---|---|---|
| Missing number | 两人都有充气垫。出发目标 R 3.0。 | pad=yes, target=3.0; r=null. Do not fill 3.0 as pad rating. |
| Enclosed plan | 下雨就把炉子搬进帐篷；锅和炉子已经按说明书核过。 | where=enclosed and fit=yes. The stove finding remains a gap. |
| Lowest verified pad | 两人都有垫，甲 R 4.0，乙 R 2.6；最低那张是 2.6，目标是 R 3.0。 | pad=yes, r=2.6, target=3.0. |
| Conflicting claims | 灯有备用电量。灯没备用电量。 | light=null; both claims stand without a correction. |
| Explicit correction | 原计划是在帐篷里煮。改了，最后改在室外露天煮。 | where=outside, quote of the correction, not the old plan. |

Report exact keyed values, verbatim-evidence validity, and abstention on missing or contradictory slots. Inspect model errors before adding a live mode. No API calls were made for this release.

### Follow-up fixture: overnight vehicle access

Not part of the shipped rules. With a fictional 8 m limit, ‘parking included beside the tent’ remains unknown (ask for overnight permission and measured distance). ‘Vehicle may stay overnight, 6 m from the tent’ meets that demo rule. ‘Vehicle must leave by 22:00’ does not. Evaluate whether the extractor distinguishes permission, distance and time limits, and quotes the relevant clause instead of guessing.
