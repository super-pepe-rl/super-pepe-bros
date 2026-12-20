<div align="center">

<!-- Title -->
<img src="assets/super-pepe-bros-logo.svg" alt="Super Pepe Bros. RL" width="900">

<!-- Subtitle -->
_An experimental 2D platformer for reinforcement learning research_

[![Python](https://img.shields.io/badge/Python-Python%203-3776AB?labelColor=181825&style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Gymnasium](https://img.shields.io/badge/RL-Gymnasium-a6e3a1?labelColor=181825&style=for-the-badge)](https://gymnasium.farama.org/)
[![PyTorch](https://img.shields.io/badge/DQN-PyTorch-EE4C2C?labelColor=181825&style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Pygame](https://img.shields.io/badge/2D-Pygame-f9e2af?labelColor=181825&style=for-the-badge)](https://www.pygame.org/)
![Status](https://img.shields.io/badge/Status-In%20development-89b4fa?labelColor=181825&style=for-the-badge)
[![License](https://img.shields.io/badge/License-GPL--3.0-cba6f7?labelColor=181825&style=for-the-badge)](./LICENSE)

[Leer este README en español](./docs/es/README.md)

</div>

## About this project

**Super Pepe Bros. RL** is an original side-scrolling 2D platformer and an experimental environment for studying reinforcement learning. A frog adventurer must move, jump, overcome obstacles and reach the goal of each level. The game is intended to provide a controlled setting for investigating how agents learn under different observation representations, reward signals and environmental conditions.

The project originated as an individual academic project for the Artificial Intelligence: Machine Learning course (INFO-02020) at Universidad Católica Andrés Bello (UCAB). Its broader purpose is to provide an extensible, reproducible platform for reinforcement learning experimentation.

> **Development status:** this repository is at the foundation stage. The architecture, gameplay, algorithms and experiments described below are planned; trained policies and empirical results are not yet available.

## Research objectives

- Design a custom game environment with fixed jump and horizontal speed magnitudes, gravity, collision detection and original levels.
- Separate the complete simulation state from the agent's local observations; objects outside its perception range must not be exposed to the policy.
- Compare tabular Q-Learning and Deep Q-Learning under controlled conditions.
- Assess learning stability, sample efficiency, computational cost and generalization to a held-out level.
- Make experiments reproducible through explicit configurations, random seeds, independent evaluations and model checkpoints.

## Reinforcement learning settings

| Setting | Observation representation | Learning method |
|---|---|---|
| **1 — Discrete** | Selected local distances, geometry and motion features mapped to finite bins; discrete state indicators | Tabular Q-Learning |
| **2 — Continuous** | Numerical local observations without discretizing continuous features, with binary indicators where appropriate | Deep Q-Learning (DQN), using a dense neural network |

Both settings are intended to share the same simulation, discrete action space and baseline reward function. Actions include horizontal movement, jumping and their combinations. A continuous observation space does not require continuous actions.

The initial scope is two or three training levels and a separate level reserved for generalization assessment. The agent will observe only a bounded area around itself rather than the entire level. Once the core experiments are complete, alternative perception geometries and reward configurations may be studied independently.

## Game modes

| Mode | Purpose | Priority |
|---|---|---|
| **AI player** | Observe an untrained baseline and trained Q-Learning and DQN policies | Core |
| **Local player** | Play with keyboard controls and verify game mechanics | Extension |
| **Human vs. AI** | Race an agent in independent instances of the same level | Extension |

The academic priority is the AI player and its experimental evaluation. Additional modes must not compromise the learning objectives or reproducibility.

## Architecture

```text
                       Human / AI controllers
                               |
                        Game engine
                 Physics · collisions · levels
                         /              \
                Rendering             Gymnasium
                  Pygame                  |
                                  Local perception
                                    /          \
                          Discrete states   Continuous observations
                                 |                   |
                             Q-Learning             DQN
                                    \              /
                                    Evaluation
```

The simulation is designed to be independent of rendering so that training can run headlessly on a CPU. Google Colab may provide additional compute for larger experiments. Rendering is intended for interactive gameplay and demonstrations.

## Technology stack (planned)

| Technology | Responsibility |
|---|---|
| Python | Game engine, environment and experiments |
| Pygame | Input, rendering and interactive gameplay |
| Gymnasium | Environment contract, observations and actions |
| NumPy | Numerical operations and tabular learning |
| PyTorch | DQN model and optimization |
| Jupyter / Google Colab | Reproducible experimental workflow and additional compute |
| GitHub Actions / pytest | Automated checks and testing |

## Repository structure (proposed)

```text
super-pepe-bros/
├── assets/                         # Original graphics and branding
│   ├── super-pepe-bros-logo.svg     # README banner (rendered wordmark)
│   └── super-pepe-bros-banner.txt   # Original ASCII-style text
├── src/                            # Game and learning implementation
│   ├── engine/                     # Simulation, physics and collisions
│   ├── environment/                # Gymnasium environment contract
│   ├── perception/                 # Local observations and discretization
│   ├── agents/                     # Baseline, Q-Learning and DQN policies
│   ├── gameplay/                   # Game modes and controllers
│   └── rendering/                  # Pygame graphics and input
├── levels/                         # Original training and held-out levels
├── configs/                        # Environment and experiment settings
├── experiments/                    # Training and evaluation entry points
├── notebooks/                      # Executed academic notebooks and analysis
├── tests/                          # Unit and integration tests
├── specs/                          # Specifications, plans and tasks
├── references/                     # Public research references and context
├── docs/                           # Technical and development documentation
│   └── es/                         # Spanish documentation
│       └── README.md
├── scripts/                        # Project utilities and validation scripts
├── .github/                        # Templates and automation
├── AGENTS.md                       # Development agent instructions (planned)
├── .gitignore
├── LICENSE
└── README.md
```

The initial documentation, branding assets in `assets/`, and Git configuration are present. The remaining planned directories and files will be added as their components are implemented.

## Experimental methodology

1. Validate the physics, collision rules, terminal conditions and observation contract.
2. Evaluate an untrained or random policy as a reference.
3. Perform pilot training and select hyperparameters using development evaluations.
4. Train the selected Q-Learning and DQN configurations, preserving seeds, configurations and checkpoints.
5. Evaluate frozen policies independently, including a level not used for training or hyperparameter selection.
6. Report returns, success rate per episode, progress, learning efficiency, stability and compute cost. Compare before-and-after demonstrations under consistent conditions.

Results will be reported only after experiments have been executed and verified; the project makes no claim of optimality at this stage.

## Getting started

The repository is public. Clone it with Git:

```bash
git clone https://github.com/super-pepe-rl/super-pepe-bros.git
cd super-pepe-bros
```

Installation, gameplay, training and evaluation commands will be documented once the corresponding entry points and dependencies are implemented and tested. No NVIDIA GPU is required for the planned CPU-first engine; actual training performance will be measured.

## Roadmap

- [ ] Establish repository conventions, specifications and test strategy.
- [ ] Implement and validate the game engine and original levels.
- [ ] Define partial perception and the two observation settings.
- [ ] Implement and evaluate Q-Learning and DQN.
- [ ] Measure generalization and document reproducible results.
- [ ] Integrate interactive modes and additional perception experiments where feasible.
- [ ] Prepare the executed notebook, source files and final demonstration.

## Development and contributions

The development process is intended to combine specification-driven development, automated tests, focused Git branches, pull requests, and traceable experimental configurations. Detailed contribution and reproducibility instructions will be added before accepting changes.

## Credits

Designed and developed by **Javier Otero** ([@badjavii](https://github.com/badjavii)).

Super Pepe Bros. RL is an independent, original project. It is not affiliated with Nintendo or any existing video game franchise; original code, levels and artwork are intended to avoid reproducing third-party game assets.

## License

The original software in this repository is released under the **GNU General Public License v3.0 only (GPL-3.0-only)**. See [LICENSE](./LICENSE) for the complete terms. Third-party libraries, assets and other separately licensed materials retain their respective licenses.
