# End-to-End Argument

**Summary**: The principle that certain functions can only be correctly implemented with knowledge of the application endpoints, meaning application-level measures are often necessary even in systems with strong database guarantees.

**Sources**: chapter12

**Last updated**: 2026-04-18

---

The end-to-end argument, originally articulated by Saltzer, Reed, and Clark in 1984, states that low-level features of a communication system (e.g., TCP checksums or database transactions) are rarely sufficient to ensure application-level correctness. Even with a "perfect" database, bugs in application code or issues in the network between the client and the database can lead to data loss or corruption (source: chapter12).

## Examples in Data Systems

- **Duplicate Suppression**: A database might ensure atomicity for a transaction, but if the network fails after the database commits and before the client receives the acknowledgment, the client might retry the request. Without an application-level request ID, the transaction could be executed twice (source: chapter12).
- **Encryption and Integrity**: Low-level encryption (like TLS) protects data in transit, but it does not protect it from snooping on the server or errors in the application logic. End-to-end encryption and integrity checks are required for full security (source: chapter12).

## Practical Application: Operation IDs

To achieve true exactly-once semantics, applications should generate a unique identifier (e.g., a UUID) for every operation. This ID is passed through all layers of the system—from the client, through the application server, to the database—where it can be used to ensure idempotence (source: chapter12).

## Conclusion

Strong database guarantees (like serializability) are useful and reduce the probability of certain types of bugs, but they do not eliminate the need for application-level correctness measures. The end-to-end perspective helps engineers build more robust and resilient systems (source: chapter12).

## Related pages

- [[idempotence]]
- [[exactly-once-semantics]]
- [[transactions]]
- [[serializability]]
