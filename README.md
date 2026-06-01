# Unitree A1 Trot Gait in MuJoCo

![](demo.gif)

Classical model-based quadruped locomotion for the Unitree A1, built in MuJoCo.
combining gait state machines, quintic Cartesian swing/stance
trajectories, analytic inverse kinematics, Jacobian-based mapping, and torque
control with stance-force compensation.

- Simulates the Unitree A1 quadruped in MuJoCo.
- Runs a classical trot gait controller with stand, stance, and swing phases.
- Generates Cartesian foot trajectories using quintic polynomials.
- Converts foot targets to joint targets using analytic inverse kinematics.
- Applies torque control with gravity and stance-force compensation.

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

## Notes

- The `unitree_robotics_a1` folder contains the MuJoCo robot model and its
  original model documentation.
- This repository is model-based and does not include RL training yet.