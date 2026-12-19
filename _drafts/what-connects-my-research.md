---
title: "What Connects My Research"
description: "Shadows, reflections, video, hyperspectral worlds, deepfakes and diffusion language models look like unrelated topics. Here is the thread that runs through them."
tags: [research, reflection]
---

<!-- DRAFT. Rename this file to _posts/YYYY-MM-DD-what-connects-my-research.md when it is ready. -->

People sometimes ask why my papers jump between shadow removal, reflection removal, video super-resolution, hyperspectral rendering, face verification and diffusion language models. For a while I asked myself the same question.

[你的開場故事：什麼時候開始問自己「我的核心是什麼」？]

## One question, three parts

The thread I keep coming back to is this: **how do we build a faithful picture of the world from imperfect observations, and do it cheaply enough to be useful?** It splits into three parts.

**Perception: recover what is missing.** A shadow hides the true color of a surface. Glass mixes two scenes onto one sensor. A low-resolution frame has lost its detail. PhaSR, ReflexSplit, DRCT and ReLoopVSR are all attempts to put that information back.

**Trust: know when the result can be believed.** Recovering information is only half the job. Doctor Trigger asks whether a face photo is really the one its owner released; my deepfake-detection work asks the same question from the other side.

**Efficiency: make it run where it is needed.** ELSA keeps exact attention within linear memory, C⁴ stops a diffusion language model once its answer is settled, and ForceEdit keeps a thousand edits stable without extra inference cost.

[你的反思：這三個部分怎麼互相影響？例如：為什麼你總是先找物理先驗，再加參數？]

## Why work across fields

[你的話：跨領域對你的意義。可以舉一個從 A 領域帶到 B 領域的具體想法。]

## What comes next

[你的話：接下來想往哪裡走，例如 efficient embodied AI。]
