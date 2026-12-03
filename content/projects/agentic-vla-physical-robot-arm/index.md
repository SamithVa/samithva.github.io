---
title: "Agentic VLA on a Physical Robot Arm: A Mind Beyond One Policy"
date: 2026-08-01
author: "Samith Va"
categories: [embodied-ai, robotics]
tags: [VLA, agents, PiPER, inverse-kinematics, robot-arm, EMERGE-Policy]
summary: "Treating a VLA as one skill an agent can call, so a PiPER arm can plan, check its own work, and recover during long manipulation tasks."
showToc: true
draft: false
cover:
  image: cup-stacking.gif
  alt: "PiPER robot arm moving cups one at a time to build a cup pyramid"
  relative: true
  hiddenInSingle: true
---

## The idea

A vision-language-action (VLA) model is good at one thing: turning an image and an instruction into the next few motions. Ask it to "pick up the cup" and it often succeeds. Ask it to build a pyramid out of six cups and it has no notion of which cup comes next, whether the last placement worked, or what to do when it didn't.

People handle long tasks differently. We break them into steps, check each one, and fix mistakes locally instead of starting over. So instead of asking one policy to do everything, we treat the VLA as **one skill among several** and put an **agent** in charge of deciding when to use it.

That is the idea behind **EMERGE-Policy: A Robot Mind Emerges Beyond a Single Policy**: the robot's "mind" is not a single model, but what emerges when specialized parts plan, perceive, act, verify, and remember together. My part of the project was deploying this system on a physical **PiPER** robot arm.

![PiPER arm building a cup pyramid one cup at a time.](cup-stacking.gif)

*The PiPER arm building a cup pyramid, sped up 8x.*

## How the agent is organized

![EMERGE-Policy architecture: the Main Agent with its active context, the Sub-Agent Suite, the unified Skill Library, persistent task state, the recovery Branch Stack, and real-robot execution.](paper_figure.png)

The system has three kinds of parts:

- **Main Agent.** Keeps a compact view of the task: the current subgoal, plan status, and recent evidence. It splits the instruction into subgoals, each with a target, an intended change, and a clear success criterion, then decides what to call next.
- **Sub Agents.** Separate helpers for **perception**, **verification**, **monitoring**, and **memory**. Each works in its own context and returns only short, structured evidence, so the Main Agent isn't flooded with raw camera frames and logs.
- **Skill Library.** Everything that acts or predicts is wrapped as a skill with the same interface:
  - **Operation** skills produce actions: the VLA, motion policies, primitives.
  - **Imagination** skills predict outcomes: a world model can preview candidate actions.
  - **Evaluation** skills judge progress: goal matching, criterion checks, failure analysis.

Because every skill shares one interface, different VLA and world-model backends can be swapped in without retraining anything.

## The loop: act, check, recover

Each step follows the same closed loop:

1. The Main Agent picks a subgoal and a skill.
2. The skill runs on the robot.
3. Verification checks the result against the subgoal's success criterion.
4. **Success** moves the plan forward. **Failure** produces a short written diagnosis, and a local recovery goal is pushed onto a **Branch Stack**, so the robot fixes just that step, such as re-grasping a dropped cup, before returning to the plan. Only if local recovery fails does the agent replan the whole task.

Progress lives in persistent task files (plan, history, memory), so a long task survives interruptions without losing its place.

## On the real arm

On the PiPER arm, the skills split the work the way the agent intends:

- **Perception** finds the target object on the table.
- **Inverse kinematics** moves the arm to approach it, which is fast and precise for getting into position.
- **The VLA** takes over for the contact-rich part: grasping, placing, and stacking.
- **Verification** looks at the scene afterwards and confirms the subgoal before the agent moves on.

### Cup stacking

The main real-robot task is: *"Build a three-tiered pyramid using six cups in the prescribed order."* Cups start scattered on the table. The robot must place three cups upside down side by side, then two on top, then one at the peak. It is long, it needs precise placement, and every step depends on the last, which makes it a good test of planning, memory, and recovery together.

Across **100 real-robot trials**, the system kept a high completion rate. It still reached **92%** success with moderate changes in cup size, **93–94%** with changes in cup color, and **86%** when we interrupted it mid-task and it had to recover.

### A longer household task

The same agent handles multi-step tasks beyond stacking. Here it opens a drawer, puts a piece of fruit inside, closes the drawer, moves a plate on top of the cabinet, and places a banana on the plate, with each step its own subgoal.

![PiPER arm opening a drawer, storing fruit, closing it, then placing a plate and a banana.](drawer-tidy.gif)

*A multi-step tidy-up task, sped up 5x.*

## Results

Without fine-tuning the underlying VLA, the agent layer improves on the policies it calls:

- **LIBERO:** 99.2% average success with the world-model pathway, versus 98.5% for the Cosmos Policy backend alone. The π0.5 pathway reaches 98.8% versus 96.8%.
- **LIBERO-Plus:** 93.9% average success under seven kinds of perturbation, versus 82.2% for Cosmos Policy. Removing imagination and selection drops this to 85.1%.
- **LIBERO-Pro:** 77.8% on implicit instructions, including 95.7% on Spatial-S and 59.1% on LIBERO-10-S.
- **Efficiency:** task-specific priors cut planning steps by 24.7% and wall-clock time by 16.3% at similar success rates.

[Read the paper on arXiv](https://arxiv.org/abs/2608.29896)
