---
title: "Software"
layout: "single"
url: "/software/"
summary: "Open-source code from Eyal Weiss's research: planners, search algorithms, multi-agent path finding, motion planning for the Multi-Stable Robot, clustering, multi-agent warehouse rearrangement and Wonderlattice."
ShowToc: false
---

**Refit** — The code for our new paper [*Refit: LLM-Driven Adaptation of MAPF Algorithms to New Agent Models*](https://arxiv.org/abs/2612.27557) (WoMAPF workshop at AAAI 2027), about using a large language model (LLM) to adapt multi-agent path finding (MAPF) algorithms to large agents of different sizes, is available [here](https://github.com/eyal-weiss/refit). It includes Refit, the three algorithm implementations it was applied to (PIBT, LaCAM, and a hybrid of prioritized planning and PIBT), the baselines, the results behind the paper's tables and figures, and every LLM request and response of the runs.

**Multi-Stable Robot (MSR) Motion Planning** — The code for our new [arXiv paper](https://arxiv.org/abs/2612.03681), about motion planning for the Multi-Stable Robot (a snake-like robot built from bistable elements and driven by a single pneumatic actuator), is available [here](https://github.com/eyal-weiss/MSR_public). It includes C++ and Python planners, a GUI for visualization, and the experiment scripts and results for reproducing the paper.

**miniREM** — The code for my new [arXiv paper](https://arxiv.org/abs/2612.11252), about fitting Gaussian mixture models with the EM algorithm in a few passes over the data, is available [here](https://github.com/eyal-weiss/minirem). It includes the experimental protocol and the run records for reproducing the paper, and is archived on [Zenodo](https://doi.org/10.5281/zenodo.24986274).

**Net-Gain Revival for e-means** — The code for my new [arXiv paper](https://arxiv.org/abs/2611.36708) *Revive What Pays*, about moving a cluster's center in e-means only when the split it funds is likely to pay off, is available [here](https://github.com/eyal-weiss/emeans-net-gain-revival). It builds on distance-aware revival (next entry) and includes the pre-registered protocols, the records of every run, and a technical report on everything tried during development. It is archived on [Zenodo](https://doi.org/10.5281/zenodo.24389631).

**Distance-Aware Cluster Revival for e-means** — The code for my new [arXiv paper](https://arxiv.org/abs/2611.18238), about which small clusters to remove in e-means (a mini-batch k-means algorithm in FAISS), is available [here](https://github.com/eyal-weiss/emeans-distance-revival). It includes the experimental protocol and the run records for reproducing the paper.

**Cost-Sensitive Neighborhood Aggregation (CSNA) for Heterophilous Graphs** — The code for our [arXiv paper](https://arxiv.org/abs/2603.24291), about per-edge routing in Graph Neural Networks (GNNs), is available [here](https://github.com/eyal-weiss/CSNA-public).

**Multi-Agent Warehouse Rearrangement** — The code for our SoCS 2025 paper, about optimal multi-agent warehouse rearrangement, is available [here](https://github.com/CRL-Technion/wh-rearrangement).

**BLITstar** — The code for the ICRA 2025 paper "Asymptotically Optimal Sampling-Based Motion Planning Through Anytime Incremental Lazy Bidirectional Heuristic Search", about motion planning, is available [here](https://github.com/yi213-robotic/BLITstar-ICRA2025). It is also incorporated in [OMPL](https://ompl.kavrakilab.org/).

**MEET** — The code for our IJCAI 2025 paper, about bidirectional search, is available [here](https://github.com/yi213-robotic/MEET). It will also be incorporated in [OMPL](https://ompl.kavrakilab.org/).

**Numeric Fast Downward** — Our paper on numeric PDBs is implemented in the numeric planner [NFD](https://github.com/dgnad/numeric-fast-downward).

**PlanDEM** — Papers from my PhD were mostly tested using [PlanDEM](https://github.com/eyal-weiss/plandem-public), a domain-independent planner that provides implementation to algorithms that work with dynamically estimated action models. This is an open source project, that gets major updates typically after a new paper on the matter is published.

**Wonderlattice** — The code for [wonderlattice.com](https://wonderlattice.com), my educational project of hands-on interactive math experiments, is available [here](https://github.com/eyal-weiss/wonderlattice). It is a static site with no build step that runs in any browser, even offline. Contributions, including translations, are welcome.

Contact me for questions or requests.
