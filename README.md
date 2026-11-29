# Quantum codes

This is a research repository on exact parameters of binary quantum error-correcting codes. We record constructions, upper bounds, and the evidence for each separately. The first target is one parameter cell; the broader search for optimal codes remains open.

## First result: the binary CSS [[19,3]] cell

The maximum minimum distance of a binary Calderbank–Shor–Steane (CSS) code on **19 physical qubits** encoding **3 logical qubits** is **4**. Distance-four examples were already known. The main result here is the exclusion of every such CSS code of distance at least five, including degenerate codes, without assumptions on the weights of the checks or the symmetry of the code. This is not an upper bound on the broader class of binary stabilizer codes.

### What the two bounds use

- **Construction.** The two binary check matrices are orthogonal, have rank eight each, and admit generators of weight five. Exact enumeration gives both logical distances equal to four. A known shortened Golay code is a positive control; a deliberately corrupted matrix is a negative control.
- **Upper bound.** Suppose that both logical distances are at least five. Exact integer feasibility certificates reduce to check ranks eight and eight and force weight-four checks in the two sectors to share their support. Shortening at a coordinate in that support forces another weight-four check avoiding the coordinate, giving a contradiction. Two independently implemented checkers replayed the thirteen certificates.
- **Consequence.** A binary CSS phantom code encoding three logical qubits with distance at least five needs at least twenty physical qubits. This does not construct a twenty-qubit code or determine the exact optimum for the phantom subclass.

### Definitions and verification

Let \(C_X,C_Z\subseteq\mathbb F_2^{19}\) be the row spaces of the two check matrices, with \(C_X\subseteq C_Z^\perp\). The number of encoded qubits is \(19-\dim C_X-\dim C_Z\). The two distances are the minimum Hamming weights in \(C_Z^\perp\setminus C_X\) and \(C_X^\perp\setminus C_Z\), respectively; the code distance is their minimum.

This README records the theorem and proof outline. The complete derivation, check matrices, integer certificates, and replay programs are not yet in this repository. The result is computer-assisted and has not been externally reviewed. Historical priority for the CSS upper bound has not been established.

### References

- [Koh et al., *Entangling logical qubits without physical operations*, Table 7](https://arxiv.org/html/2601.20927v1#S9): the CSS and CSS phantom parameter tables.
- [*Qubit CSS codes with Universal Transversal Gates*, Table 3](https://arxiv.org/html/2610.06730v1#Sx1.T3): earlier distance-four CSS examples.
- [Grassl's table, 19 qubits and three logical qubits](https://www.codetables.de/QECC.php?q=4&n=19&k=3): bounds in the separate, broader binary stabilizer class.
