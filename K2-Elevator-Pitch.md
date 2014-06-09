# What is great about Keyczar
Things that we want to keep K2:

* Simple interfaces
* Clarity around what a key is for
* Focus on encryption at rest, or message exchange between parties who have done a key exchange
* Cross-platform/language compatible - and that is tested

# Why we can’t just fix Keyczar in place
In other works, why not just focus on maintaining and fixing KeyCzar/

## Logical Design
* Can’t have multiple types of keys in a single key set, e.g. old DSA public key, new EC public key in a keyset intended for verification
* We could be even more specific about keys usage - include format, additional data required, etc.
* Bound to the JSON message format - we need other message formats (but we need to continue to support JSON message format from Keyczar as well).

## API
* Thread safety is unclear - it should be specified at the API level
* Clarify what are public APIs and what are internal APIs - this has been abused in the past.
* Some pluggable parts: logging, statistics gathering, monitoring (expiration dates, real time usage, etc)
* Streaming crypto should be possible (with safe signing/verification processes)
* Make security properties more clear (i.e. allow code to assert privacy, integrity, etc using those words).
* Error messages are insufficiently descriptive, library is not friendly enough for developers who are using it

## Implementation
* Code is improperly factored - we can do better
    * e.g. crypto ops and message formatting are done in the same class
* Too focused on files as the source of keys
* SignedSession encryption has some holes (should allow encrypt-sign-encrypt, or sign-encrypt-sign, or append-key-id, encrypt, sign)
* Better memory management is possible