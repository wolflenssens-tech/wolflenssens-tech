<img src="assets/banner.svg" alt="Wolf Lenssens, robots that learn from demonstrations, founder of Project Echo" width="100%">

<p align="center">
  <a href="https://huggingface.co/models?author=wolfL&sort=created"><img src="https://img.shields.io/badge/My_newest_models-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="My newest models on Hugging Face"></a>
  <a href="https://huggingface.co/datasets?author=wolfL&sort=created"><img src="https://img.shields.io/badge/My_datasets-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="My datasets on Hugging Face"></a>
  <a href="https://github.com/wolflenssens-tech/Bimanual-imitation-Learning"><img src="https://img.shields.io/badge/Bimanual_imitation_learning-ff5a4f?style=for-the-badge&logo=github&logoColor=white" alt="Bimanual imitation learning on GitHub"></a>
  <a href="https://github.com/wolflenssens-tech/smolvla-RL"><img src="https://img.shields.io/badge/SmolVLA_+_RLT-3fb950?style=for-the-badge&logo=github&logoColor=white" alt="SmolVLA + RLT on GitHub"></a>
</p>

I teach robot arms to do tasks with imitation learning and reinforcement learning. I also build the computer vision that tells a robot where to grasp.

## Open source projects

### [Bimanual imitation learning](https://github.com/wolflenssens-tech/Bimanual-imitation-Learning)

A tutorial for teaching two SO-101 arms to stack blocks together, with three cameras and [LeRobot](https://github.com/huggingface/lerobot). It goes from teleoperation, recording and training to running the policy on the robot.

<p align="center">
  <a href="https://github.com/wolflenssens-tech/Bimanual-imitation-Learning"><img src="assets/stacking.gif" alt="Two robot arms stack one block on another, seen from the left wrist, top and right wrist cameras" width="100%"></a>
  <br>
  <sub>One of my demonstrations at double speed: left wrist, top and right wrist camera.</sub>
</p>

The policy (ACT, SmolVLA or pi0.5) runs on a GPU server. A laptop sends it the images and joint positions and gets the next joint targets back.

Demonstrations alone only get you so far, so the advanced part is about learning on the robot itself. It has two reinforcement learning methods that I built for a bimanual setup:

| Method | How it learns | What I built for two arms |
|---|---|---|
| [HIL-SERL](https://github.com/wolflenssens-tech/Bimanual-imitation-Learning/blob/main/docs/07-hil-serl.md) | A new policy learns by trying on the real robot. A reward classifier looks at the three cameras and decides if the blocks are stacked. I take over with the leader arms when it goes wrong | LeRobot only supports this for one arm. I wrote a version that controls all 12 joints and lets you take over with both leader arms |
| [RLT](https://github.com/wolflenssens-tech/Bimanual-imitation-Learning/blob/main/docs/08-rlt.md) | A trained SmolVLA stays frozen. A small network on top learns small changes to its movements from a success or fail after every run | My own implementation of the RL Token paper, with corrections from both leader arms. More about it below |

HIL-SERL passes its tests with fake hardware, but I have not finished a training run on the robot yet. RLT already runs on the robot.

There is also a guide for [DAgger](https://github.com/wolflenssens-tech/Bimanual-imitation-Learning/blob/main/docs/06-dagger.md). The policy drives, I correct it when it is about to fail and then I train again with those corrections.

### [SmolVLA + RLT](https://github.com/wolflenssens-tech/smolvla-RL)

Reinforcement learning on top of a trained SmolVLA. The robot learns from every run it does. I built it for two arms from the paper [RL Token](https://arxiv.org/abs/2604.23073).

<a href="https://github.com/wolflenssens-tech/smolvla-RL"><img src="assets/rlt-how-it-works.svg" alt="SmolVLA turns camera images and joint positions into an RL token and an action chunk. The RL head combines both and changes the chunk by up to 5 degrees per joint before the robot runs it" width="100%"></a>

SmolVLA is frozen. It looks at the cameras and predicts an action chunk: the joint targets for the next 10 steps. What it sees is also packed into one vector, the RL token. A small network, the RL head, uses both and changes each joint target by at most 5 degrees.

After every run I press success or fail. That is the reward. The head trains on it while I put the blocks back.

It runs on my robot, but I have not measured yet if it beats plain SmolVLA.

### Models

My trained models and datasets are on Hugging Face. [See the newest models](https://huggingface.co/models?author=wolfL&sort=created).

## Industry projects

### [Greencycl](https://github.com/wolflenssens-tech/Greencycl_robohouse)

A UR5e robot arm that picks up bluewrap, the polypropylene wrapping used in hospitals. Greencycl recycles it and loads its machine by hand. I built this proof of concept during my internship at RoboHouse.

<p align="center">
  <a href="https://github.com/wolflenssens-tech/Greencycl_robohouse"><img src="assets/greencycl-robot.jpg" alt="A UR5e robot arm grasps a green sheet of bluewrap from the floor, next to a table with two crates" width="100%"></a>
  <br>
  <sub>The test setup at RoboHouse.</sub>
</p>

A YOLO model looks for a fold the gripper can hold. I trained it on 143 photos that I labelled myself. It draws a rotated box around the fold. The centre of the box and the depth camera give the position. The angle of the box tells the gripper how to turn.

<img src="assets/greencycl-steps.jpg" alt="Four steps: a RealSense camera looks, YOLO detects a fold, the software finds position, height and angle, and a UR5e picks up the bluewrap" width="100%">

In its best minute, the robot picked up 8 bluewraps on its own.
