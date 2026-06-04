# DES Encryption Algorithm — C++ Implementation

## Overview

This project implements the **Data Encryption Standard (DES)** block cipher from scratch in C++. It includes both encryption and decryption using a 16-round Feistel network and manually implemented DES components such as permutations, S-boxes, and key scheduling.

## Features

* DES encryption and decryption
* 16-round Feistel structure
* Key generation using PC-1 and PC-2
* Initial and Final Permutations (IP/FP)
* E-Box expansion, S-Box substitution, and P-Box permutation
* PKCS#7 padding support
* Multi-block plaintext processing
* Pure C++ implementation with no external libraries

## Project Structure

```text
DES/
├── main.cpp
├── des_encryption.cpp
├── des_decryption.cpp
└── des.h
```

## Usage

```cpp
const unsigned char* plaintext = (const unsigned char*)"Hello World!";
const unsigned char* key = (const unsigned char*)"MYSECRET";

uint64_t* encrypted = des_encrypt(plaintext, key);
unsigned char* decrypted = des_decrypt(encrypted, key);
```

## Notes

* Key length must be exactly 8 bytes.
* DES uses a 56-bit effective key.
* Implemented in ECB mode for educational purposes.
* Intended for learning cryptography concepts, not production security.

## Author

Cryptography study project implementing DES from the official specification without external cryptographic libraries.
