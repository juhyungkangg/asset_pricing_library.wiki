# 1. Wiki: Black–Scholes Model

## 1.1 Overview
The **Black–Scholes model** is a cornerstone of modern option pricing theory. In its simplest form, it assumes:
- The underlying follows a Geometric Brownian Motion (GBM) under the risk-neutral measure:

![eq1]

- A constant risk-free rate ![eq2] and constant volatility ![eq3].
- No jumps in the underlying price.
- European-style payoff (no early exercise).

While the classical Black–Scholes formula directly prices **vanilla European options**, extensions and adaptations enable it to handle more complex instruments (barrier options, exotic payouts, or path-dependent features).

Below is a short theoretical background on using Black–Scholes for each instrument in this library:

---

## 1.2 Vanilla Options (European-Style)

### 1.2.1 The Classical Black–Scholes Formula
For a European call/put option with strike ![eq4], maturity ![eq5], continuous dividend yield ![eq6], and constant volatility ![eq3], the option price at time ![eq7] (with ![eq7] < ![eq5]) is:

![eq8]

which leads to the well-known closed-form expressions:

**Call:**

![eq9]

**Put:**

![eq10]

where

![eq11]

and

![eq12]

Here, ![eq13] is the cumulative distribution function of a standard normal random variable.

### 1.2.2 Key Assumptions
- No early exercise (fits well for European calls/puts).
- Constant volatility (![eq3]).

### 1.2.3 Practical Usage
- **Calibration**: Typically calibrate ![eq3] to market-implied volatilities.
- **Greeks**: ![eq14], ![eq15], ![eq16], ![eq17] follow from standard analytic derivatives.

---

## 1.3 Barrier Options

### 1.3.1 Knock-In/Knock-Out Features
Barrier options become activated (“knock in”) or worthless (“knock out”) if the underlying breaches a predetermined level ![eq18]. Examples:
- **Down-and-Out Call**: Becomes worthless if ![eq1] ever hits ![eq18] from above.
- **Up-and-In Put**: “Comes to life” if ![eq1] goes up to ![eq18].

### 1.3.2 Black–Scholes with a Barrier
Under GBM with barrier ![eq18], risk-neutral pricing has boundary conditions:
- **At maturity** ![eq5]: payoff matches ![eq19] or ![eq20] depending on in/out.
- **At barrier**: forced to zero (knock-out) or forced to match a vanilla payoff (knock-in).

A classic result (reflection principle):

![eq21]

For instance, a down-and-out call with barrier ![eq18] < ![eq4] often has:

![eq22]

where

![eq23]

Similar formulas exist for up-and-out, down-and-in, up-and-in, etc.

### 1.3.3 PDE vs. Closed-Form
- For simple constant barrier geometry, **closed-form** (reflection principle) is possible.
- For more complex/time-varying barriers, a **numerical PDE** or **Monte Carlo** approach is typical.

---

## 1.4 Variance Swap Swaptions

### 1.4.1 Spot Variance vs. Forward Variance
A **variance swaption** grants the right to enter a variance swap at future date ![eq24], for [![eq24], ![eq25]].  

In short-maturity scenarios, you might pretend ![eq3] is constant, but that’s rarely realistic for exotic volatility instruments. So a pure Black–Scholes approach is limited.

### 1.4.2 Limitations
- Plain Black–Scholes does not capture skew/term-structure crucial for variance swaps.
- Practitioners pivot to **stochastic vol** or **forward variance** models.

---

### 1.5 Summary
The Black–Scholes framework yields elegant **closed-form solutions** for vanilla and standard barrier structures. Variance swap swaptions usually require more advanced models (e.g., stoch-vol), but BS formulas remain an important benchmark.

---

# 2. Wiki: Monte Carlo Model

## 2.1 Overview
**Monte Carlo simulation** can handle path-dependent, exotic barriers, and multi-factor dynamics. Main steps:
1. Simulate many trajectories of ![eq1] under risk-neutral.
2. Compute payoff each path.
3. Discount & average for fair price.

It easily incorporates **stochastic** or **local** volatility.

---

## 2.2 Vanilla Options

### 2.2.1 Simple MC for European Calls/Puts
1. Draw ![eq26] increments from ![eq27].
2. Update:

![eq28]

3. Repeat for many paths, payoff = ![eq29], discount & average.

For path-dependent or barrier features, break the interval into small steps.

---

## 2.3 Barrier Options

### 2.3.1 Path Dependence
- Must detect if barrier is breached in subintervals.

### 2.3.2 Variance Reduction
- Techniques like **Antithetic Variates**, **Quasi–Monte Carlo** help reduce sample variance.

### 2.3.3 Down-and-Out Call Example
1. Generate path.  
2. If min path < ![eq18], payoff = 0; else payoff = ![eq29].  
3. Average discounted payoff.

---

## 2.4 Variance Swap Swaptions

### 2.4.1 Forward Variance Simulations
Monte Carlo is flexible for advanced var swap instruments:
- Simulate forward variance processes ![eq30].
- Or do a multi-factor Ornstein–Uhlenbeck approach.

### 2.4.2 Pros & Cons
- **Pros**: Very general, handles multi-factor & path dependence.
- **Cons**: Can be slow if fine discretization is needed (e.g., near barrier or for daily variance sampling).

---

# 3. Wiki: PDE Approach

## 3.1 Overview
For many European-style instruments, by **Feynman–Kac**:

![eq31]

\(\mathcal{L}\) is the generator from the SDE. For GBM, ![eq32].

---

## 3.2 Vanilla Options

### 3.2.1 Standard 1D Backward PDE
For constant ![eq3]:

![eq33]

with terminal condition

![eq34]

Solvable via finite differences or elements.

---

## 3.3 Barrier Options

### 3.3.1 Down-and-Out PDE
- Domain: \([B, R]\).
- Boundary: ![eq35] if ![eq1] = B.
- Terminal: ![eq36].

---

## 3.4 Variance Swap Swaptions

### 3.4.1 High-Dimensional PDE Complexity
Often need an extra dimension for realized variance. PDE gets large quickly.

### 3.4.2 Forward Variance Model
Potentially infinite-dimensional PDE (one dimension per forward variance). So PDE is typically only feasible for lower-dimensional factor approximations.

---

## 3.5 Conclusion
PDE methods are precise for lower dimension (barrier, vanilla) but become unwieldy for multi-dimensional exotic variance instruments.

---

## Equation Reference Links

<!-- 
   Here we define the [eqX] references that embed the LaTeX 
   via chart.apis.google.com. Adjust or URL-encode as needed.
-->

[eq1]: http://chart.apis.google.com/chart?cht=tx&chl=dS_t%3D%20rS_t%20dt%20%2B%20%5Csigma%20S_t%20dW_t
[eq2]: http://chart.apis.google.com/chart?cht=tx&chl=r
[eq3]: http://chart.apis.google.com/chart?cht=tx&chl=%5Csigma
[eq4]: http://chart.apis.google.com/chart?cht=tx&chl=K
[eq5]: http://chart.apis.google.com/chart?cht=tx&chl=T
[eq6]: http://chart.apis.google.com/chart?cht=tx&chl=q
[eq7]: http://chart.apis.google.com/chart?cht=tx&chl=t
[eq8]: http://chart.apis.google.com/chart?cht=tx&chl=V_%7B%5Ctext%7Bvanilla%7D%7D(t)%3D%20e%5E%7B-r(T-t)%7D%20%5Cmathbb%7BE%7D%5E%7B%5Cmathbb%7BQ%7D%7D%5B(S_T-K)%5E%2B%20%7CS_t%5D
[eq9]: http://chart.apis.google.com/chart?cht=tx&chl=%5Ctext%7BCall%7D%3D%20S_t%20e%5E%7B-q(T-t)%7D%20%5CPhi(d_1)%20-%20K%20e%5E%7B-r(T-t)%7D%20%5CPhi(d_2)
[eq10]: http://chart.apis.google.com/chart?cht=tx&chl=%5Ctext%7BPut%7D%3D%20K%20e%5E%7B-r(T-t)%7D%5CPhi(-d_2)%20-%20S_t%20e%5E%7B-q(T-t)%7D%5CPhi(-d_1)
[eq11]: http://chart.apis.google.com/chart?cht=tx&chl=d_1%3D%20%5Cfrac%7B%5Cln(S_t%2FK)%20%2B%20(r-q%2B%5Cfrac12%5Csigma%5E2)(T-t)%7D%7B%5Csigma%20%5Csqrt(T-t)%7D
[eq12]: http://chart.apis.google.com/chart?cht=tx&chl=d_2%3D%20d_1%20-%20%5Csigma%20%5Csqrt(T-t)
[eq13]: http://chart.apis.google.com/chart?cht=tx&chl=%5CPhi(%5Ccdot)
[eq14]: http://chart.apis.google.com/chart?cht=tx&chl=%5CDelta
[eq15]: http://chart.apis.google.com/chart?cht=tx&chl=%5CGamma
[eq16]: http://chart.apis.google.com/chart?cht=tx&chl=%5CTheta
[eq17]: http://chart.apis.google.com/chart?cht=tx&chl=%5CVega
[eq18]: http://chart.apis.google.com/chart?cht=tx&chl=B
[eq19]: http://chart.apis.google.com/chart?cht=tx&chl=(S_T-K)%5E%2B
[eq20]: http://chart.apis.google.com/chart?cht=tx&chl=0
[eq21]: http://chart.apis.google.com/chart?cht=tx&chl=%5Ctext%7BDown-and-Out%20Call%7D%3D%5Ctext%7BVanilla%20Call%7D-%5Cbigl(%5Ctext%7BReflected%20Term%7D%5Crbigr)
[eq22]: http://chart.apis.google.com/chart?cht=tx&chl=C_%7B%5Ctext%7Bdo%7D%7D(S%2Ct)%3D%20C_%7B%5Ctext%7Bvanilla%7D%7D(S%2Ct%3BK)%20-%20%28%5Cfrac%7BS%7D%7BB%7D%29%5E%7B2%5Calpha%7D%20C_%7B%5Ctext%7Bvanilla%7D%7D(%5Cfrac%7BB%5E2%7D%7BS%7D%2Ct%3BK)
[eq23]: http://chart.apis.google.com/chart?cht=tx&chl=%5Calpha%3D%20%5Cfrac%7Br-q%7D%7B%5Cfrac12%5Csigma%5E2%7D-1
[eq24]: http://chart.apis.google.com/chart?cht=tx&chl=T_1
[eq25]: http://chart.apis.google.com/chart?cht=tx&chl=T_2
[eq26]: http://chart.apis.google.com/chart?cht=tx&chl=Z
[eq27]: http://chart.apis.google.com/chart?cht=tx&chl=%5Cmathcal%7BN%7D(0%2C1)
[eq28]: http://chart.apis.google.com/chart?cht=tx&chl=S_%7Bt%2B%5CDelta%20t%7D%3DS_t%5Cexp%5BBIG%5D
[eq29]: http://chart.apis.google.com/chart?cht=tx&chl=(S_T-K)%5E%2B
[eq30]: http://chart.apis.google.com/chart?cht=tx&chl=%5Cxi_t%5ET
[eq31]: http://chart.apis.google.com/chart?cht=tx&chl=%5Cfrac%7B%5Cpartial%20v%7D%7B%5Cpartial%20t%7D%2B%5Cmathcal%7BL%7D%5Bv%5D-rv%3D0
[eq32]: http://chart.apis.google.com/chart?cht=tx&chl=%5Cmathcal%7BL%7D%5Bv%5D%3D%20%5Cfrac12%20%5Csigma%5E2x%5E2%20%5Cfrac%7B%5Cpartial%5E2v%7D%7B%5Cpartial%20x%5E2%7D%20%2B%20rx%20%5Cfrac%7B%5Cpartial%20v%7D%7B%5Cpartial%20x%7D
[eq33]: http://chart.apis.google.com/chart?cht=tx&chl=%5Cfrac%7B%5Cpartial%20v%7D%7B%5Cpartial%20t%7D%2B%20%5Cfrac12%5Csigma%5E2x%5E2%20%5Cfrac%7B%5Cpartial%5E2v%7D%7B%5Cpartial%20x%5E2%7D%20%2B%20rx%20%5Cfrac%7B%5Cpartial%20v%7D%7B%5Cpartial%20x%7D%20-rv%3D0
[eq34]: http://chart.apis.google.com/chart?cht=tx&chl=v(T%2C%20x)%3D%5Cmax(x-K%2C0)
[eq35]: http://chart.apis.google.com/chart?cht=tx&chl=v(t%2CB)%3D0
[eq36]: http://chart.apis.google.com/chart?cht=tx&chl=v(T%2Cx)%3D%5Cmax(x-K%2C0)
