# What is K2

K2 is an open source cryptographic toolkit designed to make it easier and safer for developers to use cryptography in their applications. K2 does not implement cryptographic primitives - instead it provides a safe API by which underlying cryptographic libraries can be used.

# K2 goals:

* A simple API that is easy to use AND easily reviewed
    * Clear indications of what and what is not safe to use on multiple threads
    * Clear indications of what cryptographic security properties are being provided
* Symmetric and asymmetric encryption and authentication, and safe, simple, streaming encryption
* Key rotation and versioning
    * Including upgrading the choice of algorithm, key size, etc.
* Safe default algorithms, padding, modes, key lengths, and hashes
    * Clear ways to upgrade as new standards are developed
    * Support for legacy, less safe, choices when _explicitly_ declared in the code
* Automated generation of initialization vectors and ciphertext signatures
* Pluggable compatability with other key and message formats
    * Key and message binary backwards compatibility with [KeyCzar](http://www.keyczar.org/).
* Pluggable logging, monitoring, auditing, and permission APIs.
* Java, Python, and C++ implementations
* International support for error/debugging messages

# Get involved

Interested in getting involved? We encourage open source developers to contribute to the K2 project. Please join us on the [K2 project](https://github.com/google/K2) and subscribe to the [k2-crypto-dev](https://groups.google.com/forum/#!forum/k2-crypto-dev) discussion group.

# Acknowledgement

K2 is a direct descendant of [KeyCzar](http://www.keyczar.org/) - which we all love - and you should definitely use until K2 is ready. You can also read [why we thought](K2-Elevator-Pitch) we needed to build K2.