# SutureBot2

Source for the SutureBot2 project website, modeled on [suturebot.github.io](https://suturebot.github.io).

The website template was adapted from the [Nerfies project](https://nerfies.github.io).

## Where the content came from

- Text, numbers, and figures: the ICRA Overleaf source (`ICRA - SutureBot2.zip`, Dec 2026), which matches `ICRA___SutureBot2.pdf` (Sep 2026).
- Authors and affiliations: the commented-out `\author` block in the ICRA source, which lists 11 authors including Jeffrey Jopling. The author-list export of the CoRL version shows the same 11 authors.
- Implementation Details section: the appendix of the earlier CoRL version (`SutureBot2.zip`).
- `static/SutureBot2.pdf`: Jesse's own export of the CoRL version of the paper with the author list (Dec 10, 2026, 20 pages), used as the Paper link.
- Dataset links: `SutureBot2_Supplemental/Link_to_dataset.txt`, which points to https://huggingface.co/datasets/jhaworth/SutureBot2.
- Videos (re-encoded to H.264): `SutureBot2_Supplemental/SutureBot2.mp4` → `suturebot2_supplemental.mp4`; the other five videos and the high-level policy input figure come from the defense slides (slides 94–112).
- Figures: the main figures (framework overview, setup, 29-subtask breakdown, planner workflow, example plans, challenges) are re-rendered at high resolution from the figure slides of `Wound Closure Paper/Figures.pptx` (fonts substituted, since Aptos isn't available, so the lettering differs very slightly from the paper). The result charts are the paper's 2000px-wide exports.

## Page order

Fully autonomous suturing video, summary video, framework overview, abstract and highlights, setup and dataset (with the 29-subtask figure and example episode), methodology (planner and point tracking, high-level policy, low-level policy and RL Token, each next to its video), results, implementation details, citation.

## Still open

- Venue line: says "Under review".
- Citation: a generic `@misc` BibTeX entry with no venue, since the paper is not on arXiv yet.
- arXiv and code buttons: left out because no arXiv ID or code repository exists yet.
- Analytics: no tag is included.

## Local preview

```
python3 -m http.server 8000
```

# Website License
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
