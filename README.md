# Gradient Descent Visualization

A simple Python script that visualizes gradient descent on a 2D curve using NumPy and Matplotlib.

## What is Gradient Descent?

Gradient descent is an optimization algorithm used to find a minimum of a function by repeatedly moving in the direction opposite to the gradient (or slope). In each step, it updates the current value by a small amount so the function value decreases over time. This project demonstrates that process visually for a single-variable function.

## Installation

Install the required dependencies with pip:

```bash
pip install numpy matplotlib
```

## Usage

Run the script with:

```bash
python main.py
```

This will open a Matplotlib window and print the iteration values in the terminal.

## Example Output

Example terminal output from running the script:

```text
Iteration 1 : -1
Iteration 2 : -0.25
Iteration 3 : -0.1609375
Iteration 4 : -0.1170912691116333
Iteration 5 : -0.09095129049509185
...
Iteration 50 : -1.427247692705959e-05
Iteration 51 : -1.284519495495145e-05
```

![gradient-descent](https://github.com/iam-abbas/gradient-descent/blob/master/gd.gif)
