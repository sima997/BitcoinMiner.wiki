# Description

Main task to execute by every bitcoin miner is SHA256 hashing algorithm. For proof of concept, algorithm was implemented in C. This implementation will serve as basline for fpga design. Detailed description is available on [Wikipedia](https://en.wikipedia.org/wiki/Secure_Hash_Algorithms).

Main concepts of the sha256 algorithm that needs to be considered:
* Algorithm uses 512-bit long data to hash
* Whenever message is longer than 512-bits, multiple blocks are hashed
* Last block uses special padding (embedd "1" at the end of the input message, last 64-bits marks message original length)

# Operations

The algorith uses 3 main operations
## Right rotation
Right rotation rotates data by n bits

**data >> n) | (data << (UINT32_BITS - n)**

## Right shift
Right shift operation shifts data to the right by n bits

**data >> n**

## XOR

# Implementation

Firstly, message schedule array **W[64]** of unsigned 32 bit integers is created. The first 16 elements of the array are filled with the message to hash (512-bit/(4*8-bit) = 16)