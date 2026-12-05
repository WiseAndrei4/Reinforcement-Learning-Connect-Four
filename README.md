# Connect Four with Reinforcement Learning

A Reinforcement Learning approach to the classic game, Connect Four.

## 🤖 Agents

The code has three agents:

- **MinMax**
- **Q-Table**
- **Feature Q-Learning**

> You can benchmark after you train each.

## 🏋️ Training

Two training routines are available:

- **Sequential**
- **Multithreaded**

### Changing Agents

To change between agents to be trained (Q-Table and Feature-based), either:

- comment the lines containing one and uncomment the others in `TrainMultiprocess.py`, or
- write new ones in `TrainAgent.py` for the Q-Table agent
