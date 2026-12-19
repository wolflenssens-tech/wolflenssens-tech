<img src="assets/banner-blue.svg" alt="Wolf Lenssens, robots that learn from demonstrations, founder of Project Echo" width="100%">

<p align="center">
  <a href="https://huggingface.co/models?author=wolfL&sort=created"><img src="https://img.shields.io/badge/Newest_models-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Newest models on Hugging Face"></a>
  <a href="https://huggingface.co/datasets?author=wolfL&sort=created"><img src="https://img.shields.io/badge/Datasets-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Datasets on Hugging Face"></a>
  <a href="https://github.com/wolflenssens-tech/Bimanual-imitation-Learning"><img src="https://img.shields.io/badge/Bimanual_imitation_learning-ff5a4f?style=for-the-badge&logo=github&logoColor=white" alt="Bimanual imitation learning on GitHub"></a>
  <a href="https://github.com/wolflenssens-tech/smolvla-RL"><img src="https://img.shields.io/badge/SmolVLA_+_RLT-3fb950?style=for-the-badge&logo=github&logoColor=white" alt="SmolVLA + RLT on GitHub"></a>
</p>

Robot arms that learn tasks with imitation learning and reinforcement learning, and computer vision that tells a robot where to grasp.

## Open source projects

### [Bimanual imitation learning](https://github.com/wolflenssens-tech/Bimanual-imitation-Learning)

A tutorial for teaching two SO-101 arms to stack blocks together, with three cameras and [LeRobot](https://github.com/huggingface/lerobot). It goes from teleoperation, recording and training to running the policy on the robot.

<p align="center">
  <a href="https://github.com/wolflenssens-tech/Bimanual-imitation-Learning"><img src="assets/stacking.gif" alt="Two robot arms stack one block on another, seen from the left wrist, top and right wrist cameras" width="100%"></a>
  <br>
  <sub>A demonstration at double speed: left wrist, top and right wrist camera.</sub>
</p>

The policy (ACT, SmolVLA or pi0.5) runs on a GPU server. A laptop sends it the images and joint positions and gets the next joint targets back.

In the advanced part, the policy learns on the robot itself. It covers two reinforcement learning methods for a bimanual setup:

| Method | How it learns | On two arms |
|---|---|---|
| [HIL-SERL](https://github.com/wolflenssens-tech/Bimanual-imitation-Learning/blob/main/docs/07-hil-serl.md) | A new policy learns by trying on the real robot. A reward classifier looks at the three cameras and decides if the blocks are stacked. A person takes over with the leader arms when it goes wrong | LeRobot only supports this for one arm. This version controls all 12 joints and allows a takeover with both leader arms |
| [RLT](https://github.com/wolflenssens-tech/Bimanual-imitation-Learning/blob/main/docs/08-rlt.md) | A trained SmolVLA stays frozen. A small network on top learns small changes to its movements from a success or fail after every run | An implementation of the RL Token paper for two arms, with corrections from both leader arms. It is explained below |

### [SmolVLA + RLT](https://github.com/wolflenssens-tech/smolvla-RL)

Reinforcement learning on top of a trained SmolVLA, so the robot learns from every run. This is a version for two arms, based on the paper [RL Token](https://arxiv.org/abs/2604.23073).

<a href="https://github.com/wolflenssens-tech/smolvla-RL"><img src="assets/rlt-actor-critic.svg" alt="During a run, the actor adjusts SmolVLA's action chunk and the robot runs it. After the run a person presses success or fail, the critic learns what leads to a success and trains the actor for the next run" width="100%"></a>

SmolVLA is frozen. It looks at the cameras and predicts an action chunk: the joint targets for the next 10 steps. What it sees is also packed into one vector, the RL token. The actor, a small network on top, uses both. It changes each joint target by at most 5 degrees and tries small variations.

After every run, a person presses success or fail. That is the reward. The critic, a second network, learns from all runs so far which changes lead to a success. It then trains the actor to pick the changes it rates highest. The next attempt builds on what the earlier ones taught it.

RLT runs on the robot. Its success rate has not been compared with plain SmolVLA yet.

### Models

The trained models and datasets are on Hugging Face. [See the newest models](https://huggingface.co/models?author=wolfL&sort=created).

## Industry projects

### [Greencycl](https://github.com/wolflenssens-tech/Greencycl_robohouse)

A UR5e robot arm that picks up bluewrap, the polypropylene wrapping used in hospitals. Greencycl recycles it and loads its machine by hand. This proof of concept was built during an internship at RoboHouse.

<p align="center">
  <a href="https://github.com/wolflenssens-tech/Greencycl_robohouse"><img src="assets/greencycl-robot.jpg" alt="A UR5e robot arm grasps a green sheet of bluewrap from the floor, next to a table with two crates" width="100%"></a>
  <br>
  <sub>The test setup at RoboHouse.</sub>
</p>

A YOLO model looks for a fold the gripper can hold. It was trained on 143 photos, labelled by hand. The model draws a rotated box around the fold. The centre of the box and the depth camera give the position. The angle of the box tells the gripper how to turn.

<img src="assets/greencycl-process.jpg" alt="Four steps: a RealSense camera looks, YOLO detects a fold, the software finds position, height and angle, and a UR5e picks up the bluewrap" width="100%">

In its best minute, the robot picked up 8 bluewraps on its own.
