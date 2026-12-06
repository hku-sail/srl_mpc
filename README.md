<div align="center">

# SRL-MPC

**Shape-Aware Reinforcement Learned Model Predictive Control**

[Project Website](https://hku-sail.github.io/srl_mpc/) ·
[Paper](https://arxiv.org/abs/2608.21175) ·
[Demonstrations](https://hku-sail.github.io/srl_mpc/#demonstrations)

[Ruihua Han](https://hanruihua.github.io/)<sup>1</sup>,
[Rui Gao](https://github.com/hfr2015)<sup>2</sup>,
[Zhe Liu](https://happinesslz.github.io/)<sup>1</sup>,
[Xinyi Wang](https://lawliet9666.github.io/)<sup>3</sup>,
[Chang Chen](https://scholar.google.com/citations?hl=en&user=1jx4TqkAAAAJ)<sup>1</sup>,
[Shuai Wang](https://siat-invs.com/)<sup>4</sup>,
[Qi Hao](https://cse.sustech.edu.cn/faculty/~haoq/)<sup>2</sup>,
[Jia Pan](https://ai.hku.hk/people/academic-staff/jpan)<sup>1</sup>, and
[Hengshuang Zhao](https://hszhao.github.io/)<sup>1</sup>

<sup>1</sup><img src="docs/assets/institutions/hku.png" alt="The University of Hong Kong" title="The University of Hong Kong" height="56" align="top">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<sup>2</sup><img src="docs/assets/institutions/sustech.png" alt="Southern University of Science and Technology" title="Southern University of Science and Technology" height="56" align="top">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<sup>3</sup><img src="docs/assets/institutions/umich.svg" alt="University of Michigan" title="University of Michigan" height="48" align="top">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<sup>4</sup><img src="docs/assets/institutions/siat.png" alt="Shenzhen Institutes of Advanced Technology" title="Shenzhen Institutes of Advanced Technology" height="56" align="top">

</div>

> **TL;DR:** SRL-MPC combines shape-aware high-order control barrier function
> (HOCBF) residual penalties with reinforcement learning for online MPC parameter
> adaptation, enabling efficient and adaptive navigation of heterogeneously
> shaped robots in dense crowds using explicit footprint models.

## News

- Our paper has been accepted to NeurIPS 2026! 

## Overview

SRL-MPC is a distributed navigation framework for heterogeneous robot crowds.
It derives compact geometric separation features (GSFs) from circular and
convex-polygon footprints, then uses a learned policy to adapt interpretable
planning parameters from the local crowd geometry. This combines the
adaptability of reinforcement learning with explicit, model-based MPC control.

## Demos

One policy, trained with 15 robots. The first clip keeps the training shapes and
raises the crowd to 25 robots; the other five are held-out scenes, run without
retraining. All clips are random episodes at 2× speed. Click a preview to open
the full video.

▶ [Overview film (1:46)](https://hanruihua.github.io/Demo/srl_mpc/film/srl-mpc-overview.mp4) ·
[All demonstrations](https://hku-sail.github.io/srl_mpc/#demonstrations)

| Dense crowd, 25 robots | Nonconvex union | Cross geometry |
|:---:|:---:|:---:|
| [<img src="https://hanruihua.github.io/Demo/srl_mpc/readme/dense-crowd-25.gif" alt="SRL-MPC demo: dense crowd with 25 robots" width="250">](https://hanruihua.github.io/Demo/srl_mpc/density/random-polygon-n25-episode-b.mp4) | [<img src="https://hanruihua.github.io/Demo/srl_mpc/readme/nonconvex-union.gif" alt="SRL-MPC demo: nonconvex union scene" width="250">](https://hanruihua.github.io/Demo/srl_mpc/ood/nonconvex-union.mp4) | [<img src="https://hanruihua.github.io/Demo/srl_mpc/readme/cross-geometry.gif" alt="SRL-MPC demo: cross geometry scene" width="250">](https://hanruihua.github.io/Demo/srl_mpc/ood/cross-geometry.mp4) |
| **Through traffic** | **Circular exchange** | **Heterogeneous dynamics** |
| [<img src="https://hanruihua.github.io/Demo/srl_mpc/readme/through-traffic.gif" alt="SRL-MPC demo: through traffic scene" width="250">](https://hanruihua.github.io/Demo/srl_mpc/ood/through-traffic-episode-b.mp4) | [<img src="https://hanruihua.github.io/Demo/srl_mpc/readme/circular-exchange.gif" alt="SRL-MPC demo: circular exchange scene" width="250">](https://hanruihua.github.io/Demo/srl_mpc/ood/circular-exchange-episode-b.mp4) | [<img src="https://hanruihua.github.io/Demo/srl_mpc/readme/heterogeneous-dynamics.gif" alt="SRL-MPC demo: heterogeneous dynamics scene" width="250">](https://hanruihua.github.io/Demo/srl_mpc/ood/heterogeneous-dynamics.mp4) |

More real-world demos will be provided soon.

## Architecture

<p align="center">
  <img src="https://hku-sail.github.io/srl_mpc/assets/architecture.png"
       alt="SRL-MPC architecture from crowd geometry through learned MPC parameter adaptation to robot control"
       width="100%">
</p>

## Code

The source code will be released upon acceptance of the paper. 
