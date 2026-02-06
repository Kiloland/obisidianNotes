$$
\frac{\partial^2 y(x,t)}{\partial x^2} = \frac{\rho}{\tau} \frac{\partial^2 y(x,t)}{\partial t^2}
$$
1. Classical wave equation
    
$$
\frac{\partial^2 y(x,t)}{\partial x^2} = \frac{1}{v^2} \frac{\partial^2 y(x,t)}{\partial t^2}
$$
$$\frac{\partial^2 y(x,t)}{\partial x^2} = \frac{\rho}{\tau} \frac{\partial^2 y(x,t)}{\partial t^2}$$

2. Electromagneic wave equation
    

\frac{\partial^2 E(x,t)}{\partial x^2} = \mu_0 \epsilon_0 \frac{\partial^2 E(x,t)}{\partial t^2}

3. Quantum wave equation
    

Schrodinger equation

i\hbar \frac{\partial \Psi}{\partial t} = -\frac{\hbar^2}{2m} \frac{\partial^2 \Psi}{\partial x^2} + V\Psi

what happens to this equation if \Psi(x,t) = A e^{i(kx - \omega t)}

assuming v(x,t) =0

公式 (Equation): \int_6^8 |\psi(x)|^2 dx = 1

代入 (Substitution): \int_6^8 (3x^2 N)^2 dx = 9N^2 \int_6^8 x^4 dx = 1

积分结果 (Result): 9N^2 \left[ \frac{x^5}{5} \right]_6^8 = 9N^2 (6553.6) = 44985.6 N^2 = 1

结论 (Conclusion): N^2 = \frac{1}{44985.6} \approx 2.22 \times 10^{-5}

位置期望值 (Expectation Value of x ):

\langle x \rangle = \int_6^8 x |\psi(x)|^2 dx = 9N^2 \int_6^8 x^5 dx = 9N^2 \left[ \frac{x^6}{6} \right]_6^8 \approx 7.185

位置平方期望值 (Expectation Value of x2 ):

\langle x^2 \rangle = \int_6^8 x^2 |\psi(x)|^2 dx = 9N^2 \int_6^8 x^6 dx = 9N^2 \left[ \frac{x^7}{7} \right]_6^8 \approx 51.937

位置不确定度 (Position Uncertainty \Delta x):

\Delta x = \sqrt{\langle x^2 \rangle - \langle x \rangle^2} = \sqrt{51.937 - (7.185)^2} \approx 0.556

\langle p \rangle = \int_6^8 \psi^*(x) \left( -i\hbar \frac{d}{dx} \right) \psi(x) dx = -i\hbar \int_6^8 (3x^2 N)(6x N) dx

\langle p \rangle = -i\hbar \cdot 18N^2 \int_6^8 x^3 dx = -i\hbar \cdot 18N^2 \left[ \frac{x^4}{4} \right]_6^8 \approx -0.280 i\hbar

动量平方期望值 (Expectation Value of p^2 ):

\langle p^2 \rangle = \int_6^8 \psi^*(x) \left( -\hbar^2 \frac{d^2}{dx^2} \right) \psi(x) dx = \int_6^8 (3x^2 N) (-\hbar^2)(6N) dx

$$ \langle p^2 \rangle = -18N^2 \hbar^2 \int_6^8 x^2 dx = -18N^2 \hbar^2 \left[ \frac{x^3}{3} \right]_6^8 \approx 0.079 \hbar^2 $

动量不确定度 (Momentum Uncertainty \Delta p ):

\Delta p = \sqrt{\langle p^2 \rangle - \langle p \rangle^2} \approx \sqrt{0.079 \hbar^2 - (-0.280 i\hbar)^2} \approx 0.397 \hbar $

\lambda = \frac{h}{p} = \frac{h}{mv} = \frac{6.6 \times 10^{-34} \text{ joule-sec}}{1.0 \text{ kg} \times 10 \text{ m/sec}} = 6.6 \times 10^{-35} \text{ m} = 6.6 \times 10^{-25} \text{ \AA}

- **\lambda**** (Lambda)**:
    
- **德布罗意波长** (de Broglie wavelength)。
    
- 单位：**m** (米) 或 **\text{\AA}** (埃)。
    
- **h**:
    
- **普朗克常数** (Planck's constant)。
    
- 数值：6.6 \times 10^{-34} \text{ J}\cdot\text{s}。
    
- **p**:
    
- **动量** (Momentum)。
    
- p = mv。
    
- **m**:
    
- **质量** (Mass)。
    
- 图中取值为 1.0 \text{ kg}。
    
- **v**:
    
- **速度** (Velocity)。
    
- 图中取值为 10 \text{ m/s}。
    
- **\text{\AA}**:
    
- **埃** (Ångström)。
    
- 换算关系：1 \text{ \AA} = 10^{-10} \text{ m}。
    

\lambda = \frac{h}{p} = \frac{h}{\sqrt{2mK}} = \frac{6.6 \times 10^{-34} \text{ joule-sec}}{(2 \times 9.1 \times 10^{-31} \text{ kg} \times 100 \text{ eV} \times 1.6 \times 10^{-19} \text{ joule/eV})^{1/2}}

\lambda = \frac{6.6 \times 10^{-34} \text{ joule-sec}}{5.4 \times 10^{-24} \text{ kg-m/sec}} = 1.2 \times 10^{-10} \text{ m} = 1.2 \text{ \AA}

\Psi(x,t) = A \exp\left[\frac{i}{\hbar}(px - Et)\right]

**代入后会发现，只要满足 E = \frac{p^2}{2m}（或 \hbar\omega = \frac{\hbar^2k^2}{2m}），该波函数就是该波动方程的有效解。** 这建立了波动性（波函数）与粒子性（能量、动量）之间的数学桥梁。