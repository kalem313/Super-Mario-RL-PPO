# Super Mario Bros Reinforcement Learning (PPO)

An autonomous agent trained to play **Super Mario Bros** (NES) using Proximal Policy Optimization (PPO).  
This project demonstrates a modern, GPU-accelerated reinforcement-learning pipeline capable of learning complex platformer behavior directly from raw pixel observations.

---

## The Architecture

Unlike outdated tutorials that rely on deprecated libraries, this project implements a **modernized and production-ready RL stack**:

- **Algorithm:** PPO (Proximal Policy Optimization) via Stable-Baselines3  
- **Environment:** Custom `gymnasium` wrapper bridging the legacy `nes-py` emulator to modern Gym APIs  
- **Training:** CUDA-accelerated pipeline running on an **NVIDIA RTX 4070 Super**  
- **Features:** Frame-stacking, reward shaping, normalization, custom wrappers, checkpoint saving, and deterministic evaluation  

---

## How to Run

### 1. Install dependencies
```bash
pip install -r requirements.txt
