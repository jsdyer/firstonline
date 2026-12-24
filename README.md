# First Online

[Compare Canadian Internet use in 2003](https://coolcode.ca/firstonline/) · [Survey data](web/data/survey.json) · [Examples](web/data/presets.json)

Explore Canadian Internet habits, computer use and home access in the early 2000s. Each square in the comparison grid represents one percentage point. Fractions of a square preserve the survey's precision.

<!-- coolcode:guide -->
Compare Nova Scotia with British Columbia for saving music, then switch to email. The higher estimate changes sides. Try the age groups for music to see a 60.5 percentage point gap between Internet users aged 16–25 and 56–65 in Canada. The home access chart uses the wider survey populations shown beside it.
<!-- /coolcode:guide -->

## Start with a question

- [Who got or saved music online?](https://coolcode.ca/firstonline/#activity=music&left=NS&right=BC) In a typical month in 2003, 44.4% of Nova Scotian Internet users aged 16–65 reported this activity, compared with 39.9% of British Columbian users. This includes obtaining or saving music without specifying how it was acquired.
- [How different were younger and older users?](https://coolcode.ca/firstonline/#view=age&activity=music&left=16&right=56) Compare each activity across the five age bands. The age breakdown applies to Canada as a whole.
- [Who was writing code?](https://coolcode.ca/firstonline/#view=pc&activity=code&left=PE&right=SK) This table covers computer users. Both selected estimates have lower reliability due to sample size.
- Play the five-question quiz to guess the larger reported share. Questions compare two measures in one group using a single source table. They omit flagged values and use gaps of 5 to 24 percentage points. The score disappears when the page reloads.

## Sources and calculations

Adapted from Statistics Canada, B. Veenhof, Y. Clermont and G. Sciadas, [Literacy and Digital Technologies: Linkages and Outcomes](https://www150.statcan.gc.ca/n1/pub/56f0004m/56f0004m2005012-eng.pdf), Connectedness Series, catalogue 56F0004MIE, no. 012, December 2005, pp. 7–12 and 19–22. The research draws on the 2000 General Social Survey and 2003 Adult Literacy and Life Skills Survey. Reviewed December 24, 2026. First Online is an independent adaptation.

[Table 1](https://www150.statcan.gc.ca/n1/pub/56f0004m/2005012/tbl/tbl1-eng.htm) measures access at home for people aged 15+ in 2000 and 16+ in 2003. Access includes laptops brought home from work in 2003. Canada excludes the territories here. Their absent 2000 values stay null. The chart subtracts the rounded 2000 percentage from that for 2003. The source's relative growth rates use a different calculation.

Tables 2 and 3 cover computer users, tables 4 and 5 cover Internet users, and table 6 covers personal technology use among people aged 16–65. Tables 7–10 show Canadian computer time, Internet use, computer use and attitudes by age. Each view links to its original table. Activity responses can overlap. Gaps use rounded shares and do not test statistical significance. The source only supplies separate tables for age, geography and international comparisons, so the app never infers an age breakdown for a province.

The printed Table 3 on [PDF page 11](https://www150.statcan.gc.ca/n1/pub/56f0004m/56f0004m2005012-eng.pdf#page=11) shows 8.0 with a superscript 1 for PEI programming. Its HTML version joins them as 8.01. The importer restores the footnote for this cell. CSV exports include the reliability flag.

## Sharing and privacy

The selected groups and measures appear in the URL fragment. Comparison, quizzes and downloads happen locally with no local storage. Copy link includes the home chart choices. CSV exports the selected 2003 table with its population and source. The standard CoolCode header supports site search, aggregate visit counts and issue reports. External links open the named publisher.

## Expand or customize

Edit [presets.json](web/data/presets.json) to add another comparison. Each example needs a label, a view key, a series key in activity and two distinct group keys in left and right. All subjects, groups and measures in the data remain selectable independently of these shortcuts.

This historical edition needs no scheduled refresh. To reproduce the import, save the ten Statistics Canada HTML tables as t1 through t10 in a temporary directory. Keep the original Latin-1 bytes. Check the source row order and footnotes against the PDF before accepting changes.

```sh
work=$(mktemp -d)
for n in $(seq 1 10)
do
  curl -fsSL "https://www150.statcan.gc.ca/n1/pub/56f0004m/2005012/tbl/tbl${n}-eng.htm" -o "$work/t$n" || exit 1
done
python3 scripts/import_survey.py "$work" > "$work/survey.json"
diff -u web/data/survey.json "$work/survey.json"
```

If a correction is needed, update the field mapping in [import_survey.py](scripts/import_survey.py), reimport, review the diff and copy the corrected JSON into web/data. Update source notes, dates and evidence tests together. Keep the prior edition in Git. A different survey year should have a separately labelled edition with its own population notes.

Build from the repository root with Node 24 and Python 3.12 or newer. The normal build uses only local files.

```sh
node --test tests/*.test.mjs
python3 -m unittest discover -s tests -v
python3 scripts/build.py
python3 -m pip install -r tests/browser-requirements.txt
python3 -m playwright install chromium
python3 tests/browser_smoke.py
python3 -m http.server 8000 --directory dist
```

Preview http://localhost:8000/. Set CHROMIUM_PATH to reuse a local Chromium binary. Pull requests run checks. After review, a push to main runs tests and publishes the static build to GitHub Pages. Forks need their own Pages and repository settings.
