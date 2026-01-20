# LSM American Option Pricer

## Context
This project was completed independently, alongside my Data Science engineering studies at EURECOM (a school within the IMT group).  
It is my second project in quantitative finance, and it took me about one month of work.

## What the code does (overview)
The notebook builds a small pricing pipeline around an American option (put), including:

- Simulation of underlying price paths using a standard diffusion model (e.g., Black–Scholes / GBM).
- Pricing via Least-Squares Monte Carlo (LSM / Longstaff–Schwartz) to handle early exercise (idea: estimate the continuation value through regression).
- A reference price using a binomial tree (CRR) to compare results and get an order of magnitude.
- Quick experiments: impact of the number of time steps and simulations, result tables, and a few plots to visualize convergence / relative error.

## Why this project
I built this project for several reasons:

- To understand American option pricing in a concrete way (the main challenge was clearly early exercise).
- To move from theory to something reproducible: simulate, estimate, compare, and analyze error.
- To build a stronger Python “quant” foundation than in my first project.

## Skills used
- Quantitative finance: risk-neutral measure, payoff, discounting, optimal exercise, intuition about continuation value.
- Probability / statistics: Monte Carlo, applied regression, time discretization, method comparison.
- Python & data: numpy, pandas, matplotlib, function structuring, basic result validation, reproducibility (random seed).

## Assumptions & limitations
Without going into details, the results rely on classic assumptions that simplify reality:

- The underlying follows a simple diffusion model (constant volatility and rates, no frictions, etc.).
- The LSM method depends on the choice of explanatory variables / regression basis and on parameter settings (which can affect stability and bias).
- Numerical errors exist (time discretization, Monte Carlo noise, variance), so results should be read as estimates.

## Sources (how I built the project)
The two main references I used to frame the theory and check the consistency of my reasoning throughout the project are:

- Steven E. Shreve, Stochastic Calculus for Finance I: Continuous-Time Models
- John C. Hull, Options, Futures, and Other Derivatives

These books served as a guideline to connect stochastic calculus concepts, pricing theory, and numerical implementation.
