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