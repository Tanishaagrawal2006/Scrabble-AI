# Scrabble AI | Python Game & Search Optimization

A Python-based implementation of the classic Scrabble board game, featuring an AI opponent that uses heuristic evaluation and search optimization techniques to make strategic moves.

## Overview

This project implements a two-player Scrabble game with an AI player designed to make decisions beyond simply maximizing immediate word scores.

The AI evaluates possible moves using a weighted evaluation function consisting of six features:

- Immediate move score
- Rack leave value
- Vowel balance
- Triple-word squares opened
- Double-word squares opened
- Remaining tiles in the bag

The evaluation weights are optimized using four search algorithms and tested against a greedy baseline player.

## My Contributions

My primary focus was the implementation of the core Scrabble game mechanics, including:

- **Game Board:** Implemented the Scrabble board and its layout.
- **Tile Bag:** Developed tile distribution and bag management.
- **Rack Management:** Implemented player rack functionality and tile handling.
- **Game Rules:** Handled the core rules and mechanics governing gameplay.
- **Scoring System:** Implemented word validation scoring and board-based score calculations.

These components form the foundation of the game and support the AI's move generation and decision-making process.

## AI & Optimization Techniques

The project incorporates four search techniques to optimize the weights of the AI's evaluation function:

| Algorithm | Description |
|---|---|
| Hill Climbing | Iteratively improves the current solution using neighbouring solutions. |
| Tabu Search | Uses a tabu list to avoid revisiting recently explored solutions. |
| Simulated Annealing | Occasionally accepts worse solutions to explore a wider search space. |
| Genetic Algorithm | Evolves a population of candidate solutions using selection, crossover and mutation. |

## Experimental Results

The four optimization techniques were evaluated under a controlled budget of 60 fitness evaluations per run.

Each optimized AI was tested against a greedy baseline player across 50 unseen games, with results averaged over two random seeds.

| Algorithm | Win Rate | Average Score Margin |
|---|---:|---:|
| Hill Climbing | 51% | +1.20 |
| Tabu Search | 54% | +8.53 |
| Simulated Annealing | 53% | +7.61 |
| Genetic Algorithm | 39% | -40.82 |

### Key Observations

- Tabu Search achieved the highest average test win rate.
- Simulated Annealing also outperformed the greedy baseline.
- Hill Climbing produced results close to an even performance.
- The Genetic Algorithm struggled with generalization, suggesting overfitting to training games.
- Starting from greedy weights significantly improved the performance of the local search techniques.

## Tech Stack

Python · Pytest · Matplotlib · Trie Data Structure · Search & Optimization Algorithms

## Project Structure

- `scrabble/` – Core game logic, board, tiles, rules and scoring
- `optimise/` – Four search algorithms and fitness evaluation
- `experiments/` – Experiment execution and visualizations
- `data/` – ENABLE word list
- `tests/` – Unit tests

## Getting Started

**Requirements:** Python 3.10+

```bash
git clone <repository-url>
cd scrabble-main

python -m venv .venv
.venv\Scripts\activate

pip install -r requirements.txt
python main.py
```

**Run experiments:**

```bash
python -m experiments.run_all --seeds 2 --budget 60
python -m experiments.plots
```

**Run tests:**

```bash
python -m pytest
```