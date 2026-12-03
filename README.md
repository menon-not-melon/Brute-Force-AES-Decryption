# Brute-Force-AES-Decryption

Python tools for completing Task 1.1 of an ICS lab. The project demonstrates two decryption stages: brute-forcing a shortened AES key and then breaking a monoalphabetic substitution cipher.

## Overview

The repository contains a staged cryptanalysis workflow:

1. **AES brute force** — tests every 16-bit prefix for an AES-128 key while keeping the remaining 14 bytes as zeros.
2. **Substitution cipher analysis** — uses English letter-frequency data and hill climbing to recover the monoalphabetic substitution key.

Both scripts are designed to run locally and write their recovered keys and plaintext to files in the repository directory.

## Requirements

- Python 3.9 or later
- PyCryptodome

Install the dependency with:

```bash
pip install pycryptodome
```

The monoalphabetic substitution script also expects the lab `Resources` directory to contain:

- `ngram_score.py`
- `english_quadgrams.txt`

This directory should be placed alongside `Lab 01` according to the lab layout.

## Input files

| File | Purpose |
| --- | --- |
| `Subst-Rijndael.crypt` | AES-CBC ciphertext, with the IV stored in the first block |
| `Subst.txt` | Monoalphabetic ciphertext recovered from the AES stage |
| `Resources/ngram_score.py` | Quadgram scorer supplied with the lab |
| `Resources/english_quadgrams.txt` | English quadgram frequency data |

## Usage

### 1. Recover the AES key

```bash
python bruteforce_aes.py
```

The script tries every two-byte key prefix from `0000` through `ffff`, constructs a key as `prefix + 14 zero bytes`, and decrypts the input in AES-CBC mode.

It selects the candidate with the lowest Shannon entropy because valid substitution ciphertext should be less random than incorrect AES decryptions. The script creates:

- `aes.key` — recovered AES key as hexadecimal text
- `Subst.txt` — decrypted monoalphabetic ciphertext

A valid AES key in this lab is 32 hexadecimal characters because it represents a 16-byte AES-128 key.

### 2. Recover the substitution key

```bash
python break_monoalphabetic.py
```

This script initializes a candidate key by matching ciphertext-letter frequencies to common English frequencies. It then uses English quadgram scoring and repeated hill-climbing restarts to improve the key.

It creates:

- `subst.key` — plaintext-to-ciphertext substitution alphabet
- `Subst.decoded.txt` — recovered plaintext

The random number generator is seeded for reproducible results.

## How it works

### AES stage

- Reads the 16-byte IV from the start of `Subst-Rijndael.crypt`.
- Decrypts the remaining ciphertext with AES-128 in CBC mode.
- Searches all 65,536 possible two-byte prefixes.
- Uses byte entropy to rank decrypted candidates.
- Removes valid PKCS#7 padding when it is present.

### Substitution stage

- Builds an initial cipher-to-plaintext mapping from letter frequencies.
- Scores candidates using English quadgrams.
- Swaps pairs of mapping values to search for higher-scoring keys.
- Repeats the search from multiple perturbed starting positions.
- Saves the highest-scoring key and plaintext found.

## Educational use

This project is intended for authorized lab work and study of brute-force cryptanalysis. AES-128 with a full random key should not be treated as practically brute-forceable; this exercise intentionally restricts the unknown key prefix to only 16 bits.

## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for details.
