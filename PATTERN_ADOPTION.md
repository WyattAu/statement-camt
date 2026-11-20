# PATTERN_ADOPTION

Pattern relationships for statement-camt, declared against the WyattAu
pattern canon per references/adoption-format.md. Rows claim what the
code shows; patterns with no relationship here are omitted.

| Pattern | Status | Evidence |
|---|---|---|
| T1 | adopted | src/lib.rs:107 (parse_camt produces typed recon_kit statements; the balance identity is enforced at parse time in src/lib.rs:226, and the booked-only filter rejects pending and memo entries in src/lib.rs:170) |
| P11 | partial | src/lib.rs:259 (amounts parse to integer minor units, float-free, per the minor-unit rule in the canon P11 analysis; this crate has no partition operator) |
| P64 | adopted | tests/properties.rs:18 (arbitrary input never panics; generated amounts never invent values, tests/properties.rs:39) |
| P67 | partial | tests/properties.rs:26 (hostile tag soup is generated against the parser inside proptest; not a dedicated structure-aware fuzzer) |
