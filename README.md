# Study Guide for Reservoir Engineering Courses, Semester 1/2026

Study notes, formula sheets, and worked examples for **Reservoir Engineering I**
(Department of Mining & Petroleum Engineering, Faculty of Engineering, Chulalongkorn University), Semester 1/2026.

The guide follows the lecture order. It's meant for review before quizzes, the midterm, and the final exam.

---

## Table of Contents

- [Course Roadmap](#course-roadmap)
- [Chapter Summaries](#chapter-summaries)
- [Key Equations Cheat Sheet](#key-equations-cheat-sheet)
- [Nomenclature and Units](#nomenclature-and-units)
- [How to Study This Course](#how-to-study-this-course)
- [Progress Checklist](#progress-checklist)
- [References](#references)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)

---

## Course Roadmap

| # | Chapter | Core question |
|---|---------|--------------|
| 1 | Introduction to Reservoir Engineering | What fluids and rocks are we dealing with, and how much is in place? |
| 1b | Monte Carlo Simulation | How uncertain is that in-place estimate? |
| 2 | Material Balance Equation (MBE) | How do production and pressure relate to the volumes in place and the drive mechanism? |
| 3 | Single-Phase Gas Reservoirs | How much gas is there, and how much can we recover? |
| 4 | Gas Condensate Reservoirs | What changes when liquid drops out below the dew point? |
| 5 | Undersaturated Oil Reservoirs | How do oil reservoirs behave above the bubble point? |
| 6 | Saturated Oil Reservoirs | How do oil reservoirs behave below the bubble point or with a gas cap? |
| 7 | Single-Phase Fluid Flow in Reservoirs | How does fluid flow to a well, and how does pressure move through the reservoir? |

Chapters 2 to 6 all use one tool, the **material balance equation**, applied to different fluid types. Chapter 7 moves from tank models to **flow toward a well**.

---

## Chapter Summaries

### Chapter 1: Introduction to Reservoir Engineering

- History of reservoir engineering; petroleum reservoirs and how they produce
- **Reservoir types from phase diagrams**: bubble-point (undersaturated) oil, dew-point (retrograde) gas condensate, single-phase gas, two-phase reservoirs with a gas cap
  - Critical point, cricondentherm, bubble-point and dew-point curves
- Review of rock properties (porosity, permeability, saturation, compressibility)
- Review of gas properties (z-factor, $B_g$, $c_g$, viscosity)
- Review of crude oil properties ($B_o$, $R_s$, $c_o$, $\mu_o$), saturated vs. undersaturated oil
- Review of reservoir water properties
- Calculating hydrocarbon volumes (STOIIP and GIIP)
- Fluid pressure regimes and fluid contacts (GOC, OWC, FWL)
- Oil recovery factor; collecting fluid samples

### Chapter 1b: Monte Carlo Simulation

- Deterministic vs. scenario vs. probabilistic (Monte Carlo) estimates
- Building a model, e.g. volumetric $N$ with $A$, $h$, $\phi$, $S_w$, $B_o$ as random inputs
- Input distributions (uniform, triangular, normal, log-normal) and sampling from the cumulative curve
- Output: the reserves distribution is usually right-skewed and close to **log-normal**, since it is a product of factors
- **P90 / P50 / P10** (P90 = 90% probability that the actual value is at least this large)
- Correlation between inputs (e.g. $\phi$ and $S_w$), sensitivity analysis (tornado chart), and the 80/20 rule

### Chapter 2: Material Balance Equation

- Schilthuis general MBE: a zero-dimensional tank model
- **Havlena–Odeh straight-line method**: $F$, $E_o$, $E_g$, $E_{f,w}$
- Reservoir drive mechanisms:
  - Solution gas drive, above and below the bubble point
  - Gas cap drive
  - Natural water drive
  - Compaction drive
- Drive indices and typical recovery factors for each mechanism

### Chapter 3: Single-Phase Gas Reservoirs

- Gas in place by the volumetric method; average reservoir pressure
- Recovery from volumetric (depletion) reservoirs: the **$p/z$ vs. $G_p$ plot**
- Recovery under water drive (typical RF: ~85% depletion, ~65% partial water drive, ~56% full water drive); "outrunning the water"
- Gas MBE with water influx
- Gas equivalent of produced condensate and water
- Gas storage reservoirs; abnormally pressured reservoirs
- Limitations and sources of error

### Chapter 4: Gas Condensate Reservoirs

- Retrograde condensation and the gas-condensate phase envelope
- Initial gas and oil in place (recombined well-stream composition)
- Performance of volumetric reservoirs above and below the dew point
- MBE with the **two-phase z-factor**
- Predicted vs. actual production histories
- Lean gas cycling, water drive, and nitrogen injection for pressure maintenance
- Depletion strategy for gas cap + oil zone systems

### Chapter 5: Undersaturated Oil Reservoirs

- Reservoir fluid composition and sampling
- Volumetric STOIIP and recovery estimates
- MBE above the bubble point: liquid expansion plus rock and water compressibility
- Field case studies: Kelly-Snyder field (Canyon Reef), Gloyd-Mitchell zone (Rodessa field)
- **Effective compressibility** $c_e$, and why including $c_f$ and $c_w$ matters above $p_b$

### Chapter 6: Saturated Oil Reservoirs

- MBE for saturated reservoirs, with or without a gas cap
- Havlena–Odeh straight-line forms for finding $N$ and $m$
- **Flash vs. differential gas liberation**
- Correcting $B_o$ and $R_s$ from differential vaporization and separator tests
- Volatile oil reservoirs
- Maximum efficient rate (MER)

### Chapter 7: Single-Phase Fluid Flow in Reservoirs

- Darcy's law and permeability
- Classifying flow systems: fluid type (incompressible, slightly compressible, compressible), geometry (linear, radial, spherical), and flow regime (steady-state, transient, pseudosteady-state)
- Steady-state radial flow for liquids and gas
- Deriving the **radial diffusivity equation**
- Transient flow: line-source solution, skin factor
- Pseudosteady-state (PSS) flow; gas flow in terms of pseudo-pressure $m(p)$
- Productivity index (PI)
- **Superposition** in space (multiple wells, image wells) and in time (rate changes)

---

## Key Equations Cheat Sheet

> Field units unless stated otherwise. Check every equation against your lecture notes before an exam.

### Volumetrics

$$N = \frac{7758\,A\,h\,\phi\,(1-S_{wi})}{B_{oi}} \quad \text{[STB]} \qquad
G = \frac{43{,}560\,A\,h\,\phi\,(1-S_{wi})}{B_{gi}} \quad \text{[SCF]}$$

$$B_g = 0.02827\,\frac{zT}{p} \quad [\text{ft}^3/\text{SCF}]$$

### Material balance (Havlena–Odeh form)

$$F = N\,E_o + N(1+m)B_{ti}\,E_{f,w} + \frac{N\,m\,B_{ti}}{B_{gi}}\,E_g + W_e$$

where

$$F = N_p\left[B_t + (R_p - R_{si})B_g\right] + W_pB_w - W_I - G_I B_{Ig}$$

$$E_o = B_t - B_{ti}, \qquad E_g = B_g - B_{gi}, \qquad E_{f,w} = \frac{c_wS_{wi} + c_f}{1-S_{wi}}\,\Delta \bar p$$

| Case | Plot | Result |
|------|------|--------|
| Solution gas drive, no water influx | $F$ vs. $E_o$ | slope = $N$ |
| Gas cap, $m$ known | $F$ vs. $E_o + \frac{mB_{ti}}{B_{gi}}E_g$ | slope = $N$ |
| Gas cap, $m$ unknown | $F/E_o$ vs. $E_g/E_o$ | intercept = $N$, slope = $mNB_{ti}/B_{gi}$ |
| Water drive | $F/(E_o+\dots)$ vs. $W_e/(E_o+\dots)$ | intercept = $N$, slope = 1 when the aquifer model is correct |

### Undersaturated oil (above $p_b$)

$$c_e = \frac{c_oS_o + c_wS_{wi} + c_f}{1-S_{wi}}, \qquad N B_{ti}\,c_e\,\Delta\bar p = N_pB_t - W_e + B_wW_p$$

### Gas reservoirs

$$\frac{p}{z} = \frac{p_i}{z_i}\left(1 - \frac{G_p}{G}\right) \qquad \text{(volumetric depletion)}$$

$$G\,(B_g - B_{gi}) + W_e = G_pB_g + W_pB_w \qquad \text{(with water influx)}$$

### Single-phase flow

Steady-state radial flow of a liquid:

$$q = \frac{0.00708\,k\,h\,(p_e - p_w)}{\mu\,B\,\left[\ln(r_e/r_w) + s\right]}$$

Radial diffusivity equation ($t$ in hours):

$$\frac{\partial^2 p}{\partial r^2} + \frac{1}{r}\frac{\partial p}{\partial r} = \frac{\phi\,\mu\,c_t}{0.000264\,k}\,\frac{\partial p}{\partial t}$$

Transient (infinite-acting) drawdown:

$$p_{wf} = p_i - \frac{162.6\,qB\mu}{kh}\left[\log\frac{kt}{\phi\mu c_t r_w^2} - 3.23 + 0.87\,s\right]$$

Pseudosteady-state flow and productivity index:

$$q = \frac{0.00708\,k\,h\,(\bar p - p_{wf})}{\mu B\left[\ln(r_e/r_w) - 0.75 + s\right]}, \qquad J = \frac{q}{\bar p - p_{wf}}$$

---

## Nomenclature and Units

| Symbol | Meaning | Unit |
|--------|---------|------|
| $N$, $G$ | Initial oil / gas in place | STB / SCF |
| $N_p$, $G_p$, $W_p$ | Cumulative oil / gas / water produced | STB / SCF / STB |
| $B_o$, $B_g$, $B_t$, $B_w$ | Formation volume factors (oil, gas, two-phase, water) | rb/STB, rb/SCF or ft³/SCF |
| $R_s$, $R_p$ | Solution GOR, cumulative produced GOR | SCF/STB |
| $m$ | Initial gas cap volume / initial oil zone volume (reservoir conditions) | dimensionless |
| $W_e$ | Cumulative water influx | rb |
| $c_o$, $c_w$, $c_f$, $c_t$ | Compressibilities | psi⁻¹ |
| $k$ | Permeability | mD |
| $\phi$ | Porosity | fraction |
| $S_{wi}$ | Initial water saturation | fraction |
| $s$ | Skin factor | dimensionless |
| $z$ | Gas deviation factor | dimensionless |

---

## How to Study This Course

1. **Learn the phase diagram first (Ch. 1).** Reservoir type decides which MBE terms you keep in Chapters 3 to 6.
2. **Master one general MBE (Ch. 2).** Every later chapter is a special case of it. For each problem, write the full equation and then cross out the terms that don't apply ($m = 0$, $W_e = 0$, $E_{f,w} \approx 0$, and so on).
3. **Always state your assumptions:** volumetric or water drive, above or below $p_b$, whether compressibility is neglected.
4. **Watch units.** $B_g$ in ft³/SCF vs. rb/SCF (1 rb = 5.615 ft³) is the most common exam mistake.
5. **Use straight-line plots as checks.** If a Havlena–Odeh or $p/z$ plot curves, your assumed drive mechanism is probably wrong.
6. **Ch. 7: identify the flow regime first** (steady-state, transient, or PSS), then choose the equation.
7. Redo the in-class examples without looking at the solution before trying new problems.

---

## Progress Checklist

- [ ] Ch. 1: Introduction to Reservoir Engineering
- [ ] Ch. 1b: Monte Carlo Simulation
- [ ] Ch. 2: Material Balance Equation
- [ ] Ch. 3: Single-Phase Gas Reservoirs
- [ ] Ch. 4: Gas Condensate Reservoirs
- [ ] Ch. 5: Undersaturated Oil Reservoirs
- [ ] Ch. 6: Saturated Oil Reservoirs
- [ ] Ch. 7: Single-Phase Fluid Flow in Reservoirs
- [ ] Midterm review
- [ ] Final exam review

---

## References

- Craft, B. C., & Hawkins, M. F. (revised by Terry, R. E. & Rogers, J. B.). *Applied Petroleum Reservoir Engineering*.
- Dake, L. P. *Fundamentals of Reservoir Engineering*. Elsevier.
- Ahmed, T. *Reservoir Engineering Handbook*. Gulf Professional Publishing.
- McCain, W. D. *The Properties of Petroleum Fluids*. PennWell.
- Lecture slides, Reservoir Engineering I, Department of Mining & Petroleum Engineering, Chulalongkorn University.

---

## Contributing

Corrections and extra worked examples are welcome. Open an issue or a pull request. When you add an example, please include:

- the chapter it belongs to
- the given data and assumptions
- a step-by-step solution with units

---

## Disclaimer

This repository holds **personal study notes** for learning purposes. It isn't an official course resource. Lecture slides and textbook content belong to their original authors and aren't redistributed here. Always check formulas and problem setups against the official course materials.
