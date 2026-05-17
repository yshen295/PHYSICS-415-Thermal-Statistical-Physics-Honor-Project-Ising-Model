# PHYS 415 Honor Project: A Brief Introduction to the Ising Model

This repository contains my PHYS 415 Honor Project on the Ising model, a central model in statistical mechanics for understanding phase transitions, spontaneous symmetry breaking, and critical phenomena.

The project focuses on how simple local interactions between neighboring spins can produce macroscopic order. Starting from the physical picture of ferromagnetism, the paper develops the Ising model through several levels of approximation and exact analysis.

## Project Overview

The paper begins with the one-dimensional Ising chain and introduces the transfer-matrix method. This example shows how the partition function can be rewritten as an eigenvalue problem and explains why the one-dimensional model does not have a finite-temperature phase transition.

The project then studies the two-dimensional Ising model using the Bragg-Williams mean-field approximation. This section explains how mean-field theory captures the basic idea of spontaneous magnetization and symmetry breaking, while also showing why it cannot fully describe the exact critical behavior of the square-lattice Ising model.

The final part introduces the Kramers-Wannier transfer-matrix method in two dimensions. The method rewrites the square lattice problem using a screw construction, where partial partition sums are organized into a transfer matrix. This provides a more exact route toward understanding the two-dimensional model and connects naturally to the Kramers-Wannier duality transformation. The project also briefly discusses Onsager’s exact solution and its role in determining the critical behavior of the zero-field two-dimensional Ising model.

## Topics Covered

- Ising model and ferromagnetism
- Energy-entropy competition
- One-dimensional transfer matrix method
- Absence of finite-temperature phase transition in one dimension
- Bragg-Williams mean-field theory
- Spontaneous magnetization and symmetry breaking
- Critical behavior near the transition temperature
- Kramers-Wannier transfer-matrix construction
- High-temperature and low-temperature duality
- Onsager’s exact solution of the two-dimensional Ising model

## Figure

The plot below illustrates the Bragg-Williams mean-field self-consistency equation at different temperature regimes. Intersections between the identity line and the mean-field curve represent possible equilibrium magnetization values.

![Mean-field critical behavior of the Ising model](ising_plot.png)

## Repository Structure

```text
.
├── main.tex            # Main LaTeX source for the honor project
├── proposal.tex        # Original project proposal
├── references.bib      # Bibliography file
├── ising_plot.png      # Mean-field critical behavior plot
└── README.md           # Project description
