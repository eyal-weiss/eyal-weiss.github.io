---
title: "When Your Neighbors Are Wrong, Listening to Them Makes You Worse"
date: 2026-03-31
lastmod: 2026-11-30
draft: false
summary: "A graph neural network layer that routes neighbors by how different they look, the tidy story we told about why it worked, and what we found when we went back and checked it."
---

When you average information from your neighbors, and your neighbors are mostly wrong, you get worse — not better.

That sentence sounds obvious when you read it. But an entire class of machine learning models does exactly this, billions of times per second, on some of the most important data structures in computer science. This post is about what happened when we tried to fix that, what looked like a success, and what we found when we went back and checked our own explanation.

*Updated November 2026: an earlier version of this post, and of the paper, claimed that our method works as a diagnostic for the kind of graph you have. That claim did not survive a re-check, and this version says why.*

## What Are Graph Neural Networks?

A **graph** is a collection of things (nodes) connected by relationships (edges). Social networks, molecules, citation databases, web pages — all graphs. A **graph neural network** (GNN) is a neural network that learns by aggregating information from neighbors in a graph. Each node looks at what its neighbors look like, combines that with its own features, and updates itself. Stack a few layers of this, and information flows across the graph.

The key operation is **aggregation**: take your neighbors' features, average them, and use the result to update yourself. This is sometimes called "message passing" — nodes send messages to their neighbors, and each node reads its inbox to decide what it is.

## The Problem: When Neighbors Disagree

This works beautifully when connected nodes tend to be similar — papers cite related papers, friends share interests. This property is called **homophily** ("love of the same"), and most popular GNN architectures were designed with it in mind.

But not all graphs are homophilous. In fraud detection, fraudsters connect to legitimate users, not to each other. In dating networks, well, you get the idea. When connected nodes tend to have *different* labels, the graph exhibits **heterophily** ("love of the different").

Here is the concrete failure mode. Suppose you are a node in class A, and 80% of your neighbors are class B. A standard GNN averages your neighbors' features and hands you the result. That average looks like class B. You just got worse at knowing you are class A. The graph structure that was supposed to help you has actively misled you.

This is not a theoretical concern. On heterophilous benchmark datasets, a plain **MLP** (a multi-layer perceptron — a neural network that completely ignores the graph and only looks at each node's own features) often beats GNNs. The graph is hurting, not helping.

## Our Idea: Route Neighbors by How Different They Look

The core insight behind our method, **CSNA** (Cost-Sensitive Neighborhood Aggregation), is simple: before you aggregate, measure how different each neighbor looks from you in a learned feature space. Then route neighbors through different channels depending on that measurement.

For each edge, we compute a **cost** estimating how likely two connected nodes are to disagree. This cost has two parts: one based on how different the nodes' current representations look (observable divergence), and one the model learns (a heuristic estimate of unreliability). The default version uses only the observable divergence; an optional extension adds the learned estimate, but in practice we found the simpler version works just as well.

Based on this cost, each neighbor's message gets **soft-routed** into one of two channels:

- A **concordant channel** for neighbors that look similar to you (low cost) — these get standard aggregation, because they probably agree with your label.
- A **discordant channel** for neighbors that look different (high cost) — these get a separate transformation, because blindly averaging them in would dilute your signal.

A learned **gate** then decides, for each node, how much to trust each channel versus its own features. On a heterophilous graph, the model can learn to down-weight the concordant channel (few useful same-class neighbors) and up-weight its own features or the separately-processed discordant signal.

The picture below shows what we hoped for: where a standard method treats all different-class neighbors alike, CSNA would tell the helpful ones from the harmful ones.

![Toy example](/images/blog/csna-toy-example.png)

## What the Numbers Looked Like

We tested CSNA on six standard heterophily benchmarks, comparing against seven baselines including GCN, GAT, GraphSAGE, MLP, and several methods specifically designed for heterophily (H2GCN, GPRGNN, ACM-GNN). All methods were tuned over the same hyperparameter grid.

**Four datasets looked like wins.** On Texas, Wisconsin, Cornell and Actor, where averaging your neighbors hurts, CSNA had the highest accuracy on Cornell (72.7%) and was a close second on Actor (35.7% vs. GPRGNN's 36.0%). On Texas (77.0%) and Wisconsin (79.6%) it was 4 to 5 points behind the best method.

**Two were clear losses.** On Chameleon and Squirrel, CSNA scored 54.6% and 37.8%, far below plain GCN at 67.3% and 53.4%.

## The Story We Told First

That split suggested a tidy explanation. There seem to be two kinds of heterophily. In the **adversarial** kind (Texas, Cornell), different-class neighbors mislead you. In the **informative** kind (Chameleon, Squirrel), having different-class neighbors is itself a clue, and a method that filters them throws the clue away. We concluded that CSNA's cost function separates good edges from bad ones in the first case and not in the second, so the cost function could tell you which kind of graph you have. The first version of the paper said so.

## What We Found When We Checked

Months later we went back to verify the numbers behind that claim. Three things did not hold up.

**CSNA was mostly winning by ignoring the graph.** On the four "winning" datasets, CSNA beats a plain MLP by at most 0.7 points. Its large gains over GCN there (8 to 29 points) are the same gains an MLP gets (8 to 33 points). The gate inside the model tells the same story: on those datasets it usually puts most of its weight on the node's own features.

**The separation we measured was an artifact.** We had measured how well the cost function separates same-class from different-class edges, and the scores looked excellent. But the measurement included self-loops, the edge from each node to itself, which is same-class by definition and always gets the best possible score. On small graphs, self-loops outnumber the real same-class edges. Without them, the score (an AUC, where 0.5 is a coin flip) is between 0.52 and 0.73, and it does not differ between the two kinds of datasets: Cornell and Chameleon both get 0.57.

**The design could not route sharply anyway.** Because of how the weights are normalized, the cost can raise or lower a neighbor's weight by a factor of at most 1.65, however different the neighbor looks. Our own theory says that on a graph like Texas you would need about 2.5.

We also found that the paper described a training term that the reported experiments had not used. The revised paper describes what was actually run.

So the honest answer to the question in the paper's title, "When does per-edge routing help?", is: on these benchmarks, and in this form, we found no evidence that it does.

## What We Learned

1. **Compare against the baseline that ignores your idea.** Our method looked good next to other graph methods. Next to an MLP, which never looks at the graph, the advantage disappeared. That comparison was in our own table the whole time.

2. **Measure the mechanism, not only the accuracy.** The accuracy numbers were right. The explanation for them was wrong, and only a direct measurement of what the cost function does to edges showed it. When you measure something about edges, check what is in your edge list.

3. **Not all heterophily is the same, but we cannot tell you which kind you have.** GCN loses to an MLP by 8 to 33 points on four of these graphs and beats it by 15 to 19 on the other two. That difference is real, and the simplest way to see it is the one we already used: train both and compare.

A sharper version of per-edge routing, one whose weights are not capped, might still help. We have not tested it.

---

*"Cost-Sensitive Neighborhood Aggregation for Heterophilous Graphs: When Does Per-Edge Routing Help?" by Eyal Weiss. [arXiv:2603.24291](https://arxiv.org/abs/2603.24291).*

*Code and data: [github.com/eyal-weiss/CSNA-public](https://github.com/eyal-weiss/CSNA-public)*