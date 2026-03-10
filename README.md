# Drawer Force Optimization with Gaussian Processes

A physics-based simulation and optimization project for **drawer pulling under wall contact and friction**, using:

- **2D rigid-body dynamics**
- **contact and friction modeling**
- **Gaussian Process (GP) force parameterization**
- **Bayesian optimization** for discovering efficient pulling strategies

The project models a drawer moving in a constrained environment and optimizes a **time-varying pulling force** to achieve goals such as:

- **minimum energy consumption**
- **minimum completion time**
- **minimum frictional waste**
- **energy-time trade-off**

---

## Overview

This repository contains two main modules:

- `Dynamics.py`  
  Implements the drawer dynamics simulation with wall contact, friction, static friction checks, and time integration.

- `gaussian_process_force_optimizer.py`  
  Builds smooth force profiles with Gaussian Processes and optimizes them using Bayesian optimization.

The core idea is:

1. Represent the pulling force with a small number of **control points**
2. Use **Gaussian Process regression** to interpolate these points into a smooth force curve over time
3. Run the drawer dynamics simulation
4. Evaluate the strategy using an objective function
5. Use **Bayesian optimization** to propose better control points

---

## Features

### Physics simulation
- 2D drawer dynamics with 3 DOF:
  - translation in `x`
  - translation in `y`
  - rotation about `z`
- Corner-based wall contact detection
- Penalty-style normal contact force
- Friction force at contacts
- Static friction check
- Numerical integration with `scipy.integrate.solve_ivp`
- `Radau` solver for stiff dynamics

### Optimization
- Gaussian Process force modeling for `Fx(t)` and `Fy(t)`
- Smooth force generation from sparse control points
- Bayesian optimization with `skopt.gp_minimize`
- Objective functions for:
  - energy consumption
  - completion time
  - friction waste ratio
- Multi-objective optimization
- Kernel comparison
- Adaptive control point selection
- Parallel optimization
- Performance benchmarking

### Acceleration
- Critical low-level routines accelerated with **Numba**
- Faster contact, penetration, friction, and energy-related calculations

### Visualization
- Optimized force curves
- Convergence plots
- Trajectory and state comparisons
- GP uncertainty visualization
- Benchmark comparison charts
- Enhanced optimization report figures

### Result management
- Save optimization results to:
  - JSON
  - Pickle
- Load previous optimization runs

---

## Repository Structure

```text
.
├── Dynamics.py
├── gaussian_process_force_optimizer.py
└── gp_optimization_results/   # created automatically after saving results
