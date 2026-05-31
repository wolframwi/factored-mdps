# An MILP-Based Solution Scheme for Factored Markov Decision Processes

This repository provides the implementation and experimental results for the paper:

> **An MILP-Based Solution Scheme for Factored Markov Decision Processes**

---

## 📦 Repository Structure

The repository contains code and supplementary materials for two groups of experiments presented in the paper:

```
.
├── Factored MDPs/
├── Factored Multi-Armed Bandit/
├── supplement.pdf
└── README.md
```

### 1. `Factored MDPs/`

This folder contains the implementation of our MILP-based solution scheme evaluated on **five different network topologies**, including:

* Bidirectional Ring
* Star
* Ring and Star
* Ring of Rings
* 3 Legs

These experiments correspond to the main results on factored MDPs in the paper.

---

### 2. `Factored Multi-Armed Bandit/`

This folder includes experiments on **factored multi-armed bandit problems**, used to further validate the effectiveness of our method in a simplified yet representative setting.

---

### 3. `supplement.pdf`

This document provides:

* Detailed **experimental settings**
* Inexact Cutting Plane Scheme
* Additional **results not included in the main paper**

---

## ⚙️ Requirements

Typical dependencies include:

* C++ (for MILP model construction and execution)
* MILP solver (e.g., **Gurobi**, or other compatible solvers)

Please ensure the solver is properly installed and licensed.

---

## 🚀 How to Run

### Factored MDP Experiments

```bash
cd "Factored MDPs"
# compile (example)
g++ main.cpp -o run

# run
./run
```

You may need to modify parameters such as:

* `type` (topology type)
* `number_of_computers`
* `scope` (scope of basis functions)

---

## 📊 Output

The experiments generate:

* Objective values (e.g., total reward / cost)
* Optimality gaps
* Runtime statistics
