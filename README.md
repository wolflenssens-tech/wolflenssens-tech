<img src="assets/banner.svg" alt="Wolf Lenssens, robots that learn from demonstrations, founder of Project Echo" width="100%">

<p align="center">
  <a href="https://huggingface.co/models?author=wolfL&sort=created"><img src="https://img.shields.io/badge/My_newest_models-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="My newest models on Hugging Face"></a>
  <a href="https://huggingface.co/datasets?author=wolfL&sort=created"><img src="https://img.shields.io/badge/My_datasets-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="My datasets on Hugging Face"></a>
  <a href="https://github.com/wolflenssens-tech/Bi-manual-RL"><img src="https://img.shields.io/badge/Bi--manual_RL-ff5a4f?style=for-the-badge&logo=github&logoColor=white" alt="Bi-manual RL on GitHub"></a>
  <a href="https://github.com/wolflenssens-tech/smolvla-RL"><img src="https://img.shields.io/badge/SmolVLA_+_RLT-3fb950?style=for-the-badge&logo=github&logoColor=white" alt="SmolVLA + RLT on GitHub"></a>
</p>

I work on imitation learning and reinforcement learning for robot manipulation, and on computer vision for grasping.

## Open source

### [Bi-manual RL](https://github.com/wolflenssens-tech/Bi-manual-RL)

Imitation learning on two SO-101 arms (12 joints, grippers included) with three RGB cameras at 30 fps. The task is stacking blocks with both arms. Built on [LeRobot](https://github.com/huggingface/lerobot) 0.7.0.

<p align="center">
  <a href="https://github.com/wolflenssens-tech/Bi-manual-RL"><img src="assets/stacking.gif" alt="Two robot arms stack one block on another, seen from the left wrist, top and right wrist cameras" width="100%"></a>
  <br>
  <sub>A teleoperated demonstration at double speed. Left wrist, top and right wrist camera.</sub>
</p>

The policy (ACT, SmolVLA or pi0.5) runs on a remote GPU server. A laptop streams images and joint positions to it over Zenoh through an SSH tunnel and gets chunks of joint targets back. When the policy fails, I take over with the leader arms and add the correction to the dataset (DAgger). The repository has the configs, scripts and guides, plus an experimental two-arm version of HIL-SERL.

<img src="assets/learning-loop.svg" alt="Record, filter, train, run and correct, then train again" width="100%">

### [SmolVLA + RLT](https://github.com/wolflenssens-tech/smolvla-RL)

Online RL on top of a frozen SmolVLA, based on the paper [RL Token](https://arxiv.org/abs/2604.23073).

<a href="https://github.com/wolflenssens-tech/smolvla-RL"><img src="assets/rlt-architecture.svg" alt="SmolVLA gets three RGB images and 12 joint positions. Its image tokens are encoded into one RL token, and it outputs an action chunk of 10 steps. The actor, an MLP trained with TD3, adds an edit of at most 5 degrees per joint" width="100%"></a>

A transformer encoder compresses SmolVLA's image tokens into one vector, the RL token. An actor takes that token, the joint positions and SmolVLA's action chunk, and outputs an edit of at most 5 degrees per joint. Two critics are trained with it (TD3).

The reward is sparse: 1 for a success and 0 for a fail, given by key press at the end of a run. The networks update between runs, while I reset the blocks. Corrections with the leader arms are used as targets for the edit.

Status: it runs on the robot. I have not yet measured its success rate against plain SmolVLA.

### Models

My trained policies and datasets are on Hugging Face. [Newest models first](https://huggingface.co/models?author=wolfL&sort=created).

## For companies

### [Greencycl](https://github.com/wolflenssens-tech/Greencycl_robohouse)

Vision-guided picking of bluewrap (polypropylene hospital wrap) with a UR5e and a Robotiq gripper. Greencycl recycles this material and loads its machine by hand. I built this proof of concept during my internship at RoboHouse.

<p align="center">
  <a href="https://github.com/wolflenssens-tech/Greencycl_robohouse"><img src="assets/greencycl-robot.jpg" alt="A UR5e robot arm grasps a green sheet of bluewrap from the floor, next to a table with two crates" width="100%"></a>
  <br>
  <sub>The test setup at RoboHouse.</sub>
</p>

A YOLO model with oriented bounding boxes detects graspable folds. I trained it on 143 images that I labelled myself. The box centre and the RealSense D455 depth give the grasp position, and the box angle sets the wrist rotation. An AprilTag calibration maps camera coordinates to the robot frame. The UR5e receives one target at a time over XML-RPC.

<img src="assets/greencycl-steps.jpg" alt="Four steps: a RealSense camera looks, YOLO detects a fold, the software finds position, height and angle, and a UR5e picks up the bluewrap" width="100%">

Peak result: 8 autonomous picks in one minute.
