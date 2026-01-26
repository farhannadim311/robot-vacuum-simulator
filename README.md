# Robot Vacuum Simulator 🤖🧹

A Monte Carlo simulation that models robot vacuum cleaners cleaning rooms of various configurations. Built as part of MIT 6.100B (Introduction to Computational Thinking and Data Science).

## Overview

This project simulates autonomous robot vacuums navigating and cleaning rooms, analyzing how different variables affect cleaning efficiency:

- **Room types**: Empty rooms vs furnished rooms with obstacles
- **Robot types**: StandardRobot (100% reliable) vs FaultyRobot (probabilistic failures)
- **Room dimensions**: Various aspect ratios with equal area
- **Number of robots**: Parallel cleaning with multiple robots

## Key Findings

- StandardRobot consistently outperforms FaultyRobot by ~15% across all configurations
- Room shape affects cleaning time even when total area is constant
- Narrow rooms require more steps due to increased wall collisions

## Project Structure
```
├── ps3.py                 # Main implementation (Room, Robot classes, simulation)
├── ps3_tests_f16.py       # Unit tests
├── ps3_visualize.py       # Visualization tools
└── MIT6_0002F16_ProblemSet3.pdf  # Problem set specification
```

## Classes Implemented

- `RectangularRoom` - Abstract base class for room representation
- `EmptyRoom` - Room without obstacles
- `FurnishedRoom` - Room with furniture obstacles
- `Robot` - Abstract base class for robot behavior
- `StandardRobot` - Reliable cleaning robot
- `FaultyRobot` - Robot with random movement failures

## Usage
```python
from ps3 import EmptyRoom, StandardRobot, run_simulation

# Run simulation: 3 robots, speed 1.0, capacity 1, 10x10 room, 90% coverage, 100 trials
avg_steps = run_simulation(3, 1.0, 1, 10, 10, 1, 0.9, 100, StandardRobot)
print(f"Average steps to clean: {avg_steps}")
```

## Technologies

- Python 3
- Object-Oriented Programming
- Monte Carlo Simulation
- Matplotlib (visualization)
