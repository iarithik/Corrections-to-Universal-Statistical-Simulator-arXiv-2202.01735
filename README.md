# Corrections to "Universal Statistical Simulator" (arXiv:2202.01735v1)

**Original Paper:** *Universal Statistical Simulator* — Mark Carney and Ben Varcoe  
**Notebook Author:** Rithik Rai  
**arXiv:** [2202.01735v1](https://arxiv.org/abs/2202.01735v1)

---

## Overview

This repository documents mathematical, structural, and algebraic corrections to the preprint *Universal Statistical Simulator* (arXiv:2202.01735v1), which proposes a quantum circuit algorithm for simulating a Galton Board (Quantum Galton Board, QGB). While the algorithm is broadly valid and the simulation results are reproducible, the manuscript contains several errors in its exact state derivations, gate complexity formulas, and mechanistic explanations of the quantum circuit.

The corrections are derived from a close reading of the paper, rigorous step-by-step state vector tracing, and verification against the authors' own OpenQASM code provided in the appendices.

---

## Summary of Corrections

### 1. Inaccurate Description of the Inverted CNOT (Page 4)

**Author's claim:** The inverted CNOT (10th gate column, Figure 4) "returns the control qubit probability to 50%."

**Correction:** This is mechanistically incorrect. The inverted CNOT completely uncomputes the entanglement between the control qubit q₀ and the target qubit, forcing q₀ into a deterministic |1⟩ state (100% probability). It is the *subsequent* Hadamard gate that returns the control qubit to a 50% superposition. The inverted CNOT serves to disentangle and stabilize the control qubit, not to randomize it.

---

### 2. Fundamental Error in the Biased Peg State Vector (Equation 2, Page 9)

**Author's claim:** The state of the biased quantum peg is:

$$|q_3 q_2 q_1 q_0\rangle = (|001 R_\theta\rangle + |100\overline{R_\theta}\rangle)$$

This notation implies q₀ remains in a superposition, resulting in a four-term state vector.

**Correction:** Rigorous state tracing through the circuit (Figure 8) proves that q₀ is forced into a deterministic |1⟩ state, yielding only two terms:

$$|\psi_{\text{final}}\rangle = \cos\!\left(\frac{\theta}{2}\right)|1001\rangle - i\sin\!\left(\frac{\theta}{2}\right)|0011\rangle$$

Step-by-step derivation:
1. After Rx(θ) on q₀ and X on q₂: `cos(θ/2)|0100⟩ − i·sin(θ/2)|0101⟩`
2. After CSWAP(q₀; q₁, q₂): `cos(θ/2)|0100⟩ − i·sin(θ/2)|0011⟩`
3. After inverted CNOT (control q₂, target q₀): q₀ = |1⟩ in **both** branches → `cos(θ/2)|0101⟩ − i·sin(θ/2)|0011⟩`
4. After CSWAP(q₀; q₂, q₃): `cos(θ/2)|1001⟩ − i·sin(θ/2)|0011⟩`

Equation 2 is physically and mathematically invalid for this circuit.

---

### 3. Contradiction in Gate Complexity Bookkeeping (Section 5.3, Page 10)

**Author's claim:** Setting the bias requires "5 gates per peg," listing RESET and Rx(θ) as part of this per-peg cost.

**Correction:** This contradicts both the preamble of the same section ("per peg *row* bias") and the OpenQASM code in Appendix B, where `reset q[0]; rx(...) q[0];` appears exactly once per *row* (4 times for a 4-level board), not once per peg (~10 times for a 4-level board). RESET and Rx(θ) are row-level operations scaling as O(n), not O(n²). The authors' description significantly misrepresents the asymptotic gate cost.

---

### 4. Algebraic Errors in Total Gate Count Formulas (Pages 6 & 12)

#### 4a. Unbiased QGB formula (Page 6)

**Author's claim:** Formula `2n² + 5n + 2` evaluates to 76 gates for n = 5.

**Correction:** `2(25) + 5(5) + 2 = 77`, not 76. Furthermore, the formula overcounts RESET gates: the first level uses the naturally initialized |0⟩ state, requiring only n−1 RESETs (not n). The corrected formula is:

$$2n^2 + 5n + 1$$

which correctly evaluates to 76 for n = 5.

#### 4b. Fine-grained biased QGB formula (Page 12)

**Author's claim:**

$$1 + 5\!\left(\frac{n^2+n}{2}\right) + \left(\frac{(n-1)^2+(n-1)}{2}\right) + n = 3n^2 + 3n + 1$$

**Correction:** The text explicitly states that for row *i*, "(i−1)-many CNOT **and** RESET gates" are needed — two distinct gates per correction. The summation Σ(i−1) must be multiplied by 2. The corrected formula is:

$$1 + 5\!\left(\frac{n^2+n}{2}\right) + 2\cdot\left(\frac{(n-1)^2+(n-1)}{2}\right) + n = \frac{7n^2}{2} + \frac{5n}{2} + 1$$

Verified algebraically using SymPy (see notebook).

---

## Additional Notes (from close reading)

- **Transpiled gate count (Figure 14):** The paper states the 5-gate peg circuit "has now become 64 gates" after transpilation. A recount suggests the figure should be 66 (63 circuit gates + 3 measurements), not 64.
- **Per-peg gate count (Section 3.4):** The basic peg module (Figure 3), excluding the H gate counted separately, contains 3 gates: two CSWAPs and one inverted CNOT. The formula's use of 4 gates per peg conflates the inter-peg corrective CNOT with the peg itself, which is inconsistent with the fine-grained accounting in Section 7.

---

## Files

- `Corrections to Universal Statistical Simulator.ipynb` — Full corrections notebook with derivations and SymPy verification

---

## Citation

If referencing the original paper:

> M. Carney and B. Varcoe, "Universal Statistical Simulator," arXiv:2202.01735v1 [quant-ph], Feb. 2022.
