---
title: "[ICRA-24] CAPE: Corrective Actions from Precondition Errors using Large Language Models"
date: 2024-01-01
url: "/papers/cape-icra24/"
tags: ["task planning", "large language models", "LLM", "plan recovery", "few-shot planning", "foundation models"]
author: ["Shreyas Sundara Raman", "Vanya Cohen", "Ifrah Idrees", "Eric Rosen", "Ray Mooney", "Stefanie Tellex", "David Paulius"]
description: ""
summary: "TL;DR -- In this paper, we introduce CAPE: an approach to correct errors encountered during robot plan execution. We exploit the ability of large language models to generate high-level plans and to reason about causes of errors."
cover:
    image: "/imgs/ICRA24_CAPE.png"
    alt: "Overview of CAPE's reprompting methodology"
    relative: false
# editPost:
#     URL: "https://davidpaulius.github.io/foon-lhpe/"
#     Text: "Webpage"
---

#### Related Links:

+ [Webpage with Supplementary Materials](https://shreyas-s-raman.github.io/CAPE/)
+ Paper:
  + [arXiv (best version)](https://arxiv.org/abs/2211.09935)
  + [Previous version (FMDM @ NeurIPS 2022)](https://openreview.net/forum?id=cMDMRBe1TKs)

---

#### NOTES:

+ In this paper, we introduce CAPE: an approach to address errors encountered by a robot or agent when executing a plan.
  + We use large language models (LLM) to perform planning and, more importantly, infer the *causes* of errors.
  + We assume that these errors lie in skill preconditions that are not being met by the agent or its environment.
  + This work builds upon a [submission made to the NeurIPS 2022 Workshop on Foundation Models for Decision Making (FDM)](https://openreview.net/forum?id=cMDMRBe1TKs).
+ We showcase our method in simulation (AI2THOR) and with a real robot (Boston Dynamics Spot quadruped robot).

---

#### Citation:

##### Latest Version (ICRA 2024)

S. Sundara Raman, V. Cohen, I. Idrees, E. Rosen, R. Mooney, S. Tellex, and D. Paulius (2024). "CAPE: Corrective Actions from Precondition Errors using Large Language Models". In: *2024 IEEE International Conference on Robotics and Automation (ICRA)*. IEEE.

##### Workshop Version (NeurIPS 2022 FDM Workshop)

S. Sundara Raman, V. Cohen, E. Rosen, I. Idrees, D. Paulius, and S. Tellex (2022). "Planning With Large Language Models Via Corrective Re-Prompting". In: *NeurIPS Workshop on Foundation Models for Decision Making (FMDM)*, NeurIPS 2022.