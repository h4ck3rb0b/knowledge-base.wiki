# Diffie-Hellman Key Exchange

The Diffie-Hellman Key Exchange (DH) is a method of securely exchanging
cryptographic keys over a public channel.

## Algorithm
1. Alice and Bob publicly agree to use `p = 23` and `g = 5`.
2. Alice secretly chooses `a = 4`, then sends Bob `A = g^a mod p`, i.e. `A = 5^4 mod 23 = 4`
3. Bob secretly chooses `b = 3`, then sends Alice `B = g^b mod p`, i.e. `B = 5^3 mod 23 = 10`
4. Alice computes `s = B^a mod p = 18` and Bob computes `s = A^b mod p = 18`.

`p`, `g`, `A`, `B` is sent in the clear and `a`, `b` is kept secret. Both parties
arrive at the same secret, `s`.

Note that this can work with anything that has multiplication in it, e.g.
elliptic curves.

## Breaking
The difficulty of breaking this lies in the difficulty of computing the disrete
logarithm.

## Vulnerabilities
- If the channel can be MITM'd, the malicious party may choose to send `A = p`
  and `B = p` instead, hence having `a = b = 1`. https://cryptopals.com/sets/5/challenges/34
- If `g` can be set, one can break it by setting `g = 1, 0, -1`. https://cryptopals.com/sets/5/challenges/35

# The Discrete Logarithm Problem

Given `a`, `k`, and `n`, find `b` such that `k ** b = a (mod n)`.

This is called discrete log because it is as if you are taking the logarithm of
a with base k.

## Algorithms

No efficient algorithm is known in general. This is the basis of the difficulty
of Diffie-Hellman.

Some efficient algorithms that are better than brute-force:
- [Baby-step giant-step](https://en.wikipedia.org/wiki/Baby-step_giant-step)
- [Pollard rho](https://en.wikipedia.org/wiki/Pollard%27s_rho_algorithm_for_logarithms)
- [Pollig-Hellman](https://en.wikipedia.org/wiki/Pohlig%E2%80%93Hellman_algorithm),
  useful if n is a prime power

# AES

AES (Advanced Encryption Standard) is a symmetric encryption algorithm.

AES by itself only accepts a block of 128 bits (16 bytes). If AES were to
operate on a plaintext of arbitrary length, it needs to
- pad the plaintext so that it becomes a multiple of 16 bytes
- split the plaintext into blocks of 16 bytes

Typically, the padding function used is
[PKCS-7](https://en.wikipedia.org/wiki/Padding_(cryptography)#PKCS%235_and_PKCS%237).

The way AES operates on its bytes depend on the operation mode.

## ECB
Just encrypt separate blocks normally.

![ECB](https://upload.wikimedia.org/wikipedia/commons/e/e6/ECB_decryption.svg)

### Attacks
If the string to be encrypted is (controlled || unknown_string) where || is the
concat function, we can manipulate `controlled` to decrypt the unknown string.
https://cryptopals.com/sets/2/challenges/12

In addition, we can also encrypt any plaintext we want this way. https://cryptopals.com/sets/2/challenges/13

## CBC
Before encrypting a certain block, xor it with the previous ciphertext.

Requires an initial value.

![CBC encryption](https://upload.wikimedia.org/wikipedia/commons/8/80/CBC_encryption.svg)
![CBC decryption](https://upload.wikimedia.org/wikipedia/commons/2/2a/CBC_decryption.svg)

### Attacks
Padding oracle. See the relevant article.

## CTR
Encrypt (nonce || counter), then xor with plaintext.

Requires a nonce (initial value) and a counter function (usually just increment).

![CTR encryption](https://upload.wikimedia.org/wikipedia/commons/4/4d/CTR_encryption_2.svg)
![CTR decryption](https://upload.wikimedia.org/wikipedia/commons/3/3c/CTR_decryption_2.svg)

### Attacks
If the nonce and counter is fixed, this encryption degenerates to just xor with
a unknown key. https://cryptopals.com/sets/3/challenges/19 https://cryptopals.com/sets/3/challenges/20

# The Padding Oracle Attack

The padding oracle attack is possibly the most well-known attack in block cipher
cryptography. It attacks AES-CBC with PKCS-7 padding.

This is achievable if there is a way to differentiate those with bad padding and
those that are not.

[This article](https://robertheaton.com/2013/07/29/padding-oracle-attack/) gives
a good overview of the attack.

Implementation hints from Cryptopals:
> The fundamental insight behind this attack is that the byte 01h is valid
> padding, and occur in 1/256 trials of "randomized" plaintexts produced by
> decrypting a tampered ciphertext.
>
> 02h in isolation is not valid padding.
>
> 02h 02h is valid padding, but is much less likely to occur randomly than 01h.
>
> 03h 03h 03h is even less likely.
>
> So you can assume that if you corrupt a decryption AND it had valid padding,
> you know what that padding byte is.
>
> It is easy to get tripped up on the fact that CBC plaintexts are "padded".
> Padding oracles have nothing to do with the actual padding on a CBC
> plaintext. It's an attack that targets a specific bit of code that handles
> decryption. You can mount a padding oracle on any CBC block, whether it's
> padded or not.

# Classical ciphers

Basically, old and simple ciphers. Just use https://www.dcode.fr/en.

- Caesar cipher (shift letters)
- Substitution cipher (change letters by others)
- Vinegere cipher (shift letters according to position)

# GMP

GMP is the GNU Multiple Precision Arithmetic Library. Basically a C library for
arbitrary-precision numbers.

## gmpy2

gmpy2 is the Python wrapper for GMP. `pip install gmpy2`

Some crypto questions require them. But even then the library itself is useful
because it contains a lot of functions:
- Integer root
- Factorial
- Miller-Rabin primality test
- Legendre, Jacobi symbols
- Rational numbers manipulation
- Complex numbers manipulation

# LC4
https://eprint.iacr.org/2017/339.pdf
