
# 2. Wiki: **Monte Carlo Model**

## 2.1 Overview
**Monte Carlo simulation** is a robust numerical approach that can handle complex path dependencies, exotic barriers, and multi-factor dynamics without requiring closed-form solutions. The essential idea is:
1. Simulate many (e.g., \(10^5\)) **trajectories** of the underlying under the risk-neutral measure.
2. Compute the payoff for each simulated path.
3. Discount and **average** to obtain the fair option price.

This approach can incorporate **stochastic volatility**, **local volatility**, or **jump processes** more flexibly than a pure Black–Scholes PDE.

---

## 2.2 Vanilla Options

### 2.2.1 Simple Monte Carlo for European Calls/Puts
A standard approach:
1. Draw \(Z \sim \mathcal{N}(0,1)\) increments for each time-step \(\Delta t\).
2. Update underlying:
   \[
     S_{t + \Delta t} = S_t \exp \Bigl( (r - q - \tfrac{1}{2}\sigma^2)\Delta t + \sigma \sqrt{\Delta t}\; Z \Bigr).
   \]
3. Repeat for many paths, then compute payoff \((S_T - K)^+\), discount, and average.

For a European payoff, one could do a single-step from \(0\) to \(T\), but for path-dependent or barrier options, smaller \(\Delta t\) is required.

---

## 2.3 Barrier Options

### 2.3.1 Path Dependence and Time-Stepping
Barrier options often require us to track whether the barrier is breached **during** \([0,T]\). In a Monte Carlo scheme, this typically involves:
- **Fine** time discretization to capture hitting events accurately.
- Checking at each step if \(S_{t_i} \le B\) (for down-and-out, down-and-in, etc.) or \(\ge B\) (for up-and-out, up-and-in).

### 2.3.2 Variance Reduction
For barrier options, variance reduction is often crucial (e.g., **Antithetic Variates**, **Quasi–Monte Carlo**) to tame the large sample variance, especially near the barrier.

### 2.3.3 Example: Down-and-Out Call
1. Generate path \(S_0 \to S_{\Delta t} \to \dots \to S_T\).
2. If \(\min_{u \in [0,T]} S_u < B\), payoff \(= 0\). Else payoff \(= (S_T - K)^+\).
3. Average payoff \(\times e^{-r T}\) over all paths.

---

## 2.4 Variance Swap Swaptions

### 2.4.1 Forward Variance Simulations
Monte Carlo is very flexible for advanced instruments like **variance swaps** or **variance swaptions**:
- You can simulate the underlying asset path \(S_t\) with a **stochastic volatility** or multi-factor model.
- Compute realized variance over the relevant window (e.g., daily sampling).
- For a **swaption**, you also incorporate the optionality at \(T_1\): 
  - Decide whether to enter the variance swap (compare realized forward variance vs. strike).
  - Then pay off the difference \(\max\{\sigma_{\text{realized}}^2 - K^2, 0\}\).

### 2.4.2 Multi-Factor or Forward Variance SDE
A popular approach is to adopt a **forward variance** model that evolves \(\xi_t^T\) (the instantaneous forward variance for maturity \(T\)) using Ornstein–Uhlenbeck processes or lognormal processes. Monte Carlo can simulate these paths exactly or via time-stepping:
\[
  d\xi_t^T = \text{(factor model with OU processes)}.
\]
The spot \(S_t\) is then integrated with the appropriate local–vol correlation.  

### 2.4.3 Pros & Cons
- **Pros**: Extremely general; can handle path-dependent payoffs, multi-factor correlations, and discrete monitoring.
- **Cons**: Potentially slow if time-steps must be small (e.g., barrier near the current spot or for high accuracy in variance calculations).  

---

