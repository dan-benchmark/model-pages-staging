# Standard: group and comparison scorecard matrix style (from Dec 16, 2026)

Dan's standing rule (Dec 16, 2026): group and comparison scorecards never put score numbers in capsules or pills.

Reference: the Dec 15 Wildstein group scorecard restyle (commit f82372f),
https://dan-benchmark.github.io/model-pages-staging/client-reports/wildstein-group-db9s79f5/

## Rules for the "Category scores by rooftop" matrix (`table.matrix`)

1. **No capsules.** Category scores are plain numbers, bold, colored with the same score-band scale
   (red #D64545 under 60, blue #5B8DEF 60-74, light green #8BC34A 75-89, dark green #1B7F3B 90+).
   No tinted background, no rounded box, no underline bar.
2. **Green circle only where the client store leads.** A 36px circle with a 2px #1B7F3B border
   (`td.mc.tlead`) goes only on a client store's cell when that store has the highest score in the row,
   ties included. Never use the old dark `best` outline on every row's top score.
   - Wildstein group: client = Tropical Chevrolet.
   - Hiley group: clients = Hiley Mazda of Arlington, Hiley Mazda of Hurst, Hiley Volkswagen of Arlington.
3. **Grey "Group avg" column at the right end** (`avgcol`, background #F5F7FA, grey #5F6B7A numbers),
   one value per category plus the overall group average on the total row. No "Group average by category" row.
4. The total (overall) row keeps its existing look, as on the Wildstein reference.

## CSS (copy exactly)

```css
table.matrix{border-collapse:separate;border-spacing:0;font-size:14px;min-width:1256px}
/* Dec 15: category scores shown as plain color-coded numbers; green circle only where Tropical Chevrolet leads its row */
table.matrix tbody tr:not(.total):not(.benchdiff) td.mc span{background:none;box-shadow:none;border-radius:0;min-width:0;height:auto;padding:0;color:var(--c,#5F6B7A);font-weight:700}
table.matrix tbody tr:not(.total):not(.benchdiff) td.mc.tlead span{display:inline-flex;align-items:center;justify-content:center;box-sizing:border-box;width:36px;height:36px;min-width:36px;border-radius:50%;border:2px solid #1B7F3B;background:none;box-shadow:none}
table.matrix th.avgcol,table.matrix td.avgcol{border-left:1px solid var(--line)}
table.matrix td.avgcol{background:#F5F7FA!important}
table.matrix td.avgcol span{color:#5F6B7A!important;background:none!important;box-shadow:none!important;border:none!important;font-weight:700}
```

Header cell for the column: `<th class="dh avgcol"><div class="dhw"><span>Group avg</span><small>N rooftops</small></div></th>`

## Builders (on the box)

- Hiley group: /workspace/hiley-rescore-dec16/hg-build/build.py (current); older copies
  /workspace/hurst-rescore-dec15/hg-build/build.py and /workspace/hiley-group-scorecard/build.py were updated too.
- Wildstein group: /workspace/wildstein-group-scorecard/build.py (its matrix CSS comes from an older capsule-style
  Hiley page it copies, so the builder now adds the plain-number CSS itself).

The capsules came back on Dec 16 because the Hiley group rebuild used the older builder, which still had the capsule CSS.
Always rebuild group scorecards from a builder listed above, and check the output has no `td.mc.best` and no capsule background.
