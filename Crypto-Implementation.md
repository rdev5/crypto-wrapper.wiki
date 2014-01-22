**Version 1.0** (January 22, 2014)

## Purpose
The purpose of this project is to stay up to date on the latest best practices in cryptography while streamlining implementation by providing developers with quick references and code examples.

Many times developers avoid crypto altogether because they've been admonished time and time again "you're doing it wrong." This document is aimed at those as an aid to help them "do it right."

## Objectives
1. Clearly and concisely establish best practices for crypto implementation
2. Demonstrate the proper way to cipher, hash, sign, and apply message authentication
3. Garner feedback and actively maintain methodologies and procedures outlined in this document

## Application
Version 1.0 - The methodologies outlined in this version apply to the encryption and decryption of text strings containing sensitive information (i.e. passwords, messages, etc).

## Requirements
1. **Key Derivation Function (KDF)** - Derives one or more *secret keys* from a passphrase you supply
2. **Salt** - A non-secret KDF parameter used to mitigate dictionary attacks on a *secret key*
3. **Initialization Vector (IV)** - A one-time use cryptographically strong random value used to begin a cipher
4. **Message Authentication Code (MAC)** - A signature used to manually verify the integrity and origin of a ciphertext

## References
1. [Understanding the use of IVs - StackExchange](http://crypto.stackexchange.com/a/735)
2. [Initialization vector - Wikipedia](http://en.wikipedia.org/wiki/Initialization_vector)
3. [Key derivation function - Wikipedia](http://en.wikipedia.org/wiki/Key_derivation_function)
4. [Message authentication code - Wikipedia](http://en.wikipedia.org/wiki/Message_authentication_code)
5. [Oracle machine - Wikipedia](http://en.wikipedia.org/wiki/Oracle_machine)