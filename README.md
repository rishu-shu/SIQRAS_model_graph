# Stability and Control of Malware Propagation: A SIQRAS-Based Mathematical Model

An epidemiological approach to modeling, analyzing, and simulating the spread and control of computer viruses and ransomware across a network. This repository contains the theoretical mathematical formulation, stability analysis, and an interactive Python simulation featuring a real-world **WannaCry** ransomware preset.

## Problem Statement & Objectives

Traditional cybersecurity tools often act reactively *after* an infection has already compromised a network, leading to massive financial and data losses. By adapting compartmental modeling from epidemiology, this project provides a proactive framework to predict, analyze, and control malware outbreaks.

**Key Objectives:**

* **Mathematical Modeling:** Formulate malware propagation using a five-compartment differential equation system (**SIQRAS**).
* **Mitigation Analysis:** Study the dynamic effects of preventive patching, antivirus cleaning, and network quarantine (isolation).
* **Real-World Validation:** Simulate the rapid outbreak dynamics of the **WannaCry ransomware attack**.
* **Interactive Visualization:** Provide real-time graphical simulations using dynamic parameter sliders.

## The SIQRAS Compartment Model

The total number of computer systems ($T$) in a closed network is divided into five distinct compartments:

| Symbol | Compartment | Cybersecurity Interpretation | 
| ----- | ----- | ----- | 
| $S$ | **Susceptible** | Unpatched, vulnerable systems at risk of infection. | 
| $I$ | **Infected** | Systems actively compromised by malware and capable of spreading it. | 
| $Q$ | **Quarantined** | Infected machines isolated from the network to prevent further spread. | 
| $R$ | **Recovered** | Systems cleaned of malware, though subject to temporary immunity loss. | 
| $A$ | **Antidotal** | Systems fully protected via updated antivirus software or security patches. | 

### Governing Differential Equations

Assuming a constant network size during rapid outbreak propagation (influx rate $N = 0$ and device obsolescence rate $\mu = 0$), the system dynamics are governed by:

$$
\frac{dS}{dt} = -\beta S I - \alpha_{SA} S A + \sigma R
$$

$$
\frac{dI}{dt} = \beta S I - \alpha_{IA} I A - (\epsilon + \gamma) I
$$

$$
\frac{dQ}{dt} = \gamma I - (\phi + \delta) Q
$$

$$
\frac{dR}{dt} = \delta Q - \sigma R + \epsilon I
$$

$$
\frac{dA}{dt} = \alpha_{IA} I A + \alpha_{SA} S A
$$

### Model Parameters

| Parameter | Description | Default Value | Role in Simulation | 
| ----- | ----- | ----- | ----- | 
| $\beta$ | Malware infection rate via contact | `0.01` | **Interactive Slider** | 
| $\gamma$ | Quarantine/isolation rate of infected nodes | `0.05` | **Interactive Slider** | 
| $\alpha_{SA}$ | Preventive patching rate ($S \rightarrow A$) | `0.01` | **Interactive Slider** | 
| $\alpha_{IA}$ | Antivirus cleaning rate ($I \rightarrow A$) | `0.02` | **Interactive Slider** | 
| $\delta$ | Recovery rate from quarantine ($Q \rightarrow R$) | `0.10` | Fixed Parameter | 
| $\epsilon$ | Direct recovery rate from infection ($I \rightarrow R$) | `0.03` | Fixed Parameter | 
| $\sigma$ | Loss of immunity rate ($R \rightarrow S$) | `0.01` | Fixed Parameter | 
| $\phi$ | Quarantine failure rate | `0.02` | Fixed Parameter | 

## Mathematical & Stability Insights

* **Law of Mass Action:** Contact-driven transitions ($\beta SI$, $\alpha_{SA}SA$, $\alpha_{IA}IA$) depend on the interaction between two compartments, whereas independent transitions ($\gamma I$, $\delta Q$, $\sigma R$) follow linear kinetics.
* **Malware-Free Equilibrium ($P_1$):** Setting all derivatives to zero yields the asymptotically stable equilibrium $P_1 = (0, 0, 0, 0, T)$, where all systems eventually transition to the protected Antidotal ($A$) state.
* **Outbreak Threshold:** Infection grows rapidly when the contact infection rate dominates removal, recovery, and antivirus intervention:

$$
\beta S > (\epsilon + \gamma + \alpha_{IA})
$$

* **Numerical Integration:** The Python simulation solves the system using the **Euler Forward Method** with a step size of $\Delta t = 0.1$ over $T = 50$ time units.

## Interactive Simulation & Features

### Live Web Demo

Explore the interactive model directly in your browser:

[SIQRAS Interactive Model Graph](https://rishu-shu.github.io/SIQRAS_model_graph/graph_simulation.html)

### Local Python Script Features

1. **Real-Time Parameter Sliders:** Adjust $\beta$, $\gamma$, $\alpha_{SA}$, and $\alpha_{IA}$ on the fly to observe how early patching or aggressive quarantine flattens the infection curve.
2. **WannaCry Preset Button:** One-click simulation modeling the May 2017 WannaCry ransomware outbreak characteristics:
   * **Very High Infection Rate:** $\beta = 0.025$
   * **Delayed Quarantine:** $\gamma = 0.04$
   * **Weak Early Patching:** $\alpha_{SA} = 0.005$
   * **Slow Antivirus Cleanup:** $\alpha_{IA} = 0.01$

## Getting Started

### Prerequisites

Ensure you have Python 3 installed along with `numpy` and `matplotlib`:

```
pip install numpy matplotlib
```

### Running the Simulation

1. Clone this repository:

   ```
   git clone https://github.com/rishu-shu/SIQRAS-model.git
   cd SIQRAS-model
   ```

2. Run the Python script:

   ```
   python graph.py
   ```

## Repository Contents

* **`graph.py`** — Interactive Python script using `NumPy` and `Matplotlib` widgets.
* **`graph_simulation.py`** — Interactive HTML script for viewing graph on browser.
* **`pdf exib (1).pdf`** — Full project report containing derivations, Jacobian linearization, stability proofs, and code breakdowns.
* **`README.md`** — Project overview and documentation.
