# Unitree A1 Trot Gait in MuJoCo

![](Untitled%20design%281%29.gif)

Classical model-based quadruped locomotion for the Unitree A1, built in MuJoCo.
The project combines gait state machines, quintic Cartesian swing/stance
trajectories, analytic inverse kinematics, Jacobian-based mapping, and torque
control with stance-force compensation.

## Repository Name Suggestion

Recommended GitHub repository name:

`unitree-a1-trot-mujoco`

Other good options:

- `a1-trot-gait-mujoco`
- `unitree-a1-quadruped-control`
- `mujoco-a1-locomotion`

## Short Description for GitHub

MuJoCo-based Unitree A1 quadruped trot controller with finite-state gait
scheduling, Cartesian trajectory generation, analytic inverse kinematics,
Jacobian-based control, and torque-level stance compensation.

## What This Project Does

- Simulates the Unitree A1 quadruped in MuJoCo.
- Runs a classical trot gait controller with stand, stance, and swing phases.
- Generates Cartesian foot trajectories using quintic polynomials.
- Converts foot targets to joint targets using analytic inverse kinematics.
- Applies torque control with gravity and stance-force compensation.

## Project Structure

- `a1_trot/mj_a1_trot.py`: main simulation and control loop.
- `a1_trot/state_machine.py`: gait phase scheduling.
- `a1_trot/cartesian_traj.py`: swing and stance trajectory generation.
- `a1_trot/joint_traj.py`: Cartesian-to-joint mapping.
- `a1_trot/joint_control.py`: torque controller.
- `a1_trot/stance_force.py`: stance-force allocation.
- `unitree_robotics_a1/a1.xml`: MuJoCo robot model.
- `unitree_robotics_a1/scene.xml`: MuJoCo scene setup.

## Requirements

- Python 3.10+
- MuJoCo
- `mujoco`
- `numpy`
- `glfw`

## Run

From the project root:

```bash
python a1_trot/mj_a1_trot.py
```

If the simulator cannot find the XML files, run it from the `a1_trot/` folder
instead:

```bash
cd a1_trot
python mj_a1_trot.py
```

## Upload to GitHub

1. Create a new GitHub repository using the name above.
2. In this folder, initialize git:

```bash
git init
git add .
git commit -m "Initial commit"
```

3. Add your GitHub remote:

```bash
git branch -M main
git remote add origin https://github.com/yayabash/Unitree_a1_trot_mujoco.git
git push -u origin main
```

## Notes

- The `unitree_robotics_a1` folder contains the MuJoCo robot model and its
  original model documentation.
- This repository is model-based and does not include RL training yet.