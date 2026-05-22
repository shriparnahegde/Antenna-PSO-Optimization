Overview

This repository contains the simulation source code and data for the paper "Performance Analysis and Optimization of Planar Antenna Arrays Under Element Failures Using Particle Swarm Optimization." When individual elements in a planar antenna array fail, the array inherently loses its symmetry. This degradation results in distorted radiation patterns, increased side lobe levels (SLL), and weakened null depths, which can cause severe interference in communication systems. This project implements a Particle Swarm Optimization (PSO) algorithm to dynamically recalculate and optimize the excitation weights (amplitudes and phases) of the remaining active elements. This approach effectively recovers the desired far-field radiation pattern, maintaining system efficiency and extending the lifecycle of the array without requiring immediate physical repairs.

Key Features

1.Failure Simulation Modeling: Accurately models various element failure scenarios (e.g., random distribution, clustered failures) within an M X N planar array grid.

2.PSO-Based Pattern Recovery: Utilizes Particle Swarm Optimization to re-optimize the active array weights, strictly minimizing the peak side lobe level (PSLL) while preserving main beam directivity.

3.Comparative Analytics: Evaluates the radiation efficiency and signal-to-noise ratio (SNR) of the post-optimization pattern against the pre-failure reference pattern.
