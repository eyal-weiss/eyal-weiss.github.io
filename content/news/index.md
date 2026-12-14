---
title: "News"
layout: "single"
url: "/news/"
summary: "News from Eyal Weiss, postdoc at the CMU Robotics Institute: papers, awards, projects and workshops."
ShowToc: false
---

**News: announcements and ongoing projects**

- New arXiv preprint on motion planning 🎉 *"Asymptotically Optimal Sampling-Based Motion Planning by Anytime Incremental Lazy Bidirectional Heuristic Search"* (with Y. Wang, S. Koenig and O. Salzman). Sampling-based planners find paths for robots by searching a graph of randomly sampled states, and they usually search it in one direction. Searching from the start and from the goal at once can, in theory, reduce the search effort exponentially when the two searches are guaranteed to meet in the middle, but turning this into practical gains for sampling-based planning had remained open. The paper presents a framework that does so, with two planners, BLIT* and BRIT*. Both keep the usual guarantees (probabilistic completeness and asymptotic optimality) and spend the expensive collision checks mainly near obstacles, and BRIT* repairs its search trees when edges turn out to be invalid, instead of searching again from scratch. In the experiments, they find initial solutions earlier and converge faster than other sampling-based planners, particularly on high-dimensional nonholonomic and kinodynamic problems. Check it out on [arXiv](https://arxiv.org/abs/2612.18940)!

- Three new arXiv preprints on clustering 🎉 All three follow e-means, a recent mini-batch k-means algorithm, now part of the FAISS library, that reaches the error of standard k-means about ten times faster on large embedding datasets. One of its steps, called revival, periodically removes small clusters and reuses their centers to split large ones.
  - *"Small Is Not Dead: Distance-Aware Cluster Revival for e-means"* ([arXiv](https://arxiv.org/abs/2611.18238), [code](https://github.com/eyal-weiss/emeans-distance-revival)). Size alone cannot tell a redundant cluster from one that covers a rare, isolated group of points, so a small cluster is removed only if its center is close to another center. On data with small isolated groups, this lowers the test error by up to about 80%; on the e-means paper's own benchmarks, the results are unchanged.
  - *"Revive What Pays: Evidence-Weighted Net-Gain Revival for Mini-Batch k-Means"* ([arXiv](https://arxiv.org/abs/2611.36708), [code](https://github.com/eyal-weiss/emeans-net-gain-revival)). The estimates that guide revival are precise for large clusters and mostly noise for small or young ones. This paper treats each move as a decision under uncertainty: a center is moved only if the gain of the split is more likely than not to exceed the cost of the removal. In a pre-registered study, this lowers the test error by a few percent and the training error by almost 10% after two passes over the data, relative to the strongest earlier rule on its benchmarks.
  - *"miniREM: a few-pass EM algorithm for Gaussian mixtures"* ([arXiv](https://arxiv.org/abs/2612.11252), [code](https://github.com/eyal-weiss/minirem)). Carries the ideas of e-means over to the EM algorithm for Gaussian mixture models. On its evaluation datasets, miniREM reaches the held-out likelihood of standard EM in two to five passes over the data (the median over random seeds), over ten times fewer than EM takes, and the number of passes is its only setting. It supports diagonal covariances only.

- Our paper *"From Agent Centric to Obstacle Centric Planning: A Makespan-Optimal Algorithm for the Multi-Agent Warehouse Rearrangement Problem"* (with Y. Sherma, H. Peer and O. Salzman) was accepted for publication in the **Artificial Intelligence Journal (AIJ)** 🎉 It extends our SoCS 2025 paper, which won the **Best Paper Award**. The final version will be out in the next few months; until then, check out the [conference paper](https://ojs.aaai.org/index.php/SOCS/article/view/35985/38140) and the [blog post](/blog/2026-03-23-warehouse-rearrangement/) on its main idea: plan for the packages, not the robots.

- Our paper *"Generalizing Multi-Objective Search via Objective-Aggregation Functions"* (with H. Peer, R. Alterovitz and O. Salzman) was accepted to **IEEE Robotics and Automation Letters (RA-L)** 🎉 Check it out on [IEEE Xplore](https://doi.org/10.1109/LRA.2026.3741789) or [arXiv](https://arxiv.org/abs/2509.22085)!

- Launched **[Wonderlattice](https://wonderlattice.com)** 🎉, an educational side project: a free collection of small, hands-on experiments with big mathematical ideas, for curious minds of any age, with no background needed. It has thirteen "rooms", each built around one surprise: draw flowers with two turning arms, roll three dice that beat each other in a circle, weave houndstooth on a tiny loom, send a picture through a storm of flipped bits, and more. Every room comes with an optional explanation (with sources) and a visiting mathematician. No scores, accounts, ads or tracking, just play. The code is open source on [GitHub](https://github.com/eyal-weiss/wonderlattice), and ideas, fixes and translations are welcome!

- Started a new position as a postdoctoral researcher at the [Robotics Institute](https://www.ri.cmu.edu/), Carnegie Mellon University, affiliated with the [Search-based Planning Laboratory (SBPL)](https://www.ri.cmu.edu/robotics-groups/search-based-planning-laboratory/) and the [ARCS Lab](https://arcs-group.github.io/) 🎉

- Submitted my first paper in the field of Graph Neural Networks (technique inspired by search ideas). Check out the [preprint](https://arxiv.org/abs/2603.24291) and the [blog post](/blog/2026-03-31-per-edge-routing-gnns/).

- Submitted a cool & semi-educational paper to IROS 2026. Update: the preprint, *"A Principled Methodology for Motion Planning of Novel Robots: A Case Study on the Multi-Stable Robot"* (with Y. Harpaz, L. Salem and O. Salzman), is on [arXiv](https://arxiv.org/abs/2612.03681).

- Opened a blog 🥳 The idea is to reflect ongoing developments in the field of robotics, through my POV, in simple language. Once in a while I will also write about other (non-robotics-related) technical aspects of my work (AI, planning, search, control).

- Submitted several grant proposals. Further details will be released upon notification. Update: Toyota research grant approved :)

- Physical integration of our group's motion planner with our prototype snake-like robot was successfully achieved.

- Started work on extending our 2025 SoCS paper *"From Agent Centric to Obstacle Centric Planning: A Makespan-Optimal Algorithm for the Multi-Agent Warehouse Rearrangement Problem"* in a few natural sub-optimal directions. Update: the extension was accepted to AIJ 🎉

- Extension of our 2025 IJCAI paper *"Bidirectional Search while Ensuring Meet-In-The-Middle via Effective and Efficient-to-Compute Termination Conditions"* is almost done 😊. It extends both theory to provide better explanations to our results and empiric evaluation with additional domains, metrics and another ablation study.

- Submitted a really cool paper to ICRA 2026! More details will be released soon 😀 Update: ICRA ->  WAFR. Update: published in IEEE RA-L as *"Generalizing Multi-Objective Search via Objective-Aggregation Functions"* (see above) 🎉

- Working on a high-performance motion planner that unifies many proven techniques: laziness, sampling-based, incremental computation, anytime search scheme (and more). Update: the preprint is on [arXiv](https://arxiv.org/abs/2612.18940) (see above) 🎉

- Our joint (cross-faculty collaboration between computer science, mechanical engineering and civil engineering) project on *"Autonomous Multi-Stable Robot (MSR) for Search and Exploration"* was renewed for another year 🥳. This project revolves around developing a physical MSR, which resembles a snake-like robot, and various capabilities for it -- actuation, sensing, state estimation, motion planning and more. It is challenging and brings a lot of fun!

**Workshop organization:**

- Co-organized RIPL Workshop at ICAPS 2026 (July, Montréal)
- Co-organized HSDIP Workshop at ICAPS 2025 (November, Melbourne)
- Co-organized RDDPS Workshop at ICAPS 2024 (June, Banff)
- Co-organized RDDPS Workshop at ICAPS 2023 (July, Prague)
