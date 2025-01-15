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
