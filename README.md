# Which cropland is under water?

**Checking the public cropland maps behind a flood trigger in South Sudan**

A humanitarian flood trigger multiplies two maps: where the water is and where the fields are. In South Sudan, seven free global cropland maps disagree by a factor of ten, and nobody had checked them there. With the Zero Hunger Lab and ZOA International, we measured the cropland with a labelled, stratified random sample, scored every map against it, built a two-question rule that maps cropland, and followed the answer to the trigger.

**[Live dashboard](https://yassinkassar.github.io/cropland-flood-trigger/deliverables/cropland_report/dashboard.html)** · **[Report (PDF)](deliverables/cropland_report/report.pdf)** · **[Poster (PDF)](deliverables/cropland_report/poster.pdf)** · **[Labelling tool demo](https://yassinkassar.github.io/cropland-flood-trigger/cropland/label_tool/)** · **[The whole analysis in one notebook](cropland/pipeline.ipynb)**

![The same window in seven public cropland maps](deliverables/cropland_report/figures/16_same_window_every_map.png)
*The same 6 × 6 km window north of Aweil town in seven public maps: they call 0–22% of it crop, and two find none of the seven labelled cropland boxes.*

## Key results

- **Every public map under-counts Aweil's cropland.** Cropland covers 3.8% of the five Aweil counties: 116,500 ha (95% interval 76,700–183,100 ha). The maps show 0.2–1.9%.
- **The maps miss most fields.** On 186 held-out test boxes, the best public map, WorldCereal, reaches an F1 of 0.55 and finds 41% of the fields. Esri and Dynamic World find almost none (F1 0.06 and 0.03).
- **Two questions do as well as a random forest.** Rule 1 asks whether a building lies within 333 m and whether the box shows field edges. It reaches an F1 of 0.72 (0.55–0.90), on par with random forests (0.71–0.76) and logistic regressions (0.61–0.66).
- **The choice of map reaches the trigger.** Over the 2022 flood, the sample puts 7,263 ha of Aweil's cropland under water (639–14,336 ha), the maps 331–3,572 ha. An illustrative 500 ha trigger fires on the sample but would have stayed silent on Esri, GLAD and WorldCover.

![Scores of every map on the test boxes](deliverables/cropland_report/figures/15_scorecard.png)

**Limits.** The reference is image interpretation from one season, not field data. Bor South holds too little cropland to measure misses there. Our map suits areas where fields sit near homesteads: it misses fields far from them, about a quarter of Aweil's boxes with cropland, and is unchecked outside the two study areas.

## How it works

1. **Sample where the maps disagree.** The seven maps stacked on a 10 m grid give three strata: no map, one or two, or three or more call a pixel crop. 450 random points; two thirds of each stratum held out as test points before labelling.
2. **Label every box twice, blind.** Each point stands for the 210 m box around it. Two of us labelled each box with a tool we built, blind to all maps and to each other: 900 labels, 85.6% agreement (Cohen's kappa 0.70). Disputed boxes count half in the area and are not scored.
3. **Estimate with a known error.** Design-based stratified estimators (Olofsson et al. 2014; Stehman 2014) give the area and every map's precision, recall and F1 with 95% intervals. A simulation of the design showed the usual interval too narrow when crop is rare, so we also report a cautious upper bound.
4. **Map with a readable rule.** 18 features per box in Google Earth Engine, each following a cue of the labelling key: greenness through the season, field edges, radar, water, burn scars, distance to buildings. A decision tree fitted on the calibration points, its depth chosen by cross-validation, frozen before any test label was read, and applied to every pixel in Earth Engine.
5. **Lay 26 years of floods over it.** NASA flood masks for 2000–2025 over every map and over the sample, with a trigger hindcast.

![Our approach: one sample, three uses](deliverables/cropland_report/figures/17_method_diagram.png)

### The labelling tool

![What the labelling tool shows for one box](deliverables/cropland_report/figures/24_labelling_examples.png)

For every box the tool shows twelve monthly Sentinel-2 images, the box's greenness through the year (split into parts whose curves differ, against the land around it) and Sentinel-1 radar, which sees through the rainy-season clouds. A key of five yes/no questions turns this into a suggested label, which the labeller can overrule. **[Try it on the 30 pilot boxes](https://yassinkassar.github.io/cropland-flood-trigger/cropland/label_tool/)**: your labels stay in your browser.

## Run it

With Python 3.12, from the repository root:
```
python -m venv .venv
.venv\Scripts\activate                 (macOS, Linux: source .venv/bin/activate)
python -m pip install -r cropland/requirements-cropland.txt jupyterlab
jupyter lab cropland/pipeline.ipynb
```
The notebook runs the whole analysis in 10 to 25 minutes from the saved Earth Engine outputs and rewrites every table and figure in `deliverables/cropland_report/`. Every output is saved in it, so you can also [read it on GitHub](cropland/pipeline.ipynb) without running anything.

- **Course data.** The flood masks, the ASAP crop mask and the county boundaries came with the course and are not ours to share. To rerun everything, copy the course folders `Administrative boundaries/`, `farmland/` and `flood_masks/` into `raw_data/`, or name their folder in the environment variable `CROPLAND_COURSE_DATA`. All results are in the repository either way.
- **Earth Engine** is needed only to repeat the queries (features, maps, flood overlays): set `CROPLAND_EE_PROJECT` to your own Google Cloud project. Each script's docstring gives its command.
- **Checks:** `python cropland/test_cropland.py` and `python cropland/test_evaluation.py`.
- **Another area or season:** see [cropland/REUSE.md](cropland/REUSE.md).

## Repository

```
cropland/                       code, the notebook, the labels and the frozen models
  pipeline.ipynb                the whole analysis, in order
  label_tool/, label_server.py  the labelling tool
  METHODOLOGY.md                the method, fixed before labelling
  results/                      scores, areas, floods and evaluation tables
raw_data/cropland/              saved Earth Engine outputs
deliverables/cropland_report/   figures, tables, report, poster, dashboard and the 2022 flood map
```

## Team

A group project in the TU/e JBG060 Capstone Data Challenge (September–October 2026), with the Zero Hunger Lab (Tilburg University) and ZOA International.

- **Yassin Abdelkassar**: the exploratory analysis of the public maps, the evaluation (area intervals and their simulation check, error analysis, robustness checks), the model comparison, the flood overlay and trigger hindcast, the national map, the dashboard, the report figures and the one-notebook pipeline; extended the features, estimators and labelling tool; co-wrote the report.
- **Matteo Melis**: the core pipeline's first version: the method, the stratified sample, the labelling tool and its server, the features, the label merge, the estimators and the rule fitting.
- **Marc Volpe-Prignano Garcia**: extended the labelling tool and its images.
- **All five of us**, with **Matei Berari** and **Wei Jin**, labelled 180 boxes each and wrote the report and the poster.

## Data and licences

- **Code:** MIT ([LICENSE](LICENSE)). **Our labels, tables and figures:** CC BY 4.0.
- **Cropland maps**, through Google Earth Engine: ESA WorldCover 2021, GLAD cropland 2019, Digital Earth Africa cropland 2019, ESA WorldCereal 2021, Esri / Impact Observatory land cover, Google Dynamic World and USGS GFSAD; each under its provider's terms.
- **Features and labels:** Copernicus Sentinel-1 and -2 (contains modified Copernicus Sentinel data, 2025) with Cloud Score+, Google Open Buildings (CC BY 4.0), JRC Global Surface Water, MODIS burned area and the Google Satellite Embedding; the Lol river from OpenStreetMap (ODbL).
- **Course data, not included:** NASA MCDWD flood masks, the JRC ASAP crop mask and administrative boundaries, provided by the Zero Hunger Lab.
- References are in the [report](deliverables/cropland_report/report.pdf).

**Use of AI.** We used Claude Code (Anthropic, model Claude Opus 5.5) and ChatGPT Astra (OpenAI) for brainstorming, iterative data analysis, writing and debugging code, and drafting text. We labelled all 900 boxes ourselves; no data or labels were generated with AI.

**Thanks** to the Zero Hunger Lab and ZOA International for the question, the data and their answers.
