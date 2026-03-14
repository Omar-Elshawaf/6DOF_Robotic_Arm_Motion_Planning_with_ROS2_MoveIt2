# 6DOF_Robotic_Arm_Motion_Planning_with_ROS2_MoveIt2
A ROS2-based simulation and control framework for a 6-DOF robotic arm featuring URDF modeling, MoveIt2 motion planning, and Gazebo/RViz visualization.


This repository demonstrates a complete robotics workflow starting from robot modeling and simulation setup, then extending to trajectory planning and execution, and finally to scripted joint-space control with end-effector pose feedback.

## Project Summary

This project implements a full simulation and control pipeline for a 6-degree-of-freedom robotic manipulator in the ROS 2 ecosystem.

The system includes:

- Robot modeling using URDF
- Gazebo-ready simulation configuration
- ROS 2 controllers configuration
- MoveIt2 integration for trajectory planning
- RViz and Gazebo visualization
- Python-based motion execution
- End-effector pose reporting after motion completion
- Gripper open and close control

The repository is structured to reflect a practical robotics software workflow where robot description, planning, simulation, and control are developed as an integrated stack.

## Objectives

The main engineering goals of this project are:

1. Build a complete 6-DOF manipulator model in URDF.
2. Prepare the robot description for stable simulation in Gazebo.
3. Configure ROS 2 controllers for arm actuation.
4. Generate and customize a MoveIt2 configuration package.
5. Execute motion planning for predefined and custom joint targets.
6. Control the robotic arm programmatically through Python.
7. Report the end-effector pose after trajectory execution.

These objectives reflect the full progression of the system from robot description to motion execution in simulation. The uploaded project description defines the workflow in three stages: robot modeling in URDF, trajectory planning with MoveIt2, and Python-based programmatic manipulation with pose feedback. 
## Technical Scope

### 1. Robot Modeling

The robotic arm is modeled as a 6-DOF manipulator using URDF in ROS 2. The modeling stage defines the manipulator structure through links, joints, and visual properties, and prepares the robot description for deployment in simulation. 

Key tasks in this stage include:

- Designing the 6-DOF manipulator structure
- Defining links and joints in URDF
- Assigning joint naming and kinematic structure
- Preparing the model for Gazebo compatibility

### 2. Simulation Preparation

To support simulation, the robot description is adapted with the parameters required for Gazebo-based execution. This includes joint constraints and simulation-related configuration, along with the controller definitions needed for runtime control. 
This stage includes:

- Joint limits
- Joint dynamics and simulation parameters
- ROS 2 controller configuration in YAML
- Launch files to spawn the robot in Gazebo

### 3. Motion Planning with MoveIt2

The system integrates MoveIt2 to generate and execute motion trajectories for the manipulator. The project includes creating a MoveIt2 configuration package, testing the generated configuration, and customizing launch files and settings to ensure compatibility with the robot model and the simulation environment. 
This stage includes:

- MoveIt Setup Assistant workflow
- MoveIt2 configuration package generation
- Launch integration with RViz and Gazebo
- Trajectory planning to target joint configurations
- Visualization of planned motion

### 4. Python-Based Motion Execution

The final stage extends the system from interactive planning to programmatic execution by using Python nodes in ROS 2 with MoveIt2. The arm is commanded through predefined joint configurations and custom joint-angle targets, and the end-effector pose is printed after execution. :contentReference[oaicite:8]{index=8}

This stage includes:

- Python control node for arm motion
- Predefined pose execution
- Custom joint target generation
- Gripper open and close commands
- End-effector pose feedback after motion completion

## System Architecture

The software stack follows this flow:

1. The robot is described in URDF.
2. The description is configured for Gazebo simulation.
3. ROS 2 controllers provide actuation interfaces.
4. MoveIt2 plans motion trajectories.
5. Python nodes send motion commands.
6. RViz and Gazebo visualize execution.
7. The final end-effector pose is reported after execution.

This architecture reflects a practical robotics pipeline where description, planning, control, and visualization are integrated into one workspace.

## Core Features

### Robot Description and Simulation
- 6-DOF manipulator defined in URDF
- Gazebo-compatible robot model
- Controller configuration for simulated actuation
- Launch-based robot spawning and simulation startup

### Motion Planning
- MoveIt2 configuration package generation
- Planning to predefined joint configurations
- Joint-space target execution in RViz and Gazebo
- Visualization of robot motion during execution

### Programmatic Control
- Python-based motion control node
- Execution of predefined and custom arm poses
- Gripper open and close states
- Post-execution end-effector pose output

All of these features are directly aligned with the project requirements defined across the provided project and milestone descriptions. 
