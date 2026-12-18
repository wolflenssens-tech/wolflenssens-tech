# Wolf Lenssens

Founder of **Project Echo**. I build robots that learn from demonstrations, and the computer vision that lets them see.

This page is my software portfolio: open source robot learning, and projects I made for companies.

[Hugging Face: models and datasets](https://huggingface.co/wolfL)

## Open source

### [Bi-manual RL](https://github.com/wolflenssens-tech/Bi-manual-RL)

Two SO-101 robot arms that learn to stack blocks together. The robot runs on a laptop, while training and inference run on a
remote GPU server. The repository has the configs and step-by-step guides to build the same setup.

- **Full loop:** record, filter, train, run remotely, correct by hand, train again
- **Policies:** ACT, SmolVLA and pi0.5, plus experimental human-in-the-loop RL for two arms
- **Built with:** Python, PyTorch, LeRobot, Zenoh, Slurm

| On Hugging Face | |
|---|---|
| [bimanual_act_v3](https://huggingface.co/wolfL/bimanual_act_v3) | ACT policy |
| [bimanual_smolvla_v3](https://huggingface.co/wolfL/bimanual_smolvla_v3) | SmolVLA policy |
| [bimanual_reward_classifier](https://huggingface.co/wolfL/bimanual_reward_classifier) | Detects when the blocks are stacked |
| [bimanual_block_stacking_v5](https://huggingface.co/datasets/wolfL/bimanual_block_stacking_v5) | Demonstrations with two arms and three cameras |

## Projects for companies

### [Greencycl](https://github.com/wolflenssens-tech/Greencycl_robohouse)

Automated loading with a UR5e robot arm, made during my internship at RoboHouse. A depth camera and a YOLO model find each object,
work out its position and angle, and send the robot one target at a time.

**Built with:** Python, YOLO, OpenCV, Intel RealSense, Universal Robots

### RoboHouse SO-arms

Manuals and calibration for RoboHouse's single-arm and two-arm SO-101 setups, so that others can set them up and teleoperate them.
The repository is private.

**Built with:** LeRobot, SO-101

## Software stack

| Area | Tools |
|---|---|
| Robot learning | LeRobot, PyTorch, ACT, SmolVLA, pi0.5, DAgger, HIL-SERL |
| Computer vision | OpenCV, YOLO, Intel RealSense, AprilTags |
| Robots | SO-101, Universal Robots UR5e |
| Infrastructure | Hugging Face Hub, Slurm, Zenoh, gRPC, SSH |
