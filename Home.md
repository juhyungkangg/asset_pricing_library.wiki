Below are **three** suggested wiki-style pages that you can adapt for your internal documentation or knowledge base. Each page focuses on one pricing model (**Black–Scholes**, **Monte Carlo**, and **PDE**) and discusses how that model is applied to each of the major asset types in this library: **Vanilla Options**, **Barrier Options**, and **Variance Swap Swaptions**.

Feel free to split them into separate pages or sections as suits your wiki format.

---

# 1. Wiki: **Black–Scholes Model**

## 1.1 Overview
The **Black–Scholes model** is a cornerstone of modern option pricing theory. In its simplest form, it assumes:
- The underlying follows a Geometric Brownian Motion (GBM) under the risk-neutral measure:
  \[
    dS_t = r S_t \, dt + \sigma S_t \, dW_t
  \]
- A constant risk-free rate \( r \) and constant volatility \( \sigma \).
- No jumps in the underlying price.
- European-style payoff (no early exercise).

While the classical Black–Scholes formula directly prices **vanilla European options**, extensions and adaptations enable it to handle more complex instruments (barrier options, exotic payouts, or instruments with certain path-dependent features).

Below is a short theoretical background on using Black–Scholes for each instrument in this library:

---

## 1.2 Vanilla Options (European-Style)

### 1.2.1 The Classical Black–Scholes Formula
For a European call/put option with strike \(K\), maturity \(T\), continuous dividend yield \(q\), and constant volatility \(\sigma\), the option price at time \(t\) (< \(T\)) is:

\[
  V_{\text{vanilla}}(t) = e^{-r(T - t)} \, \mathbb{E}^{\mathbb{Q}} \bigl[(S_T - K)^{+} \mid S_t \bigr] 
\]

which leads to the well-known closed-form expression:

\[
  \text{Call} = S_t \, e^{-q(T - t)} \, \Phi(d_1) - K \, e^{-r(T - t)} \, \Phi(d_2)
\]

\[
  \text{Put} = K \, e^{-r(T - t)} \, \Phi(-d_2) - S_t \, e^{-q(T - t)} \, \Phi(-d_1)
\]

where
\[
  d_1 = \frac{\ln(\frac{S_t}{K}) + (r - q + \tfrac{1}{2}\sigma^2)(T - t)}{\sigma \sqrt{T - t}},
  \quad d_2 = d_1 - \sigma \sqrt{T - t}.
\]
\(\Phi(\cdot)\) is the cumulative distribution function of a standard normal random variable.

### 1.2.2 Key Assumptions
- No early exercise (fits well for European calls/puts).
- Constant volatility \(\sigma\).

### 1.2.3 Practical Usage
- **Calibration**: Typically calibrate \(\sigma\) to market-implied volatilities.
- **Greeks**: \(\Delta\), \(\Gamma\), \(\Theta\), \(\Vega\) all follow from well-known analytic derivatives.

---

## 1.3 Barrier Options

### 1.3.1 Knock-In/Knock-Out Features
Barrier options become activated (“knock in”) or worthless (“knock out”) if the underlying breaches a predetermined level \(B\). For example:
- **Down-and-Out Call**: A European call that becomes worthless if the price \(S_t\) ever hits \(B\) from above.
- **Up-and-In Put**: A put option that “comes to life” if \(S_t\) goes up to the barrier \(B\).

### 1.3.2 Black–Scholes in the Presence of a Barrier
Under the standard GBM assumption with barrier \(B\), the risk-neutral pricing involves ensuring the option’s boundary conditions are satisfied:
- **At maturity** \(T\): the payoff matches \((S_T - K)^+\) or \(0\) depending on in/out condition.
- **At the barrier**: the option payoff is forced to \(0\) (knock-out) or forced to match a vanilla payoff (knock-in), or potentially a rebate.

A classic result uses the **reflection principle** of GBM:
\[
  \text{Down-and-Out Call} = \text{Vanilla Call} \;-\; \bigl(\text{Reflected Term}\bigr).
\]
For instance, a down-and-out call with barrier \(B < K\) often has the analytic price:
\[
  C_{\text{do}}(S, t) 
  = C_{\text{vanilla}}(S, t; K) 
  - \left(\frac{S}{B}\right)^{2\alpha} \, C_{\text{vanilla}}\!\!\Bigl(\frac{B^2}{S}, t; K\Bigr),
\]
where \(\alpha = \frac{r - q}{\tfrac{1}{2}\sigma^2} - 1\).

Similar formulas exist for up-and-out, down-and-in, up-and-in, and digital barrier options (sometimes combined with “rebates”).

### 1.3.3 PDE vs. Closed-Form
- For simple barrier geometry, **closed-form formulas** (reflection principle) are possible.
- For time-varying or more complex barriers, a **numerical PDE** approach or **Monte Carlo** simulation is often used.

---

## 1.4 Variance Swap Swaptions

### 1.4.1 Spot Variance vs. Forward Variance
A **variance swaption** grants the right (not obligation) to enter into a variance swap at some future date \(T_1\), for the period \([T_1, T_2]\).  
In simpler settings, a short-maturity variance can be modeled under Black–Scholes by assuming constant \(\sigma\). However, in reality, volatility is not constant, so pure Black–Scholes is often insufficient for exotic vol instruments like variance swaps and swaptions.  

Still, if we treat the **implied volatility** of the underlying as \(\sigma\) from Black–Scholes and assume no stochastic vol-of-vol, we can produce a **baseline** or proxy price. The real-world usage typically extends to local vol or stochastic vol calibrations.

### 1.4.2 Limitations
- A simple Black–Scholes approach does **not** capture the skew or term-structure dynamics that variance swap swaptions are highly sensitive to.
- Practitioners often pivot to **stochastic volatility** or **forward variance** models.

---

### 1.5 Summary
The Black–Scholes framework offers elegant **closed-form solutions** for vanilla and many standard barrier structures. Variance swap swaptions typically require an extension beyond simple BS assumptions (e.g., adding stoch-vol). However, Black–Scholes remains a fundamental benchmark, and closed-form barrier results (e.g., up-and-out, down-and-in) are frequently used as references or partial hedging formulas.

---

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

# 3. Wiki: **PDE (Partial Differential Equation) Approach**

## 3.1 Overview
For many European-style derivatives, **Feynman–Kac theory** links the option price \(v(t,x)\) to the solution of a PDE under risk-neutral dynamics:
\[
  \frac{\partial v}{\partial t} + \mathcal{L}[v] - r\,v = 0,
\]
where \(\mathcal{L}\) is the differential operator stemming from the SDE. For a single underlying \(S\) with GBM, \(\mathcal{L}[v] = \tfrac{1}{2}\sigma^2 x^2 \frac{\partial^2 v}{\partial x^2} + r x \frac{\partial v}{\partial x}\).

When the payoff is path-dependent (barriers, lookbacks), PDE methods are extended or combined with free-boundary or additional dimension(s). For instance, a PDE in \((t, x)\) plus boundary conditions for barrier options.

---

## 3.2 Vanilla Options

### 3.2.1 Standard 1D Backward PDE
In the simplest vanilla case (constant \(\sigma\)):
\[
  \frac{\partial v}{\partial t} + \frac{1}{2}\sigma^2 x^2 \frac{\partial^2 v}{\partial x^2} + r x \frac{\partial v}{\partial x} - r v = 0,
\]
subject to
\[
  v(T, x) = \max(x - K, 0).
\]
This can be solved with finite differences (implicit, explicit, Crank–Nicolson) or finite elements.

---

## 3.3 Barrier Options

### 3.3.1 Embedding the Barrier in the PDE
**Down-and-Out**: The barrier \(B\) is a boundary in \(x\)-space:
- For \(x \le B\), \(v=0\) at all times < \(T\) (knock-out).
- For \(x \ge B\), PDE as usual.

**Down-and-In**: The function is forced to zero above \(B\) initially, but if \(x\le B\), the contract “activates” the vanilla payoff. One can combine PDE segments or embed a “domain-switch” technique.

### 3.3.2 Example: Down-and-Out Call PDE
1. Domain: \(x \in [B, R]\) (cap \(R\) large, e.g. 3–5\(\times\) spot).
2. Boundary conditions:
   - \(v(t, B)=0\) for \(t < T\).
   - \(v(T, x)=\max(x - K,0)\) for \(x>B\).
   - Growth condition for large \(x\).
3. Discretize \((t,x)\) using finite differences. Solve backward from \(t=T\) to \(t=0\).

---

## 3.4 Variance Swap Swaptions

### 3.4.1 High-Dimensional PDE Complexity
Variance swap swaptions typically depend on a time-integral of \((\ln S_t)^2\) or realized variance. Embedding these into a PDE often introduces at least one extra dimension (for the accumulated variance), plus the underlying dimension(s). This quickly becomes computationally heavy in a PDE setup.

### 3.4.2 PDE in a Forward Variance Model
A forward variance approach yields a PDE in infinitely many dimensions (because each forward variance \(\xi^T\) is in principle an extra dimension). **Finite-dimensional** approximations arise if we assume a finite number of factors (e.g., 2–3 Ornstein–Uhlenbeck processes). Even then, we have:
\[
  \frac{\partial v}{\partial t} (t, x_1, x_2, \dots) + \dots = 0
\]
where \((x_1, x_2)\) might represent two OU factors driving the variance curve.  
**Practical approach**: PDEs for variance swap swaptions can be done for low factor dimension, but it is often less convenient than Monte Carlo for high factor or path-dependent setups.

---

## 3.5 Conclusion

PDE methods give **very precise** solutions for low-dimensional models (particularly single-underlying, single-factor). They are standard for **barrier options** and European vanillas. For **variance swap swaptions**, PDEs grow in dimension, and practitioners frequently shift to **Monte Carlo** or **semi-analytical** expansions (e.g., forward variance factor models).

---

## Further Reading

- **Barrier Options**: Reflection principle, PDE boundaries, static hedging.
- **Variance Swaps & Swaptions**: Forward variance models, multi-factor OU processes, PDE vs. Monte Carlo approaches.
- **Monte Carlo**: Key for path-dependent or multi-factor exotic payoffs.

---

### End of Wiki Pages

These three wiki pages should give the theoretical background of each major pricing model (Black–Scholes, Monte Carlo, and PDE) alongside how they extend or specialize for **Vanilla Options**, **Barrier Options**, and **Variance Swap Swaptions**. You can expand or refine any section with more detailed math, pseudo-code, or references to your project’s specific implementation details.