# Quadrotor Modeling and Modern Control

A MATLAB and Simulink coursework project that models a nonlinear quadrotor, linearizes it around hover, and designs controllers and state observers for reference tracking in simulation.

![Overview of the original Simulink model](docs/model-overview.png)

## What the project covers

| Area | Implementation |
| --- | --- |
| Dynamics | A 12-state nonlinear model with position, linear velocity, Euler angles, and body rates. The four inputs are total thrust and roll, pitch, and yaw torques. |
| Hover analysis | Symbolic Jacobian linearization, controllability and observability checks, and comparison of linear and nonlinear responses. |
| Control | Pole-placement state feedback, a linear quadratic regulator (LQR), static reference precompensation, and an augmented LQR with integral states for tracking position and yaw. |
| State estimation | Full-order and reduced-order observer designs. The archived model also contains a Kalman Filter block, disabled in the saved configuration. |
| Simulation cases | Reference inputs, measurement noise, actuator saturation, and parameter variation. The model contains alternative configurations for these experiments. |

## Open and run

1. Use MATLAB with **Simulink**, **Control System Toolbox**, and **Symbolic Math Toolbox**. Both files were saved in **R2022a**.
2. Set the MATLAB current folder to this repository. Open [modern_project.mlx](modern_project.mlx) in the Live Editor and run its sections in order to populate the workspace with the state-space matrices and controller and observer gains.
3. Open [Main.slx](Main.slx) from the same folder and run the saved model configuration. Inspect the scopes for the selected experiment. The saved stop time is 30 seconds.

The optional 3D visualization subsystem is disabled in the saved model. It references UAV Toolbox blocks and a Windows-specific scene path, so enabling it may require configuring the scene for your installation.

## Verification

An independent numerical reconstruction of the hover model yielded controllability and observability ranks of 12 for the position-and-yaw outputs. With the original weights for the nominal continuous-time LQR, the largest real part of the closed-loop poles was approximately −1.740 s⁻¹. These checks cover the linearized equations. A fresh run of the full Simulink model has yet to be verified.

## Credits

Team coursework for the Modern Control course, including work by Shayan Dehestani. The project report cites Okyere et al., *LQR Controller Design for Quad-Rotor Helicopters* (2019), among its design references.
