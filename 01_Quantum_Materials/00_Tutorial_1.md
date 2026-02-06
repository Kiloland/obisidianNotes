这份教程涵盖了量子力学的基础知识，包括波函数性质、薛定谔方程的应用以及势垒散射。以下是针对所有问题的详细解答。

This tutorial covers the fundamentals of quantum mechanics, including wavefunction properties, applications of the Schrödinger equation, and potential barrier scattering. Below are the detailed solutions for all questions.

---

### Q1: 概率的实值性 | Reality of Probability

**Question:** Show that the probability of is always real.

**解答 / Solution:**  
概率密度（Probability density）定义为波函数与其复共轭的乘积：  
The probability density is defined as the product of the wavefunction and its complex conjugate:

由于任何复数 与其共轭 的乘积为 ，这在定义上是一个非负实数。因此，概率 始终为实数。  
Since the product of any complex number and its conjugate is , it is by definition a non-negative real number. Therefore, the probability is always real.

---

### Q2: 平面波重写 | Rewriting the Plane Wave

**Question:** Rewrite in terms of momentum and energy .

**解答 / Solution:**  
利用德布罗意关系（de Broglie relations）：  
Using the de Broglie relations:

- 动量 / Momentum:
- 能量 / Energy:

代入原方程得到 / Substituting into the original equation:

---

### Q3: 波函数分析 | Wavefunction Analysis

**Question:** where are real constants.

(a) 归一化 / Normalize :  
归一化条件为 / The normalization condition is:

由于是被积函数是偶函数 / Since the integrand is even:

**结果 / Result:**

(b) 绘制 时的波函数 / Sketch for :  
这是一个以 为中心呈指数衰减的图形（双侧指数函数）。  
This is an exponentially decaying plot centered at (double-sided exponential).

(c) 位置期望值 / Expectation value for position:

由于 是奇函数而 是偶函数，乘积为奇函数，在对称区间上的积分为 0。  
Since is an odd function and is an even function, the product is odd, and the integral over a symmetric interval is 0.  
**结果 / Result:**

(d) 位置不确定度 / Uncertainty of position:  
不确定度定义为 。  
Uncertainty is defined as .

**结果 / Result:**

---

### Q4: 算符与相位 | Operators and Phases

**Question:** , given and .

(a) :

位置期望值保持不变。 / The position expectation value remains unchanged.

(b) :  
使用动量算符 ：  
Using the momentum operator :

(c) 物理意义 / Physical significance:  
乘以外加因子 相当于给粒子增加了一个大小为 的动量（即给粒子一个“推力”），但不改变其位置分布。这**不等于**添加一个整体相位 ，因为整体相位在计算期望值时会相互抵消，没有任何物理影响，而这个因子改变了动量的期望值。  
Adding the factor is equivalent to giving the particle an additional momentum (a "kick"), without changing its position distribution. This is **not** equivalent to adding an overall phase , as an overall phase cancels out in expectation value calculations and has no physical effect, whereas this factor changes the momentum expectation.

---

### Q5: 无限深势阱中的粒子 | Particle in an Infinite Well

**Question:** for .

(a) 归一化 / Normalize:

**结果 / Result:**

(b) 概率的时间依赖性 / Time dependence:

由于时间项 和 抵消，概率不随时间变化。  
The probability does not depend on time because the time terms cancel out.

(c) 时间无关概率的含义 / Meaning of time-independent probability:  
这意味着该状态是一个**定态（Stationary State）**。粒子的空间分布不随时间演化，能量具有确定值。  
This means the state is a **Stationary State**. The spatial distribution of the particle does not evolve over time, and the energy has a definite value.

(d) 叠加态 / Superposition:  
如果两个状态叠加 ，概率密度 会包含交叉项 ，因此概率将随时间震荡。  
In a superposition, the probability density will contain cross terms like , making the probability time-dependent (oscillatory).

---

### Q6: 势阱宽度计算 | Well Width Calculation

**Question:** Fourth-lowest-energy state (), nm. Find width .

**解答 / Solution:**  
对于无限深势阱，波长与宽度 的关系为 。  
For an infinite square well, the relationship is .

**结果 / Result:** nm.

---

### Q7: 散射与经典对比 | Scattering and Classical Comparison

**Question:** Particle with incident on a finite square well.

(a) 100% 透射 / 100% Transmission:  
当势阱宽度正好是粒子在阱内波长的半整数倍时（即 ），会发生**共振透射**。这在物理上类似于光学中的增透膜。  
100% transmission occurs during **resonant tunneling** when the well width is an integer multiple of half-wavelengths (). Physically, this is analogous to anti-reflection coatings in optics.

(b) 经典行为差异 / Difference from classical behavior:

- **经典 (Classical):** 既然 ，粒子 100% 会通过，且在阱上方速度加快。Since , the particle always passes and speeds up over the well.
- **量子 (Quantum):** 即使 ，在势能变化的边界处仍可能发生反射。Even with , reflection can still occur at the boundaries where the potential changes.

---

### Q8: 1D 与 3D 自由电子 | 1D vs 3D Free Electron

**Question:** Obtain energy for and .

**解答 / Solution:**  
代入定态薛定谔方程（）/ Substitute into the TISE:

- **1D:**
- **3D:**

---

### Q9: 势阶问题 | Potential Step

**Question:** Potential step with and .

(a) 和 的表达式 / Expressions:  
根据薛定谔方程 ：

- **区域 1 ():**
- **区域 2 ():**
- 若 : （实数，震荡波 / Real, oscillatory）
- 若 : （虚数，衰减波 / Imaginary, decaying）

(b) 波函数行为 / Wavefunction behavior:

- **:** 粒子在步长内继续以较长的波长（动量减小）进行**震荡**。  
    The wavefunction continues to **oscillate** with a longer wavelength (reduced momentum).
- **:** 波函数呈**指数衰减**（隧道效应），粒子无法在该区域长期存在。  
    The wavefunction **decays exponentially** (tunneling), as the particle cannot classically exist there.

(c) 绘制示意图 / Sketch:

- : 处波长短，振幅由入射和反射波叠加； 处波长变长。
- : 处为全反射形成的驻波分布； 处为指数衰减曲线。

---

需要我为你详细推导其中某一部分的数学过程吗？  
Would you like me to show the detailed mathematical derivation for any specific part?

的特点

continue

potential model

bragg-diffraction

photonic pass glass

Coulomb Potential Well

quantum tunnel

semiconductor 的work function