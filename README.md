# Monte Carlo Simulation and Convergence Analysis

## Overview

This project investigates Monte Carlo estimation, sampling variability
and convergence through the simulation of two fair six-sided dice.

The motivation arose from observing that repeated simulations produced
different estimates of the probability of rolling a sum of seven.

## Objectives

- Estimate the probability of rolling a sum of seven.
- Compare empirical results with the theoretical probability of 1/6.
- Investigate sampling variability across independent simulations.
- Visualise the convergence of the cumulative sample mean.

## Methodology

An initial simulation of 100,000 trials was conducted, followed by
10,000 independent simulations consisting of 1,000 trials each,
representing a total of 10 million additional dice rolls.

The sample mean, sample variance and sample standard deviation
were calculated manually using Python. The resulting sampling
distribution and cumulative sample mean were visualised using
Matplotlib.

## Results

The estimated probabilities exhibited an approximately bell-shaped
distribution centred around the theoretical probability of 16.67%.

The cumulative sample mean approached the theoretical probability
as the number of simulations increased, consistent with the law
of large numbers.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Jupyter Notebook

## How to Run

1. Clone or download this repository.
2. Install the required dependencies:

   `pip install -r requirements.txt`

3. Open the Jupyter Notebook.
4. Run all cells sequentially.
