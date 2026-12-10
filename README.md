# OpenPGP En Garde: Attacking OpenPGP's CFB Mode

A Python implementation of the attack from Serge Mister and Robert Zuccherato,
[*An Attack on CFB Mode Encryption As Used By OpenPGP*](https://eprint.iacr.org/2005/033.pdf).

## The idea

OpenPGP encrypts with its own variant of CFB mode. It repeats two bytes of the random
prefix so that whoever decrypts can quickly check whether the key is correct.

That quick check leaks information. If an attacker can learn whether a modified ciphertext
passes the check (an "oracle"), they can recover plaintext without the key:

1. Knowing just 2 bytes of plaintext in one block, recover 2 bytes of `E_k(0)` using at most 2<sup>16</sup> oracle queries.
2. Use those bytes to recover the **first 2 bytes of every plaintext block**, again with at most 2<sup>16</sup> queries per block.

## Results

Tested on a 791-byte text file encrypted with AES-128 in OpenPGP CFB mode:

- The recovered bytes of `E_k(0)` match the true values (`171, 10`).
- The first 2 bytes of **all 49 blocks** were recovered with **0 errors**.

| Block | Recovered | Original |
|------:|:---------:|:--------:|
| 1     | `Vi`      | `Vi`     |
| 2     | `nl`      | `nl`     |
| 3     | `ai`      | `ai`     |
| 4     | `e `      | `e `     |
| 5     | `an`      | `an`     |
| …     | …         | …        |

## A note on the paper

In the general case, where the attacker knows the first two bytes of block *i* instead of
block 1, the original paper uses `E_k(C_i)` where it should use `E_k(C_{i+2})`.
This implementation follows the corrected version of the paper, published in
[this book chapter](https://link.springer.com/chapter/10.1007/11693383_4) (page 87).

## Running it

Open `CIE_582_Sandra_Bonus.ipynb` in Google Colab and run all cells. It needs:

- [Sandra](https://pypi.org/project/Sandra/) 0.0.18 (provides the OpenPGP CFB mode)
- pycryptodome
- gdown
- pandas
