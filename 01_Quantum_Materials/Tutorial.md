1.
# Quantum Materials — Tutorial 3 — Problem 1 (MOS C–V)

## Given

- Substrate: p-type Si
    
- Doping: `N_A = 1e16 cm^-3`
    
- Oxide capacitance (per area): `C_ox = 6.9e-8 F/cm^2`
    
- Maximum depletion width: `W_M = 0.3e-4 cm`
    

Constants:

- `ε0 = 8.85e-14 F/cm`
    
- `ε_ox = 3.9 ε0`
    
- `ε_si = 11.7 ε0`
    

---

## (a) Measurement conditions for directly measuring (C_{ox}) and (C_{min})

### To measure (C_{ox})

- **Bias state:** **Accumulation**
    
- **Frequency regime:** **Any** (HF/LF all give ~(C_{ox}) in accumulation)
    

Reason:

- In accumulation, majority carriers respond easily → capacitance dominated by oxide → `C ≈ C_ox`.
    

### To measure (C_{min})

- **Bias state:** **Strong inversion**
    
- **Frequency regime:** **High frequency (HF)**
    

Reason:

- At HF, minority carriers cannot follow the AC signal, so the measured capacitance is:
    
    - `C_ox` **in series with** max depletion capacitance `C_dep(max)` → smallest value.
        

**Answer summary**

- (C_{ox}): **Accumulation**, **any frequency**
    
- (C_{min}): **Inversion**, **high frequency**
    

---

## (b) Oxide thickness (d_{ox})

Formula:  
[  
C_{ox}=\frac{\varepsilon_{ox}}{d_{ox}}  
\quad\Rightarrow\quad  
d_{ox}=\frac{\varepsilon_{ox}}{C_{ox}}  
]

Compute:  
[  
\varepsilon_{ox}=3.9\varepsilon_0  
=3.9\times 8.85\times 10^{-14}  
=3.45\times 10^{-13}\ \text{F/cm}  
]

[  
d_{ox}=\frac{3.45\times 10^{-13}}{6.9\times 10^{-8}}  
=5.0\times 10^{-6}\ \text{cm}  
]

Convert to nm:

- `1 cm = 1e7 nm`  
    [  
    5.0\times 10^{-6}\ \text{cm}  
    =5.0\times 10^{-6}\times 10^{7}\ \text{nm}  
    =50\ \text{nm}  
    ]
    

✅ **Result**  
[  
\boxed{d_{ox}=50\ \text{nm}}  
]

---

## (c) Minimum capacitance (C_{min})

Max depletion capacitance per area:  
[  
C_{dep,max}=\frac{\varepsilon_{si}}{W_M}  
]

Compute:  
[  
\varepsilon_{si}=11.7\varepsilon_0  
=11.7\times 8.85\times 10^{-14}  
=1.04\times 10^{-12}\ \text{F/cm}  
]

[  
C_{dep,max}=\frac{1.04\times 10^{-12}}{0.3\times 10^{-4}}  
=\frac{1.04\times 10^{-12}}{3\times 10^{-5}}  
=3.47\times 10^{-8}\ \text{F/cm}^2  
]

In HF inversion, series combination:  
[  
\frac{1}{C_{min}}=\frac{1}{C_{ox}}+\frac{1}{C_{dep,max}}  
]

[  
\frac{1}{C_{min}}  
=\frac{1}{6.9\times 10^{-8}}+\frac{1}{3.47\times 10^{-8}}  
=1.45\times 10^{7}+2.88\times 10^{7}  
=4.33\times 10^{7}  
]

[  
C_{min}=\frac{1}{4.33\times 10^{7}}  
=2.31\times 10^{-8}\ \text{F/cm}^2  
]

✅ **Result**  
[  
\boxed{C_{min}\approx 2.3\times 10^{-8}\ \text{F/cm}^2}  
]

---

## Final Answers (Problem 1)

- **(a)**
    
    - (C_{ox}): **Accumulation**, **any frequency**
        
    - (C_{min}): **Inversion**, **high frequency**
        
- **(b)** (\boxed{d_{ox}=50\ \text{nm}})
    
- **(c)** (\boxed{C_{min}\approx 2.3\times 10^{-8}\ \text{F/cm}^2})
    

---