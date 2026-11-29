
---
layout: page
title: "MarioMind: Super Mario Bros. AI Agent"
description: Training an AI agent to play Super Mario Bros. using reinforcement learning and computer vision.
img: assets/img/mariomind.png
importance: 2
category: fun
related_publications: false
---

## Overview

MarioMind is a reinforcement learning project in which I developed an AI agent capable of playing Super Mario Bros. The project explores how an agent can learn to navigate a game environment, recognize its surroundings, and make decisions through interaction with the environment.

The system combines Proximal Policy Optimization (PPO) with computer vision to interpret the game and determine which actions to take. Rather than relying on predefined gameplay instructions, the agent learns a policy through reinforcement learning.

## Approach

### Computer Vision and Environment

I integrated a Roboflow object detection model into a custom Gym environment to identify relevant objects and information from the game screen. The detected objects are processed into observations that the reinforcement learning agent can use to understand its surroundings.

I also modified the original environment to support these observations and accommodate the object detection pipeline.

### Reinforcement Learning

The agent uses Proximal Policy Optimization (PPO), implemented through Stable-Baselines3, to learn how to play the game.

I experimented with modifying the environment's reward function to encourage better gameplay behavior and improve learning. The agent interacts with the environment, receives feedback, and updates its policy based on its experiences.

## Demonstration

The trained model can be evaluated by running the agent in the game environment.

<div class="row">
    <div class="col-12 mt-3">
        <video controls autoplay muted loop playsinline class="img-fluid rounded z-depth-1" style="width: 100%;">
            <source src="assets/video/mariomind.mp4" type="video/mp4">
            Your browser does not support HTML5 video.
        </video>
    </div>
</div>
<div class="caption">
    MarioMind's reinforcement learning agent playing Super Mario Bros.
</div>

## Future Work

One of the current challenges is that the agent tends to overfit to the first level, limiting its ability to perform well in other levels. Future improvements include implementing spaced repetition to expose the agent to different levels while revisiting previously learned environments.

I also plan to extend the system to interact with an emulator, allowing the agent to process screen captures and control gameplay through keyboard inputs.

## Technologies

- Python
- Stable-Baselines3
- Proximal Policy Optimization (PPO)
- Reinforcement Learning
- OpenAI Gym
- Roboflow
- OpenCV

## Source Code

The complete implementation is available on GitHub:

[**MarioMindv2 – GitHub Repository**](https://github.com/brooogrammer/MarioMindv2)
