<img src="assets/banner.svg" alt="Wolf Lenssens, robots that learn from demonstrations, founder of Project Echo" width="100%">

<p align="center">
  <a href="https://huggingface.co/models?author=wolfL&sort=created"><img src="https://img.shields.io/badge/My_newest_models-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="My newest models on Hugging Face"></a>
  <a href="https://huggingface.co/datasets?author=wolfL&sort=created"><img src="https://img.shields.io/badge/My_datasets-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="My datasets on Hugging Face"></a>
  <a href="https://github.com/wolflenssens-tech/Bi-manual-RL"><img src="https://img.shields.io/badge/Bi--manual_RL-ff5a4f?style=for-the-badge&logo=github&logoColor=white" alt="Bi-manual RL on GitHub"></a>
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

I publish new models all the time. [See the newest ones on Hugging Face](https://huggingface.co/models?author=wolfL&sort=created).

## For companies

### [Greencycl](https://github.com/wolflenssens-tech/Greencycl_robohouse)

A robot arm that automates loading at Greencycl. I made it during my internship at RoboHouse. The camera finds an object and works out how to grasp it. The robot then picks it up and drops it.

<a href="https://github.com/wolflenssens-tech/Greencycl_robohouse"><img src="assets/greencycl-process.svg" alt="Four steps: a RealSense camera looks, YOLO detects the objects, the software finds position, height and angle, and a UR5e picks the object" width="100%"></a>
