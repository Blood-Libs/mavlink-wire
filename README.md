# `mavlink_wire` — Pure Blood Zero-Alloc MAVLink v1 & v2 Wire Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/mavlink-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/mavlink-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/mavlink-wire@v0.1.0 --name mavlink_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/mavlink-wire/](https://blood-libs.github.io/mavlink-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.268 ms | 0.383 ms | **Blood 1.43× faster** |
| WASM32 `Oz` gz | 5.3 KiB | 52.3 KiB | -90% |
| Native ELF / RSS | 152.0 KiB / 1860 KiB | 382.6 KiB / 2412 KiB | -60% ELF |
| LLVM Tests | 48/48 passed (0.90s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **MAVLink v1 (`0xFE`) & v2 (`0xFD`)** UAV / drone telemetry & command
binary wire protocol codec in pure **Blood `v0.0.26`**, interoperable byte-for-byte with
`mavlink 0.21.1` (`mavlink/rust-mavlink`), PX4, ArduPilot, and MAVLink C v2 peers.

Core capabilities:

- **CRC-16/MCRF4XX (X.25) & `CRC_EXTRA` (`crc.blood`):**
  - 256-entry reflected lookup table (`0x8408`, init `0xFFFF`, no final XOR; standard vector
    `crc16_mcrf4xx("123456789") == 0x6F91`), 4× unrolled `crc16_mcrf4xx_update`,
    `crc16_mcrf4xx_with_extra`, and `compute_crc_extra_signature`.
- **MAVLink v1 & v2 Framing + SHA-256 Packet Signing (`frame.blood`):**
  - Full v1 (`0xFE`, 6-byte header, 8-bit `msgid`) and v2 (`0xFD`, 10-byte header, 24-bit
    `msgid`, `incompat_flags`, `compat_flags`) parsing into a cache-line-sized 48-byte
    `@derive(Copy)` `MavlinkFrameView`.
  - Complete **MAVLink v2 zero-truncation**: implicit zero-padding on decode and canonical
    trailing-zero trimming (always retaining >= 1 byte for non-empty payloads) on encode.
  - Complete **MAVLink v2 Packet Signing (`IFLAG_SIGNED = 0x01`)**: 13-byte trailer (`link_id`,
    48-bit LE 10µs `timestamp`, 6-byte `SHA-256_48` tag) computed and constant-time verified
    using `std.crypto.Sha256` with automatic stack zeroization and zero heap allocations.
  - Zero-allocation `MavlinkFrameIter` in both **strict** mode (`MavlinkFrameIter.new`) and
    **SIMD-accelerated resync** mode (`MavlinkFrameIter.new_resync`, using
    `std.bytes.find_byte2` to recover over noisy radio links).
- **19 Canonical `common` Dialect Messages (`common.blood`):**
  - Exact official wire field reordering (`8B -> 4B -> 2B -> 1B`), MAVLink v2 `<extensions/>`
    support, O(1) `crc_extra_common` / `payload_len_common` / `payload_base_len_common` lookups,
    and zero-alloc typed decoders/encoders for:
    `HEARTBEAT (0)`, `SYS_STATUS (1)`, `SYSTEM_TIME (2)`, `PING (4)`, `PARAM_REQUEST_READ (20)`,
    `PARAM_VALUE (22)`, `GPS_RAW_INT (24)`, `RAW_IMU (27)`, `ATTITUDE (30)`,
    `LOCAL_POSITION_NED (32)`, `GLOBAL_POSITION_INT (33)`, `SERVO_OUTPUT_RAW (36)`,
    `MISSION_ITEM_INT (73)`, `VFR_HUD (74)`, `COMMAND_LONG (76)`, `COMMAND_ACK (77)`,
    `HIGHRES_IMU (105)`, `BATTERY_STATUS (147)`, and `STATUSTEXT (253)`.
- **Zero-Alloc & Growable Writers (`writer.blood`):**
  - `SliceMavlinkWriter` writes directly into a caller-owned `mut [u8]` buffer with **0 heap
    allocations**; `MavlinkWriter` appends into a growable `std.bytes.Bytes` buffer. Both
    support V1, V2 zero-truncation, raw custom dialect frames, and MAVLink v2 SHA-256 signing.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (`std` only), zero I/O — compiles identically to native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` with **0 host imports**.
- **Zero lint findings:** Passes `blood check`, `blood test --engine vm` (48 test suites
  including `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests, and zero-trap
  fuzzing), and `blood lint` with `0 lint findings` and zero suppressions.

## Installation

Add `mavlink_wire` to your `package.blood`:

```blood
Package {
    name: "my_uav_telemetry"
    src: "."
    deps: [
        Dep { name: "mavlink_wire", git: "https://github.com/Blood-Libs/mavlink-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Stream Decode & Signature Verification (`0` Heap Allocs)

```blood
let it: mavlink_wire.MavlinkFrameIter = mavlink_wire.MavlinkFrameIter.new_resync(wire_bytes)
loop {
    let .Some(frame) = it.next_common()? else { break }
    if frame.is_signed() {
        frame.verify_signature(secret_key)?
    }
    match mavlink_wire.CommonMessage.decode_frame(frame)? {
        .Heartbeat(hb) => { let _ = hb.system_status },
        .Attitude(att) => { let _ = att.yaw },
        .GlobalPositionInt(pos) => { let _ = pos.relative_alt },
        .BatteryStatus(bat) => { let _ = bat.battery_remaining },
        _ => {},
    }
}
```

### Zero-Alloc Encoding & MAVLink v2 Signing with `SliceMavlinkWriter`

```blood
let buf: [u8; 128] = [0u8; 128]
let w: mavlink_wire.SliceMavlinkWriter = mavlink_wire.SliceMavlinkWriter.new()
let hb: mavlink_wire.Heartbeat = mavlink_wire.Heartbeat {
    custom_mode: 5u32,
    mav_type: mavlink_wire.MAV_TYPE_QUADROTOR,
    autopilot: mavlink_wire.MAV_AUTOPILOT_PX4,
    base_mode: mavlink_wire.MAV_MODE_FLAG_SAFETY_ARMED | mavlink_wire.MAV_MODE_FLAG_CUSTOM_MODE_ENABLED,
    system_status: mavlink_wire.MAV_STATE_ACTIVE,
    mavlink_version: 3u8,
}
let n: u64 = w.write_common_signed(mut buf, 1u8, 1u8, 1u8, .Heartbeat(hb), 0u8, timestamp_10us, secret_key)?
```

## Parity & Coverage vs Upstream (`mavlink 0.21.1` / MAVLink v1 & v2 Spec)

| Feature / Area | `mavlink_wire` `v0.1.0` | Upstream `mavlink 0.21.1` | Notes |
|---|---|---|---|
| MAVLink v1 (`0xFE`) & v2 (`0xFD`) Framing | Complete (`0` alloc 48B `MavlinkFrameView`) | Complete (`FrameDecoder`, `MavlinkReader`) | Byte-for-byte parity on upstream wire vectors |
| CRC-16/MCRF4XX + `CRC_EXTRA` | 256-entry table + 4× unrolled loop | `crc-any` crate (`CRCu16::crc16mcrf4cc`) | Exact check vector `"123456789" == 0x6F91` |
| MAVLink v2 Zero-Truncation | Complete (encode trim >= 1B, decode zero-pad) | Complete (`remove_trailing_zeroes`, zero-pad) | Verified on all-zero and mid-field truncated payloads |
| MAVLink v2 Packet Signing (`IFLAG_SIGNED`) | Pure `no_std` / `caps: []` via `std.crypto.Sha256` | Requires `std` + `sha2` + `zeroize` + `SystemTime` | `mavlink_wire` works freestanding on WASM32 with `0` heap allocs |
| Stream Resynchronization | SIMD `std.bytes.find_byte2` (`new_resync`) | `memchr2` (`std`) / linear scan (`embedded`) | Recovers past noise, fake STX, bad CRC, unknown flags |
| `common` Dialect Messages + v2 Extensions | 19 core UAV/PX4/ArduPilot messages + raw custom API | Full XML codegen (`mavlink-bindgen`) | All 19 messages include v2 `<extensions/>` and exact `CRC_EXTRA` |
| `IFLAG_SYSID32` (32-bit system ID proposal) | Rejected via `UnsupportedIncompatFlags` | Supported (`IFLAG_SYSID32 = 0x02`) | Standard 8-bit `system_id` wire spec in `v0.1.0` |
| Zero-Alloc Proof (`@budget(max_heap_allocs: 0)`) | Proven for CRC, iterators, decode, signing, writer | Stack-buffered in `embedded` mode | Zero heap allocations on entire frame stream |
| TCP / UDP / Serial / Tokio Transports | Out of scope (pure wire codec `caps: []`) | Included behind `std`/`transport-*`/`tokio` | Transport I/O decoupled from pure wire layer |

## Known Limitations

- `mavlink_wire` `v0.1.0` implements the pure binary wire codec (`caps: []`); UDP/TCP/serial
  socket transports, signing anti-replay stream timestamp tables (`SystemTime`), and dialect
  XML code generation are intentionally outside the pure wire scope.
- Built-in typed structs cover the 19 core `common` telemetry and command messages; any other
  `common`, `ardupilotmega`, or vendor message ID (including 24-bit IDs `> 255` in MAVLink v2)
  can be parsed, CRC-verified, signed, and encoded via `MavlinkFrameView.parse_and_verify`,
  `MavlinkFrameIter.next_with_crc`, and `SliceMavlinkWriter.write_raw_frame` /
  `write_raw_frame_signed`.
- Experimental `IFLAG_SYSID32` (`0x02`) 32-bit system IDs are rejected with
  `MavlinkError.UnsupportedIncompatFlags` in `v0.1.0`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `mavlink` 0.21.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`14583414326811963899`), ABBA interleaving, and `5×` liveness gates. Full harness and all 260 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 255-mavlink-wire Benchmark Workload (MAVLink v1 & v2 Binary Wire Protocol Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.268 ms/call | 0.383 ms/call | **Blood 1.43× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1860 KiB | 2412 KiB | -23% |
| **Native ELF binary** (stripped release) | 152.0 KiB | 382.6 KiB | -60% |
| **Release build time** (cold) | 2.1s | 13.0s | 6.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.307 ms/call | 0.412 ms/call | **Blood 1.34× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 22.6 KiB / **7.7 KiB** | 95.7 KiB / 28.8 KiB | -73% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 12.4 KiB / **5.3 KiB** | 205.5 KiB / 52.3 KiB | -90% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=48 executed=48 passed=48 failed=0 skipped=0 refused=0` (0.90s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.43× faster natively** (`0.268 ms` vs `0.383 ms`) and **Blood is 1.34× faster in WASM32** (-90% `Oz` gz), with `0 unsafe`, `caps: []`, -60% native ELF, and -23% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
Upstream attribution and MAVLink specification references are documented in [`NOTICE.md`](NOTICE.md).
