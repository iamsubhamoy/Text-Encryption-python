# Text-Encryption-python
# Text Encryption & Decryption in Python

This project allows you to encrypt and decrypt text using three popular algorithms: AES, DES, and RSA.

## Features
- Encrypt and decrypt text using AES (Advanced Encryption Standard)
- Encrypt and decrypt text using DES (Data Encryption Standard)
- Encrypt and decrypt text using RSA (Rivest-Shamir-Adleman)
- Easy-to-use command line interface for choosing the algorithm and input text

## Requirements
- Python 3.13.7 or above
- PyCryptodome library (`pip install pycryptodome`)

## How to Run
1. Clone this repo:
   
   git clone https://github.com/iamsubhamoy/text-encryption-python.git
   
2. Navigate inside the folder:
   
   cd text-encryption-python
   
3. Install dependencies:
   
   pip install pycryptodome
   
4. Run the program:
   
   python main.py
   
5. Follow the prompts to encrypt or decrypt text.

## Code Overview
- AES and DES use symmetric key encryption with random keys generated each time.
- RSA uses a public-private key pair for asymmetric encryption.
- Padding is handled with the `pad` and `unpad` utility functions for block ciphers.
---

Feel free to contribute or raise issues!

