\# Super Mario Bros Reinforcement Learning (PPO) 



An autonomous agent trained to play \*Super Mario Bros\* (NES) using Proximal Policy Optimization (PPO).



\*\*Current Status:\*\* Speedrunner (Trained for 2 Million Steps).





\## The Architecture



Unlike standard tutorials that rely on deprecated libraries, this project implements a \*\*modernized pipeline\*\*:

\- \*\*Algorithm:\*\* PPO (Proximal Policy Optimization) via Stable-Baselines3.

\- \*\*Environment:\*\* Custom `gymnasium` adapter bridging the legacy `nes-py` emulator with modern AI standards.

\- \*\*Hardware Acceleration:\*\* CUDA-optimized training pipeline running on an \*\*NVIDIA RTX 4070 Super\*\*.





\## How to Run



1\. Install dependencies:

```bash

pip install -r requirements.txt

