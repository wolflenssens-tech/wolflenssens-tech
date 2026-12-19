<img src="assets/banner.svg" alt="Wolf Lenssens, robots that learn from demonstrations, founder of Project Echo" width="100%">

<p align="center">
  <a href="https://huggingface.co/models?author=wolfL&sort=created"><img src="https://img.shields.io/badge/My_newest_models-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="My newest models on Hugging Face"></a>
  <a href="https://huggingface.co/datasets?author=wolfL&sort=created"><img src="https://img.shields.io/badge/My_datasets-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="My datasets on Hugging Face"></a>
  <a href="https://github.com/wolflenssens-tech/Bi-manual-RL"><img src="https://img.shields.io/badge/Bi--manual_RL-ff5a4f?style=for-the-badge&logo=github&logoColor=white" alt="Bi-manual RL on GitHub"></a>
  <a href="https://github.com/wolflenssens-tech/smolvla-RLT"><img src="https://img.shields.io/badge/SmolVLA_+_RLT-3fb950?style=for-the-badge&logo=github&logoColor=white" alt="SmolVLA + RLT on GitHub"></a>
</p>

I build robots that learn from people, plus the computer vision they need to see. My open source work comes first on this page, followed by a project I made for a company.

## Open source

### [Bi-manual RL](https://github.com/wolflenssens-tech/Bi-manual-RL)

Two SO-101 arms learn to stack blocks together.

<p align="center">
  <a href="https://github.com/wolflenssens-tech/Bi-manual-RL"><img src="assets/stacking.gif" alt="Two robot arms stack one block on another, seen from the left wrist, top and right wrist cameras" width="100%"></a>
  <br>
  <sub>One of my training demonstrations at double speed: left wrist, top and right wrist camera.</sub>
</p>

The arms run from a laptop while a remote GPU server does the heavy work. The repository has the configs, scripts and guides to build the same setup.

<img src="assets/learning-loop.svg" alt="Record, filter, train, run and correct, then train again" width="100%">

### [SmolVLA + RLT](https://github.com/wolflenssens-tech/smolvla-RLT)

A robot that practises. A small network on top of a trained model learns from every run: I press success or fail, and it adjusts.

<a href="https://github.com/wolflenssens-tech/smolvla-RLT"><img src="assets/rlt-critic-actor.svg" alt="Example: the robot tries grasping higher, as planned and lower. A person judges the runs, the critic rates lower grasps best, and the actor starts to grasp lower on purpose" width="100%"></a>

The method comes from the paper [RL Token](https://arxiv.org/abs/2604.23073). I built it for two arms. It is experimental, and the repository explains how it works step by step.

### Models

I publish new models all the time. [See the newest ones on Hugging Face](https://huggingface.co/models?author=wolfL&sort=created).

## For companies

### [Greencycl](https://github.com/wolflenssens-tech/Greencycl_robohouse)

A robot arm that picks up bluewrap, the polypropylene wrapping used in hospitals. Greencycl recycles it and loads its machine by hand. I built this proof of concept during my internship at RoboHouse.

<p align="center">
  <a href="https://github.com/wolflenssens-tech/Greencycl_robohouse"><img src="assets/greencycl-robot.jpg" alt="A UR5e robot arm grasps a green sheet of bluewrap from the floor, next to a table with two crates" width="100%"></a>
  <br>
  <sub>The test setup at RoboHouse.</sub>
</p>

I trained the vision model on 143 photos that I labelled myself. It looks for a fold the gripper can hold.

<img src="assets/greencycl-steps.jpg" alt="Four steps: a RealSense camera looks, YOLO detects a fold, the software finds position, height and angle, and a UR5e picks up the bluewrap" width="100%">

In its best minute, the robot picked up 8 bluewraps on its own.
