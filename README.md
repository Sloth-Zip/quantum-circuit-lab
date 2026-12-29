# Quantum Circuit Lab

![tests](https://github.com/Sloth-Zip/quantum-circuit-lab/actions/workflows/tests.yml/badge.svg)

Build quantum circuits by clicking gates onto wires and watch the result update live.

**[Open the live demo](https://sloth-zip.github.io/quantum-circuit-lab/)**

![Preview of Quantum Circuit Lab](https://sloth-zip.github.io/previews/quantum-lab.jpg)

## Features
- 1 to 4 qubits, 10 steps, and the gates H, X, Y, Z, S, T, CNOT, CZ and SWAP
- A state-vector simulator written from scratch in `sim.js`, with no libraries
- A Bloch sphere for every qubit. A dot inside the sphere means the qubit is entangled
- Probability bars coloured by phase, and a 1024-shot measurement histogram
- Example circuits: Bell pair, GHZ state, superposition, Grover search and phase kickback
- A step slider to run the circuit up to any point, undo, and links that save your circuit in the address
- Works with keyboard and screen readers, and on phones

## How it works
The state of `n` qubits is a list of `2^n` complex amplitudes. Each gate updates those amplitudes directly. The chance of an outcome is the squared size of its amplitude. A qubit's Bloch vector comes from its reduced density matrix, and its length drops below 1 when the qubit is entangled with the others.

## Tests
```
node tests.js
```
Checks include normalisation of every example, Grover search finding the marked answer with probability 1, the Bell pair giving only `00` and `11`, and gate identities such as `HZH = X` and `T^8 = I`.

## Files
| File | Purpose |
|---|---|
| `sim.js` | Simulator: gates, state vector, Bloch vectors, sampling, example circuits |
| `app.js` | Interface and sharing links |
| `tests.js` | Simulator tests |

## Themes

Midnight or deep emerald, from the dots at the top of the page. Tap empty space for a splash.
