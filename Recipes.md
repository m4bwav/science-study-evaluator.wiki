Each recipe runs from `skills/science-study-evaluator/scripts`.

## Read fields from Python

`--json` prints one object; its top-level keys are `crossref`, `unpaywall`, `pubmed`, `next`, `errors`, `doi` and `pmcid`, with `fulltext` added when `--fulltext` saved a copy.

```python
import json
import subprocess

out = subprocess.run(
    ["python3", "paper_meta.py", "10.1073/pnas.2528246123", "--similar", "0", "--json"],
    capture_output=True, text=True, check=True,
).stdout
paper = json.loads(out)
print(paper["crossref"]["journal"])
print(paper["crossref"]["milestones"])
print(paper["pubmed"]["coi"])
print(paper["next"][0])
```

prints:

```text
Proceedings of the National Academy of Sciences
{'received': '2025-10-06', 'accepted': '2026-06-23', 'published': '2026-08-07'}
Competing interests statement:The authors declare no competing interest.
Full text: fetch https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13462932/fullTextXML (one call, the whole article), or rerun with --fulltext DIR.
```

## Screen several DOIs

Titles and integrity notices only, one paper after another:

```sh
for doi in 10.1073/pnas.2528246123 10.1111/jssr.70101 10.1057/s41599-025-04787-y; do
  python3 paper_meta.py "$doi" --similar 0 | grep -E "^Title:|^!! "
done
```

prints:

```text
Title: Protecting episodic memory after sleep loss: Similar benefits of exercise and naps via distinct neural contributions
Title: Cognitive Ability and Christian Nationalism
Title: RETRACTED ARTICLE: The effect of ChatGPT on students’ learning performance, learning perception, and higher-order thinking: insights from a meta-analysis
!! updated by: retraction 10.1057/s41599-026-07310-z (publisher 2026-04-22)
!! updated by: retraction 10.1057/s41599-026-07310-z (retraction-watch 2026-04-22)
```

Keep batches small: a full run is six requests per paper (seven with `--fulltext`, four or five with `--similar 0`), and NCBI allows three a second without a key.

## Search a full text instead of reading it

Save the article, list its sections, then search for what the review needs:

```text
$ python3 paper_meta.py 10.1073/pnas.2528246123 --similar 0 --fulltext papers | tail -n 3
Grants: FRQ | Santé (FRQS); Natural Sciences and Engineering Research Council of Canada (NSERC)
== NEXT
Full text saved: grep papers/PMC13462932.txt (8943 words) instead of reading it whole.
$ echo $?
0
$ ls papers
PMC13462932.txt
PMC13462932.xml
$ echo $?
0
$ grep -n "^## " papers/PMC13462932.txt
3:## Significance
7:## Abstract
35:## Results
146:## Discussion
170:## Materials and Methods
216:## Supplementary Material
218:## Author contributions
222:## Competing interests
228:## Data, Materials, and Software Availability
232:## Supporting Information
$ echo $?
0
$ grep -n -i "competing" papers/PMC13462932.txt
222:## Competing interests
224:The authors declare no competing interest.
$ echo $?
0
```

Other searches worth one call each: `grep -n -i "limitation"`, `grep -n -i "preregist"`, `grep -n -i "funding"`, and the table rows under `[Table 1]`.

## Point the skill at an article

In the agent, paste the link and ask the question you have: "is this legit?", "the headline says X, does the study show that?", or "appraise the paper behind this press release". For an r/science post, paste it anyway; the skill finds the outlet's article from the title.
