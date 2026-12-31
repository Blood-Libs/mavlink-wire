# NOTICE

`mavlink_wire` (`Blood-Libs/mavlink-wire`) is an independent, clean-room pure Blood
implementation of the **MAVLink v1 (`0xFE`) and v2 (`0xFD`) binary wire protocol** (framing,
CRC-16/MCRF4XX + `CRC_EXTRA`, MAVLink v2 zero-truncation, MAVLink v2 SHA-256_48 packet signing,
19 canonical `common` dialect messages with MAVLink v2 extensions, and zero-allocation /
growable wire writers).

## Upstream Reference Studied

- **Project:** `mavlink/rust-mavlink` (crates `mavlink` `0.21.1`, `mavlink-core` `0.21.1`, `mavlink-bindgen` `0.21.1`)
  - **Repository:** <https://github.com/mavlink/rust-mavlink>
  - **Crates.io `mavlink 0.21.1` & `mavlink-core 0.21.1` VCS SHA (`.cargo_vcs_info.json`):** `d2d6bbf3c66e8cdb60de60875c8eab207448d1c0`
  - **Upstream Git `HEAD` inspected:** `bfa314a`
  - **Original Authors / Copyright:** Todd Stellanova, Michal Podhradsky, Kevin Mehall, Tim Ryan, Patrick José Pereira, Ibiyemi Abiodun, and `rust-mavlink` contributors
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **MAVLink Protocol Specification (v1.0 & v2.0):** <https://mavlink.io/en/guide/serialization.html>
  - **MAVLink v1 Frame Format (`0xFE`):** 6-byte header (`STX`, `len`, `seq`, `sysid`, `compid`, 8-bit `msgid`), up to 255-byte payload, 2-byte little-endian CRC-16/MCRF4XX + `CRC_EXTRA`.
  - **MAVLink v2 Frame Format (`0xFD`):** 10-byte header (`STX`, `len`, `incompat_flags`, `compat_flags`, `seq`, `sysid`, `compid`, 24-bit LE `msgid`), zero-truncated payload (preserving at least 1 byte for non-empty payloads on write, implicitly zero-padded on read), 2-byte LE CRC-16/MCRF4XX + `CRC_EXTRA`, and optional 13-byte signature block when `IFLAG_SIGNED` (`0x01`) is set.
  - **MAVLink v2 Packet Signing:** <https://mavlink.io/en/guide/message_signing.html> — `link_id` (1B), 48-bit LE `timestamp` (6B, 10-microsecond ticks since `2015-01-01T00:00:00Z`), and 6-byte `SHA-256_48(secret_key || STX || header || payload || crc || link_id || timestamp)[0..6]`.
  - **MAVLink CRC-16/MCRF4XX (X.25):** reflected polynomial `0x8408` (`0x1021`), initial value `0xFFFF`, no final XOR (`crc16("123456789") == 0x6F91`), plus `CRC_EXTRA` byte computed from sorted base field descriptors.
  - **MAVLink `common.xml` & `minimal.xml` Dialect Definitions (LGPL-3.0 / MIT wire specification):** field alignment reordering (`8B -> 4B -> 2B -> 1B`), MAVLink v2 `<extensions/>` ordering, and exact `CRC_EXTRA` constants for 19 core telemetry & command messages (`HEARTBEAT`, `SYS_STATUS`, `SYSTEM_TIME`, `PING`, `PARAM_REQUEST_READ`, `PARAM_VALUE`, `GPS_RAW_INT`, `RAW_IMU`, `ATTITUDE`, `LOCAL_POSITION_NED`, `GLOBAL_POSITION_INT`, `SERVO_OUTPUT_RAW`, `MISSION_ITEM_INT`, `VFR_HUD`, `COMMAND_LONG`, `COMMAND_ACK`, `HIGHRES_IMU`, `BATTERY_STATUS`, `STATUSTEXT`).

## Upstream Compatibility Notes (`mavlink 0.21.1`)

- `mavlink 0.21.1` supports `no_std` embedded environments via `default-features = false, features = ["embedded", "dialect-common", "mav2-message-extensions"]` (pure `core`, `bitflags`, `crc-any`, `embedded-io`, `embedded-io-async`), compiling cleanly to freestanding `wasm32-unknown-unknown` with `0` host imports.
- `mavlink_wire` is a zero-dependency pure Blood codec (`caps: []`, `0 unsafe`) whose CRC-16/MCRF4XX, `MavlinkFrameIter` (strict and SIMD-resync), all 19 `common` message decoders, MAVLink v2 SHA-256 signing & verification, and `SliceMavlinkWriter` are proven to perform **0 heap allocations** under `@budget(max_heap_allocs: 0)` while remaining byte-for-byte interoperable with `mavlink 0.21.1` and standard PX4 / ArduPilot peers.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
