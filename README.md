# Introduction

<img width="800" height="450" alt="const-vs-squared" src="https://github.com/user-attachments/assets/7da237a7-8008-496b-ac68-272762fb36e4" />

The TetrisDQL project is a Tetris game with a modified scoring system,
together with an AI agent trained to play it using Deep Q-Learning (DQL).

The project has two main goals:

- implement a playable Tetris game with a modified scoring system
- train an agent that learns to play the game on its own using Deep Q-Learning

The main difference from classic Tetris lies in the scoring mechanism.
In this version, every cell of a falling piece has a random value from 1 to 9.
When a row is cleared, the player receives a reward equal to
the **square of the sum** of the values in that row.

This changes the strategy of the game. Instead of clearing rows as fast as possible,
it may be better to keep building and wait for high-value blocks,
so that a single cleared row is worth much more points.

To check whether the agent actually learns this strategy, two scoring modes are available:

- `SQUARE_OF_SUM` - the modified scoring described above
- `CONSTANT` - classic scoring, where every cleared row is worth 1 point

An agent is trained separately for each mode, and both agents can be watched side by side.

# Project structure

```
TetrisDQL/
├── requirements.txt
├── train_both.sh                       # Trains both agents in parallel
└── src/
    ├── main.py                         # Entry point: playable game with GUI
    ├── game/
    │   ├── logic/                      # Game logic: grid, pieces, collisions, scoring
    │   ├── gui/                        # Graphical interface (pygame)
    │   └── console_ui/                 # Console interface
    └── agent/
        ├── agent.py                    # Q-network, replay buffer and DQL agent
        ├── tetris_env.py               # Environment: valid placements, board features, rewards
        ├── train.py                    # Training loop
        ├── train_sum_of_square.py      # Trains the agent with SQUARE_OF_SUM scoring
        ├── train_constant.py           # Trains the agent with CONSTANT scoring
        ├── play.py                     # Watch a trained agent play
        ├── play_compare.py             # Watch both agents play side by side
        └── *.pth                       # Trained models
```

# User guide

### Installation

To run the project, the user needs Python 3.10 or newer.
The dependencies can be installed with the following commands:

```bash
git clone https://github.com/CenturionTheMan/TetrisDQL.git
cd TetrisDQL
pip install -r requirements.txt
```

### Playing the game

The game can be launched with:

```bash
python src/main.py
```

The game is controlled with the following keys:

- `←` / `→` - move the piece left / right
- `↑` - rotate the piece
- `↓` - move the piece down faster

### Watching the agent

To watch a trained agent play, the user runs:

```bash
python src/agent/play.py
```

To compare both agents, the user runs the following command. It opens a window with two games side by side:
the agent trained with `SQUARE_OF_SUM` scoring on the left and the agent trained with `CONSTANT` scoring on the right.
Both games are scored with the modified scoring, so the results can be compared directly.

```bash
python src/agent/play_compare.py
```

### Training the agent

Both agents can be trained at the same time with:

```bash
./train_both.sh
```

or separately with:

```bash
python src/agent/train_sum_of_square.py
python src/agent/train_constant.py
```

Training uses a GPU automatically if one is available.
The training parameters (number of episodes, piece limit per game, learning frequency)
are defined at the top of `src/agent/train.py`.

# How the agent works

Instead of choosing single key presses, the agent chooses where the current piece should land.
For every piece, the environment generates all possible placements (every rotation and column)
and simulates the board after each of them.

Every resulting board is described by a set of features, such as:

- column heights
- number of holes
- bumpiness of the surface
- number of cleared lines
- values of blocks in columns and rows

A neural network (two hidden layers, 128 and 64 neurons) estimates how good each resulting board is,
and the agent picks the placement with the highest value.
During training, the agent explores random moves at first (ε-greedy strategy),
learns from past experience stored in a replay buffer
and uses a separate target network to keep training stable.

# License

The project is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
