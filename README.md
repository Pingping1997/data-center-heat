# Data center heat

Open notes on data-center waste heat, cooling, power demand, and carbon dioxide removal.

Reliable public numbers are the starting point. This repository keeps the tracking map, the source list, and the newsletter in one place, and it stays public.

Maintained by [Pingping Wang](https://github.com/Pingping1997), PhD candidate at TU Wien (process systems engineering, CCS/CCU, carbon dioxide removal).

Sister notebook, for capture, transport, storage, and use: [Data-Sources-of-CCUS-Carbon-Capture-Storage-Utilization--Research](https://github.com/Pingping1997/Data-Sources-of-CCUS-Carbon-Capture-Storage-Utilization--Research).

Questions and additions are welcome: [pingping.wang@tuwien.ac.at](mailto:pingping.wang@tuwien.ac.at) · [LinkedIn](https://www.linkedin.com/in/pingping-wang-b91732161/).

## What question this answers

How much waste heat from data centers is actually there, at what temperature, and who is already using it. Direct air capture is one possible year-round use. District heat is what mostly works today.

## Read it

| Page | File | What it is |
| --- | --- | --- |
| Tracking map | [index.html](index.html) | Four streams, evidence grades, and the research and policy layer |
| Newsletter | [notes.html](notes.html) | Latest edition, written to be readable |
| Archive | [newsletter/](newsletter/) | Older editions, dated |
| Sources | [sources/source-list.md](sources/source-list.md) | The working list behind both pages |

After GitHub Pages is turned on (Settings, Pages, branch `main`, folder `/`), the map is at [https://pingping1997.github.io/data-center-heat/](https://pingping1997.github.io/data-center-heat/).

## How a note gets in

1. It comes from a source already on the list, or a new one worth adding.
2. It is tagged to one stream: projects, power and cooling, frontier research, or waste-heat recovery. Investment reports, system papers, and policy sit in the cross-cutting layer.
3. It gets an evidence grade.
4. It is kept only if it adds a temperature, a measured or contracted megawatt, a named heat buyer, a new offtaker, a citable climate or water figure, or a rule that changes who can connect or who must reuse heat.
5. Kept items go into the newsletter, and sometimes into a public post.

Grades:

- **A** — operating or measured
- **B** — permitted, or under construction, with a power filing or a named heat buyer
- **C** — paper, patent, or model
- **D** — announcement only

Announced megawatts stay at D until a filing or a meter says otherwise.

## Cadence

- Weekly: project status changes, and a macro number only if it moved.
- Monthly: system papers, patents, OCP, and any change to a PUE cap, a heat-reuse quota, a reporting duty, or a large-load tariff.
- Newsletter: only what passes the filter. If nothing does, the edition says so in one line.

## Adding an edition

1. Copy `notes.html` to `newsletter/YYYY-MM-DD.html`.
2. Write the new edition into `notes.html`.
3. If a source was added or dropped, update `sources/source-list.md` in the same commit.

## License

[MIT](LICENSE). Reuse is welcome. Please keep the date on any figure you cite, because both the gigawatt path and the statutes move.
