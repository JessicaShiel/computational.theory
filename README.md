# Computational Theory

My work for the Computational Theory module assessment. The notebook `problems.ipynb`
implements the SHA-256 hash function from scratch in Python, one step at a time, following the
[Secure Hash Standard (FIPS 180-4)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf).
The finished `sha256()` function is tested against Python's built-in `hashlib`.

## Module Learning Outcomes
1. Identify difficult computational problems in everyday computing.
2. Define the common models of computation.
3. Design computer programs using a variety of computational paradigms.
4. Analyze the complexity of an algorithm.


## Repository contents

| File or folder | Description |
|---|---|
| `problems.ipynb` | The main notebook, with all six problems |
| `requirements.txt` | The Python packages needed to run the notebook |
| `AGENTS.md` | Instructions for AI coding tools, supplied with the assessment |
| `data/` | Folder for data files (none are needed for this notebook) |
| `img/` | Folder for images and diagrams |

## Setup Instructions
1. Clone the repository:
   git clone https://github.com/JessicaShiel/computational.theory.git

2. Move into the project folder:
    cd computational.theory

3. Install the required packages:
    pip install -r requirements.txt

4. Launch the notebook:
    jupyter notebook problems.ipynb
    OR python -m notebook


## Requirements

All packages needed to run this notebook are listed in `requirements.txt`


## The problems

1. Representing SHA-256 data: choosing Python types for words, messages, blocks and the hash value.
2. SHA-256 bitwise operations: Ch, Maj and the four Σ and σ functions, using NumPy.
3. Generating the SHA-256 constants: the 64 round constants from cube roots of the first 64 primes.
4. Padding and parsing messages: a generator that pads a message and yields its 512-bit blocks.
5. The SHA-256 compression function: the message schedule, the 64 rounds, and how they fit together.
6. Complete SHA-256: a `sha256()` function, tested against `hashlib.sha256`.

## References

The main source is [FIPS 180-4](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf),
published by NIST. Each problem in the notebook ends with its own list of references.
