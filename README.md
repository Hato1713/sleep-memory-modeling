# sleep-memory-modeling
RNN modeling of memory consolidation during sleep. The agent is trained in a model-free reinforcement learning task. NREM is simulated, and REM simulation is now under progress.

Classes:
ECHPCNC-The main model, containing sensory cortex, a EC module, and a recurrent HPC module. HPC module is restricted by Dale's law, and with bi-directional feedback from EC.

Maze-The class for generating maze and observation

A2CTrainer-The trainer. In the model, an Actor and a Critic module would predict action and value, respectively, when the Trainer would update the modules.


Environments: This model is built on python 3.10.16, on a HPC cluster with CUDA 13.0

AI declaration: AI assisted me in refining my code. However, the basic structure and all the improvements made on this model are based on my thoughts.

2026/12/11
