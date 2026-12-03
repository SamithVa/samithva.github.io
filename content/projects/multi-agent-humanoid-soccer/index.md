---
title: "Multi-Agent Humanoid Soccer: From Skills to Teamwork"
date: 2026-03-31
author: "Samith Va"
categories: [embodied-ai, robotics]
tags: [Isaac-Lab, MuJoCo, Booster-T1, humanoid, reinforcement-learning, multi-agent]
summary: "Training a Booster T1 humanoid on separate soccer skills, so that a high-level controller can call them and, later, coordinate a team."
showToc: true
draft: false
cover:
  image: ball-chasing.gif
  alt: "Booster T1 humanoid turning to follow a football in the lab"
  relative: true
  hiddenInSingle: true
---

## The idea

A soccer team doesn't think in joint torques. A player decides *what* to do, such as go to the ball, kick, or hold position, and the body handles *how*. We wanted humanoid robots to work the same way.

So instead of training one large policy to play the whole game, we train the robot on **separate skills**, each its own reinforcement-learning policy. Every skill is a reliable action with a simple interface, for example "walk at this velocity" or "kick the ball". A **high-level controller** sits on top and acts as the agent: it looks at the game state, picks which skill to run, and gives it a target.

That split is what makes teamwork possible. Once each robot has a small set of skills it can call, coordinating several robots becomes a question of choosing skills for each player, such as one robot chasing the ball while another holds a supporting position, rather than retraining low-level control for every new tactic.

![Booster T1 turning to follow a football using its onboard camera.](ball-chasing.gif)

*The Booster T1 follows a moving ball using only its onboard camera (sped up 2x).*

## How the system fits together

![Pipeline: RGB-D image to ball state estimator, then ball state, joint state, and commands into the trained policies, which output actions.](system-architecture.webp)

The system has three layers:

1. **Perception** turns the onboard RGB-D camera into a ball state the rest of the system can use.
2. **Skills** are learned policies. Each takes the robot's joint state, the ball state, and a command, and outputs joint actions.
3. **High-level control** decides which skill runs and what command it gets. Today this is one robot following the ball; the same layer is where multi-robot coordination goes next.

## Step 1: Learning skills in simulation

Each skill is trained in **Isaac Lab** with reinforcement learning, then checked in **MuJoCo** before it touches the real robot. Running a policy in a second simulator with different physics catches behavior that only works because of one engine's quirks. A skill that fails at either stage goes back to training.

![Training loop: train in simulation, validate sim-to-sim, deploy on the real robot, and return to training on failure.](training-loop.png)

So far we have two skills: an **approach-and-kick** policy and a **command-following walking** policy. Both run in MuJoCo after training in Isaac Lab.

![Two skills in MuJoCo: the robot kicks the ball, then walks on command.](sim2sim-skills.gif)

*Sim-to-sim check: the kicking skill, then the walking skill, running in MuJoCo.*

### A soccer field in MuJoCo

To test skills in something closer to a match, we designed our own soccer environment in MuJoCo: a grass pitch, a ball, and the Booster T1. The robot's head camera is rendered too (inset, top right), so we can see the game from the same viewpoint the real RGB-D camera has and check skills against what the robot would actually see.

![The Booster T1 dribbling and kicking a ball on the MuJoCo soccer field, with its head-camera view inset.](mujoco-soccer-env.gif)

*Our MuJoCo soccer environment, with the robot's onboard camera view at top right.*

## Step 2: Seeing the ball

Skills are only as good as what they are told about the world. In simulation the ball position is given for free; on the real robot it has to come from the camera.

A **RealSense D455** provides synchronized RGB and depth. The estimator detects the ball and takes the center of its pixel mask. It combines a depth reading with a geometric estimate from the ball's known size in the image, then back-projects the point into the robot's base frame. That 3D position is the ball state the skills consume.

![RGB view with the detected ball and its distance, beside the matching depth map.](ball-detection-rgbd.gif)

*Live ball detection: the RGB view with the estimated distance (left) and the depth map (right).*

![RGB-D workflow for ball detection, distance estimation, and 3D projection.](ball-information-workflow.webp)

## Step 3: Running a skill on the real robot

With perception in place, the loop runs on the physical Booster T1: the camera gives the ball position, and the policy turns it into steps toward the ball. The robot reorients and keeps following the ball as it is moved around the room, all from onboard sensing.

Deployment also showed where simulation and reality disagree most: the **ankle joints** have the largest sim-to-real gap of any joint, and gait stability is very sensitive to them. Increasing ankle damping is the first fix for steadier walking.

## What's next: from one player to a team

The pieces for collaboration are now in place: skills with simple interfaces, and a perception layer that every robot can run. The next steps are:

- **Team-level control:** a high-level agent that assigns roles across robots (chaser, supporter, defender) and picks skills for each.
- **Ball velocity:** adding optical flow to the estimator, so players can anticipate where the ball is going, not just where it is.
- **Close-range tracking:** depth becomes unreliable when the ball is very near, and the ball can leave the camera view, so the robot loses track during approach.
- **More skills:** dribbling and positioning, so the controller has more to choose from.
