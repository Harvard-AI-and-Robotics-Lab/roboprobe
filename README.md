<div align="center">

# RoboProbe

### Benchmarking Physical Plausibility of Robot World Models

[![Paper](https://img.shields.io/badge/arXiv-2611.32152-b31b1b.svg)](https://arxiv.org/abs/2611.32152)
[![Project Page](https://img.shields.io/badge/Project-Page-1f5fbf)](https://harvard-ai-and-robotics-lab.github.io/roboprobe/)
[![GitHub](https://img.shields.io/badge/GitHub-Code_coming_soon-181717?logo=github)](https://github.com/Harvard-AI-and-Robotics-Lab/roboprobe)
[![Dataset](https://img.shields.io/badge/🤗%20Dataset-RPBench-yellow)](https://huggingface.co/datasets/RoboProbe/RPBench)

Five physical laws. Evidence-grounded metrics. An agent that audits them.

</div>

![RP-Bench and RoboProbe at a glance](assets/fig/fig1_overview.webp)

## Links

- Project page: [harvard-ai-and-robotics-lab.github.io/roboprobe](https://harvard-ai-and-robotics-lab.github.io/roboprobe/)
- Paper: [RoboProbe: Benchmarking Physical Plausibility of Robot World Models](https://arxiv.org/abs/2611.32152)
- Dataset: [RoboProbe/RPBench](https://huggingface.co/datasets/RoboProbe/RPBench)
- Code: coming soon

## Overview

RoboProbe evaluates the physical plausibility of generated robot videos with five law-specific metrics: Contact
fidelity, Object persistence, Solidity, Robot deformation and Object deformation. Each metric combines spatiotemporal
evidence from segmentation, tracking, 3D geometry or appearance comparison with targeted VLM reasoning, and an agentic
framework coordinates the metrics and refines their evidence.

RP-Bench contains 761 human-labeled generated videos from five video generators and 130 real demonstrations, covering
239 manipulation tasks from 12 robot datasets.

## Method

![Five metrics, run as tools of agents](assets/fig/fig2_method.webp)

*A measurement agent calls one metric per law. An audit agent checks the evidence without seeing scores or labels,
and accepts, abstains, or starts evidence repair, edge-case inspection or audit refinement before the metric reruns.*

## Results on RP-Bench

| Law | Checks that | RoboProbe AUROC | Gemini 4 Argon AUROC |
| --- | --- | :---: | :---: |
| Contact fidelity | an object starts to move only after the robot touches it | **0.889** | 0.800 |
| Object persistence | an object never duplicates, appears from nowhere or vanishes | **0.957** | 0.919 |
| Solidity | an object never passes through a solid surface or becomes embedded in it | **0.894** | 0.781 |
| Robot deformation | each robot link stays rigid while the joints articulate | **0.851** | 0.795 |
| Object deformation | a rigid object keeps its shape and appearance while the robot handles it | **0.881** | 0.843 |
| **Average** | | **0.894** | 0.828 |

Gemini 4 Argon sees 16 sampled frames and a law-specific question. RoboProbe also localizes each violation: its median
frame error, averaged over the five laws, is 3.9 frames.

## Examples

Labelled violations for all five laws, each with the annotated frame, RoboProbe's frame and Gemini's frame on one
timeline, are on the [project page](https://harvard-ai-and-robotics-lab.github.io/roboprobe/#examples).

## Repository

```
index.html        the project page
assets/fig/       paper figures
assets/videos/    example videos shown on the page
assets/posters/   poster frames of the example videos
```

## Citation

```bibtex
@article{yang2026roboprobe,
  title   = {RoboProbe: Benchmarking Physical Plausibility of Robot World Models},
  author  = {Yang, Zhuoying and Ni, Jiachen and Guo, Yichen and Wu, Xiaoshan and Wang, Mengyu},
  journal = {arXiv preprint arXiv:2611.32152},
  year    = {2026}
}
```
