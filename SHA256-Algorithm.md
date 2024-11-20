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
Exclusive or performs logic operation defined in the table below (detailed for 1-bit only)
|A|B| A XOR B|
|--------|--------|--------|
|1|0|1|
|1|1|0|
|0|0|0|
|0|1|1|

# Constants

Two sets of constant constructed from prime number roots are used. For embedded applications, the best practice is to hard code these constants. Array of 64 prime numbers can be easily obtained with the **_get_prime()_** function from sha256 library.


## H constants
Array of 8 elements H[8] cointains first 32-bits of a fractional part of square roots of first 8 prime numbers

## K constants 
Array of 64 elements K[64] cointains first 32-bits of a fractional part of cube roots of first 64 prime numbers

# Implementation

Firstly, message schedule array **W[64]** of unsigned 32 bit integers is created. The first 16 elements of the array are filled with the message to hash (512-bit/(32-bit) = 16).

To compute remaining element of array **W**, namely **W[16..63]**, two helper variables **s0** and **s1** are implemented as

**s0 = (W[i] rightrotate 7) XOR (W[i] rightrotate 18) XOR (W[i] rightshift 3)**

**s1 = (W[i+14] rightrotate 17) XOR (W[i+14] rightrotate 19) XOR (W[i+14] rightshift 10)**,

where **i** ranges from 0 to 48.

![](https://github.com/sima997/BitcoinMiner/blob/sha256-c-dev/Doc/img/s0_and_s1.svg)

Algorithm then compute remaining elements in 48 steps as

**W[i+16] = W[i] + s0 + W[i+9] + s1**,
where **i** ranges from 0 to 48.

Eight working variables **a**,**b**,**c**,**d**,**e**,**f**,**g**,**h** are introduce and initialized to a constant **H**


```
a = H[0]
b = H[1]
c = H[2]
d = H[3]
e = H[4]
f = H[5]
g = H[6]
h = H[7] 
```

Aditional 4 functions are introduced for future calculations

**E0 = (W[i] rightrotate 2) XOR (W[i] rightrotate 13) XOR (W[i] rightrotate 22)**

**E1 = (W[i] rightrotate 6) XOR (W[i] rightrotate 11) XOR (W[i] rightrotate 25)**

![](https://github.com/sima997/BitcoinMiner/blob/sha256-c-dev/Doc/img/E0_and_E1.svg)

**Majority = (a AND b) XOR (a AND c) XOR (b AND c)**

**Choice = (e AND f) XOR ((NOT e) AND g)**

**Temp1 = h + E1 + Choice + K[i] + W[i]**

**Temp2 = E0 + Majority**

Variables **a** to **h** are updated based on following scheme


![](https://github.com/sima997/BitcoinMiner/blob/sha256-c-dev/Doc/img/WorkingVariableUpdateFlowChart.svg)

After 64 steps, hash array is updated as follows
```
H[0] = H[0] + a
H[1] = H[1] + b
H[2] = H[2] + c
H[3] = H[3] + d
H[4] = H[4] + e
H[5] = H[5] + f
H[6] = H[6] + g
H[7] = H[7] + h
```

Once original message requires more than one block, whole process is repeated.

### Final output
The final output of sha256 hashing algorithm is 256-bit long number constructed as
```
Hash = {H[0],H[1],H[2],H[3],H[4],H[5],H[6],H[7]}
```