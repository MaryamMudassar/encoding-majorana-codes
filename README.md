# Encoding Majorana codes

Companion notebooks for Chapter 3 of Maryam Mudassar’s thesis and the paper *Encoding Majorana codes*.

- [With auxiliary modes](Majorana_codes.ipynb) implements the Gaussian-elimination construction with an auxiliary fermionic mode. Examples include the Kitaev chain, the twelve-Majorana code, and a Majorana Reed–Muller code.
- [Without auxiliary modes](Majorana_codes_ancilla_free.ipynb) implements the ancilla-free construction. Examples include the Kitaev chain, the twelve-Majorana code, and a Majorana color code.

The notebooks represent Majorana stabilizer supports as columns of binary matrices. Each decoding routine returns the reduced support matrix, the gate list, and the binary decoding transformation. Run the cells in order to reproduce the examples.

## Run locally

Tested with Python 3.13 and NumPy 2.4.6.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab
```

## Citation

Maryam Mudassar, Riley W. Chien, and Daniel Gottesman. *Encoding Majorana codes*. Physical Review A **110**, 032430 (2024). [DOI](https://doi.org/10.1103/PhysRevA.110.032430).
