---
title: "Dex-S0: A Hand-Object Interaction Controller to Map Coarse Behaviors into Fine-Grained Actions"
date: 2026-11-20
weight: 1
authors: ["Anas Houssaini", "Francois Hogan", "Kenneth Shaw", "Mustafa Mukadam", "Nur Muhammad Mahi Shafiullah", "Homanga Bharadhwaj", "Jitendra Malik", "Julen Urain"]
venue: "Preprint"
tags: ["dexterous manipulation", "robot learning", "agentic models"]
description: "Dex-S0: a System 0 for dexterity. An agent sends a skill and a rough hand motion; Dex-S0 reads the wrist depth image and turns it into a precise grasp."
summary: "Dex-S0 is a general dexterous controller: an agentic model, a learned policy or a person sends a skill and two rough hand poses, and Dex-S0 turns them into precise wrist and finger actions from local wrist depth, trained only on robot play data. With GPT-6 Astra and Claude Opus, it raises success from 48% to 88% on pick-and-place and from 3% to 63% on tool use in simulation, and is evaluated on five real-world tasks."
links:
  - name: Paper
    url: https://arxiv.org/abs/2611.38281
  - name: Project page
    url: https://dexs0.com/
  - name: Blog post
    url: /blog/duck-s0/
media:
  video: "media/teaser.mp4"
  poster: "media/teaser.jpg"
  image: "media/card.jpg"
  alt: "Dex-S0 turning a rough hand motion into a precise grasp from the wrist camera."
  gallery:
    - video: "media/teaser.mp4"
      poster: "media/teaser.jpg"
      caption: "An agent sends a rough hand motion. Dex-S0 fixes it from the wrist camera."
cover:
  image: "media/card.jpg"
  alt: "Dex-S0, a System 0 for dexterity."
  relative: true
---

## Overview

An agent sends a skill and a rough hand motion. Dex-S0 reads the wrist depth image and makes the motion precise. It sits below high-level planners (a "System 0" under System 1 and 2), so agentic models such as GPT-6 Astra and Claude Opus can perform dexterous manipulation without learning fine-grained control themselves.

- Inputs: a skill and two hand poses from an agentic model, a learned policy, or a person.
- Trained only on robot play data, guided by local wrist depth.
- Pick-and-place success rises from 48% to 88% and tool use from 3% to 63% in simulation; evaluated on five real-world tasks.

See the [project page](https://dexs0.com/) for videos and the in-browser simulator, and the [Duck S0 post](/blog/duck-s0/) for how S0 drives a real duck.

## Citation

```bibtex
@misc{houssaini2026dexs0,
  title   = {{Dex-S0}: A Hand-Object Interaction Controller to Map Coarse Behaviors into Fine-Grained Actions},
  author  = {Houssaini, Anas and Hogan, Francois and Shaw, Kenneth and Mukadam, Mustafa and Shafiullah, Nur Muhammad Mahi and Bharadhwaj, Homanga and Malik, Jitendra and Urain, Julen},
  journal = {arXiv preprint arXiv:2611.38281},
  year    = {2026}
}
```
