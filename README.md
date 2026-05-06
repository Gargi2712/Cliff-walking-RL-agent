# Reinforcement Learning: Cliff Walking (Q-Learning & SARSA)

This repository implements tabular reinforcement learning algorithms (Q-learning and SARSA) in the Cliff Walking environment from OpenAI Gym. The project focuses on comparing on-policy and off-policy learning strategies and analyzing agent behavior under different exploration settings.

---

## Overview

The Cliff Walking problem is a standard RL benchmark where an agent must navigate a grid from start to goal while avoiding a “cliff” region that incurs large negative rewards.

This project implements:
- Q-Learning (off-policy)
- SARSA (on-policy)
- Random baseline agent
- Evaluation framework for comparing performance

---

## Key Features

- Tabular Q-value learning using NumPy  
- Epsilon-greedy exploration strategy  
- Comparison of on-policy (SARSA) vs off-policy (Q-learning) learning  
- Episode-based training and reward tracking  
- Modular evaluation setup (`evaluator.py`)  

---

## Files

- `q_learning.py` – Q-learning implementation  
- `sarsa.py` – SARSA implementation  
- `random_agent.py` – baseline agent  
- `evaluator.py` – evaluation and comparison of agent performance  
- `requirements.txt` – dependencies  

---

## Results & Insights

- Q-learning converges to optimal but riskier policies (closer to cliff)  
- SARSA learns safer policies due to on-policy updates  
- Exploration (epsilon) significantly impacts convergence and stability  

These results highlight trade-offs between optimality and safety in sequential decision-making.

---

## Relevance

This project demonstrates:
- Understanding of reinforcement learning fundamentals  
- Ability to implement and compare learning algorithms  
- Experience with evaluation and analysis of agent behavior  

Such evaluation-driven analysis is relevant to broader AI safety work, particularly in understanding how learning systems behave under different training and exploration conditions.

---

## How to Run

```bash
pip install -r requirements.txt
python q_learning.py
python sarsa.py
