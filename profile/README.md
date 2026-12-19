<p align="center"><img src="https://raw.githubusercontent.com/go-compressions/brand/main/social/go-compressions.png" alt="go-compressions" width="720"></p>

# go-compressions

**Pure-Go byte-stream transformation primitives.**

Despite the name, `go-compressions` houses the broader family of
low-level **byte-stream transforms** — both lossless compression codecs
*and* content-addressable hash functions. They live together because
they sit at the same layer of the stack: pure-Go, allocation-aware,
zero-copy-friendly primitives that everything else builds on.

The umbrella covers two adjacent concerns:

- **Compression codecs** — pure-Go implementations of stream
  compressors (LZ4, LZFSE/LZVN and DEFLATE/RFC 1951 today) for projects that
  need a Go-native body compressor without dragging in cgo bindings.
- **Content-addressable hashes** — pure-Go implementations of modern
  cryptographic / keyed hashes (BLAKE3 today) used as the address
  function in content-addressable storage layers.

Different math, same place in the stack: turn a byte stream into
another, smaller or fingerprinted, byte stream.

## Repositories

### Compression codecs

| Repo                                                      | Role                                                                              |
| --------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [`lz4`](https://github.com/go-compressions/lz4)           | Pure-Go LZ4 block codec, wire-compatible with `pierrec/lz4` — beats it on ratio, decodes at parity with its arm64-asm decoder. Match extension via `matchlen` SIMD. |
| [`lz4c`](https://github.com/go-compressions/lz4c)         | CLI wrapper around `lz4` (`compress` / `decompress`).                             |
| [`lzfse`](https://github.com/go-compressions/lzfse)       | Pure-Go LZFSE / LZVN codec (Apple's algorithm — LZFSE = LZVN + entropy stage).    |
| [`lzfsec`](https://github.com/go-compressions/lzfsec)     | CLI wrapper around `lzfse`, mirroring Apple's reference `lzfse` binary.           |
| [`deflate`](https://github.com/go-compressions/deflate)   | Pure-Go DEFLATE / RFC 1951 (deflate + inflate), bidirectionally wire-compatible with `compress/flate`. Match extension via `matchlen` SIMD. |
| [`bzip2`](https://github.com/go-compressions/bzip2)         | Pure-Go bzip2 **encoder** — the half `compress/bzip2` does not have. Every archive is read back by `compress/bzip2` AND the reference `bzip2 -t`. |
| [`compress`](https://github.com/go-compressions/compress)   | Reader for the `.Z` format of `compress(1)` — the LZW `compress/lzw` cannot read, because `.Z` has its own header and a growing code width. |
| [`lzip`](https://github.com/go-compressions/lzip)           | Reader for lzip (`.lz`) — LZMA with its own framing and CRC. Fixtures written by real GNU lzip 1.26 and plzip 1.13. |
| [`lzo`](https://github.com/go-compressions/lzo)             | LZO1X compressor and decoder, and lzop (`.lzo`) container reader and writer (v0.5.0), written from a prose description because liblzo2 is GPL-2.0 and this is BSD-3-Clause. |
| [`adc`](https://github.com/go-compressions/adc)             | Apple Data Compression decoder — the UDCO flavour of a UDIF disk image. Fixtures come off streams Apple wrote. |

### Content-addressable hashes

| Repo                                                      | Role                                                                              |
| --------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [`blake3`](https://github.com/go-compressions/blake3)     | Pure-Go [BLAKE3](https://github.com/BLAKE3-team/BLAKE3) hash + keyed-hash + KDF.   |
| [`b3sum`](https://github.com/go-compressions/b3sum)       | Pure-Go `b3sum` CLI matching the reference Rust [`b3sum`](https://crates.io/crates/b3sum). |

### Test oracles

| Repo                                                      | Role                                                                              |
| --------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [`appleoracle`](https://github.com/go-compressions/appleoracle) | macOS `libcompression` exposed so a test can **ask the platform what the bytes should be** — LZFSE, LZVN and Apple's framed LZ4. Not a codec. The stub elsewhere refuses rather than returning a plausible empty answer. |

### Docs

| Repo                                                      | Role                                                                              |
| --------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [`docs`](https://github.com/go-compressions/docs)         | Org-level documentation, design notes, NEON / archsimd notes.                     |

## Project standards

- **Pure Go.** No cgo. Bottom-of-stack code should compile and run
  anywhere Go does.
- **100% test coverage** is the bar on every module. Codecs are
  fuzz-tested against upstream reference implementations; hashes are
  cross-checked against the spec test vectors.
- **BSD-3-Clause** on all source files.
- **Allocation-aware.** Hot paths avoid per-call allocations; APIs
  expose buffered variants where it matters.
- **Multi-arch.** Pure-Go reference implementations; SIMD / NEON
  acceleration is layered behind build tags where it makes sense.
  `blake3` (`mix4`) ships SIMD on **all six** of Go's 64-bit targets — amd64,
  arm64, riscv64, loong64, ppc64le (VSX) and s390x (vector facility, big-endian) —
  via [go-asmgen](https://github.com/go-asmgen/asmgen)-generated assembly, and
  `b3sum` inherits it per-arch. `lz4`'s match extension rides the six-target
  [`go-simd/matchlen`](https://github.com/go-simd/matchlen) common-prefix kernel;
  `deflate` rides the same one. No consumer needs a code change to benefit.
  (This used to name a four-target `go-compressions/matchlen`; both modules now
  require `go-simd/matchlen v0.3.1`, and the go-compressions copy is a tombstone
  nothing imports.)

## Who uses it

- [cloud-boot](https://github.com/cloud-boot) uses `lzfse` as the body
  compressor for its PE32+ / UKI packer (`go-coff/efipack`).
- The broader content-addressable-storage stack uses `blake3` as the
  address function for layer / blob lookup.

## Landing page

Project landing page: <https://go-compressions.github.io>.
