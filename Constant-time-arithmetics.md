# Constant-time arithmetics

## Context

Recent high-profile vulnerabilities in RSA (Cache-bleed), [AES](https://cr.yp.to/antiforgery/cachetiming-20050414.pdf), [ECDSA](https://eprint.iacr.org/2011/232.pdf) involved [side-channel attacks](https://en.wikipedia.org/wiki/Side-channel_attack). Most often those attacks were carried by [timing the difference of execution time](https://en.wikipedia.org/wiki/Timing_attack) depending on user supplied input to restrict private keys to a subset of a large theoretical range.

## Prevention

It is key that execution time does not depend at all on user supplied input. As cryptography rely in big integers computation, a constant time big int implementation is needed.

## Challenges

### Implementation

Even Openssl does not have [full constant time implementation.](https://github.com/openssl/openssl/issues/6078).

### Fighting the compiler

We need boolean to implement logic, unfortunately there is no way to prevent compilers to use branches as soon as boolean are involved. So the library cannot use booleans at all and an alternative boolean type must be created.

### Hardware

On some hardware, some primitive operations like multiplication are not constant-time. Given the resources we have, we should do constant-time as a best effort.

## Guidelines

The following resources gives much more information on challenges, guidelines and implementations of constant time arithmetics:

* [Constant-time crypto best practice](https://cryptocoding.net/index.php/Coding_rules)
* https://bearssl.org/constanttime.html
* https://bearssl.org/ctmul.html

## Testing/implementing constant-time

* [Dudect](https://github.com/oreparaz/dudect) - Dude is my code constant-time
* [Frama-C](http://blog.frama-c.com/index.php?post/2011/12/31/Do-not-use-AES-in-a-context-where-timing-attacks-are-possible)
* [Usenix paper - Verifying constant-time implementation](http://haslab.uminho.pt/jba/files/16usenix.pdf)
* [McBits: fast constant time crypto (Bernstein)](https://cryptojedi.org/papers/mcbits-20130616.pdf)