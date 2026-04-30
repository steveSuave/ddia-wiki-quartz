# Forward Compatibility

**Summary**: The ability of older code to read and process data that was written by a newer version of the same code or format.

**Sources**: chapter4

**Last updated**: 2026-04-18

---

Forward compatibility is usually more challenging to achieve because it requires the older version of the code to anticipate or gracefully handle additions that don't yet exist.

## Implementation

- **Fields**: If you add a new field to your data format, the old version of the code should be able to ignore that field when it encounters it (source: chapter4, p. 112).
- **Default Values**: Ensuring that new fields have defaults that are safe to ignore by older versions.
- **Binary Formats**: Binary serialization formats like [[protocol-buffers]] use field tags to identify fields, allowing an older reader to skip over any tags it doesn't recognize (source: chapter4).

## Contrast

Compare with **[[backward-compatibility]]**, which is the ability of newer code to process data produced by older versions.

## Related pages

- [[compatibility]]
- [[backward-compatibility]]
- [[evolvability]]
- [[encoding]]
