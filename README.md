# Encoding Test

A tiny GitHub Pages site and raw binary fixture for testing HTTP delivery of arbitrary bytes.

- `sample.bin` contains all byte values from `0x00` through `0xFF`, repeated four times.
- `index.html` links to the binary fixture and reports its size and SHA-256 when fetched.

The `.bin` file is intentionally not text and has no character encoding.