---
license: cc-by-4.0
language:
- en
pretty_name: "Reading speed before and after training: 86 published studies"
size_categories:
- n<1K
tags:
- reading-speed
- reading-fluency
- speed-reading
- repeated-reading
- extensive-reading
- low-vision-rehabilitation
- evidence-synthesis
configs:
- config_name: trials
  data_files: "trials.csv"
  default: true
- config_name: summary
  data_files: "summary.csv"
---

# Reading speed before and after training: 86 published studies

Reading speed before and after training in 86 published trials and cohort studies, 2004 to 2026, with a DOI for every study. Each row gives the type of training, who was trained, the study design and both speeds in words per minute.

Edition 2026-12. Author: Andrew Damian. Published by [ReadEater](https://readeater.com/). Source page: https://readeater.com/techniques/research

## Main results

Across 86 studies, the median change in reading speed from before to after training was 29.6%. Single studies ranged from a drop of 42.9% to a gain of 154.2%.

| What readers practised | Studies | Median change | Lowest to highest |
|---|---|---|---|
| Reading programme or instruction | 24 | 34.1% | −42.9% to 85.1% |
| Vision rehabilitation | 23 | 22.2% | 0.1% to 103.2% |
| Speed-reading or skimming instruction | 9 | 61.3% | 16.6% to 121.6% |
| Timed reading | 6 | 39.3% | 15.0% to 49.0% |
| Repeated reading | 5 | 28.0% | 25.2% to 51.2% |
| Perceptual learning | 5 | 55.4% | 28.4% to 154.2% |

Study design matters. The 7 randomised studies had a median change of 22.2%, against 32.1% in the 58 trials that were not randomised and 40.2% in the 19 cohorts. The other 2 studies were randomised crossover trials.

These figures compare the same groups before and after training. They do not show how much of the change the training caused, and they say nothing about comprehension.

## Columns in `trials.csv`

One row is one group of readers in one study.

- `year`, `title`, `doi`, `source_url`: the published study.
- `design`: randomised, randomised crossover, trial that was not randomised, or cohort. Taken from the study record, not graded for quality.
- `training_type`: our grouping of what readers practised. `training_name` is the name closest to the one used in the study.
- `readers`: who was trained.
- `speed_before`, `speed_after`: the group's mean or median reading speed, in the unit given in `unit`.
- `change_pct`: calculated from the two speeds.

`summary.csv` gives the median, lowest and highest change for every grouping with at least five studies.

## How the studies were chosen

1. We started from the ReadEater library of studies about reading. A language model had read each paper and recorded reading speed before and after.
2. We kept trials and cohort studies that trained readers and reported both speeds, between 20 and 1,000 words per minute.
3. A script checked that both numbers appear in the text of the paper next to a words-per-minute unit.
4. The passage around the numbers in every remaining paper was then reviewed with an AI assistant. We removed rows where the numbers belonged to a control group, a device, a single reader, one passage read twice, or something other than reading.
5. We removed studies without a working DOI.

No second person coded the studies independently. If a row matters for your work, open the paper. Corrections are welcome through the website.

## How to read the numbers

- **Not a systematic review.** The library is broad but not complete, and studies that report speed in other units are missing.
- **Before and after only.** Control groups are not included, so the change is not the effect of the training. Children in school also read faster simply because months pass.
- **Published studies.** Trials that worked are published more often than those that did not.
- **Do not compare speeds across rows.** Studies differ in language, text, age and method. Some count only correctly read words aloud, others measure silent reading.
- **Speed is not understanding.** This edition does not record comprehension, because our automatic notes on it were not reliable enough to publish.

## Files

- `trials.csv`: 86 rows, 12 columns
- `summary.csv`: 15 rows, 6 columns

## License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit the source with a link:

> Andrew Damian, ReadEater (2026). Reading speed before and after training: 86 published studies. Edition 2026-12. https://readeater.com/techniques/research https://doi.org/10.5281/zenodo.25626812
