# PrototypeQuantumClassicalHybrid
This contains the code for solving the multi-country catastrophe risk for the ADB quantum challenge.

# ADB Multi-Country Catastrophe Bond Pricing via QSVT & LCU

Quantum Linear Systems Algorithm (QLSA) prototype and resource estimation for pricing the Asian Development Bank (ADB) multi-peril, multi-country catastrophe bond (Kyrgyz Republic & Tajikistan earthquake + precipitation perils) using **Quantum Singular Value Transformation (QSVT)** and **Linear Combination of Unitaries (LCU)** block-encoding.

---

## Overview

The solver models the joint earthquake continuous-time Markov chain (CTMC) over a 25-state cumulative payout grid $(a, b) \in \{0, 1, 2, 3, 4\}^2$ discretized via $N_t$ forward-Euler time steps into a space-time linear system $\mathcal{A}x = b$.

* **Hermitian Dilation & LCU:** Embeds $\mathcal{A}$ into $\tilde{\mathcal{A}} = \begin{pmatrix} 0 & \mathcal{A} \\ \mathcal{A}^\dagger & 0 \end{pmatrix}$ and constructs the 2-term unitary block-encoding $\frac{1}{2}(\hat{U}_+ + \hat{U}_-) = \tilde{\mathcal{A}}/\alpha$, where $\hat{U}_\pm = \tilde{\mathcal{A}}/\alpha \pm i\sqrt{\mathbf{1} - (\tilde{\mathcal{A}}/\alpha)^2}$.
* **QSVT Inversion:** Approximates $f(x) \propto x^{-1}$ on $[-1, -1/\kappa] \cup [1/\kappa, 1]$ using an odd-degree Chebyshev polynomial with relative-error weighting and boundedness rescaling ($\max_{x \in [-1,1]} \vert{}P(x)\vert{} \le 0.95$).
* **Full 3-Year Portfolio Valuation:** Combines the QSVT 1-year earthquake distribution with the 4 binary precipitation states $(r_1, r_2) \in \{0,1\}^2$ (100 annual states) and performs 3-year capped term convolution across all five ADB benchmark scenarios (`adb-base`, `adb-independent`, `adb-common-shock`, `adb-rain-stress`, and `adb-rain-cover`).

---


## Environment & Requirements

* **Python:** `3.10+` (tested on Python `3.11` / `3.12`)
* **Core Dependencies:**
  * `numpy >= 1.26.0`
  * `scipy >= 1.11.0`
  * `matplotlib >= 3.8.0` (for circuit diagram generation)
  * `qiskit >= 1.0.0` *(optional — only required if running the Qiskit circuit drawer)*

## Use of AI

The code were drafted by Claude (Anthropic) and gemini with the guidance of the authors

### Installation

```bash
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>

# Create and activate a virtual environment (recommended)
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# Install required packages
pip install -r requirements.txt

