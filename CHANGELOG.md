# Changelog

All notable changes to `mavlink_wire` (`Blood-Libs/mavlink-wire`) are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **CRC-16/MCRF4XX (`crc.blood`):** 256-entry reflected lookup table (`0x8408`, init `0xFFFF`, check vector `"123456789" == 0x6F91`), 4× unrolled `crc16_mcrf4xx_update`, `crc16_mcrf4xx`, `crc16_mcrf4xx_with_extra`, and `compute_crc_extra_signature`.
- **MAVLink v1 & v2 Framing + Packet Signing (`frame.blood`):** `MavlinkVersion` (`V1`/`V2`), `MavlinkHeader`, `MavlinkSignature`, 48-byte `@derive(Copy)` zero-copy `MavlinkFrameView`, strict and SIMD-resync (`std.bytes.find_byte2`) `MavlinkFrameIter`, canonical MAVLink v2 zero-truncation (`v2_trimmed_payload_len`, `pad_payload_zeros`), and constant-time MAVLink v2 SHA-256_48 packet signature computation & verification (`IFLAG_SIGNED = 0x01`) backed by `std.crypto.Sha256`.
- **Canonical `common` Dialect (`common.blood`):** O(1) lookups (`crc_extra_common`, `payload_len_common`, `payload_base_len_common`, `message_name_common`), key MAVLink enum constants, zero-alloc decode/encode with v2 zero-truncation and extension fields for all 19 core messages (`HEARTBEAT (0)`, `SYS_STATUS (1)`, `SYSTEM_TIME (2)`, `PING (4)`, `PARAM_REQUEST_READ (20)`, `PARAM_VALUE (22)`, `GPS_RAW_INT (24)`, `RAW_IMU (27)`, `ATTITUDE (30)`, `LOCAL_POSITION_NED (32)`, `GLOBAL_POSITION_INT (33)`, `SERVO_OUTPUT_RAW (36)`, `MISSION_ITEM_INT (73)`, `VFR_HUD (74)`, `COMMAND_LONG (76)`, `COMMAND_ACK (77)`, `HIGHRES_IMU (105)`, `BATTERY_STATUS (147)`, `STATUSTEXT (253)`), and unified `CommonMessage` enum.
- **Zero-Alloc & Growable Wire Writers (`writer.blood`):** `SliceMavlinkWriter` (`mut [u8]`) and `MavlinkWriter` (`std.bytes.Bytes`) emitting MAVLink v1, MAVLink v2 with automatic zero-truncation, CRC-16/MCRF4XX + `CRC_EXTRA`, and optional MAVLink v2 SHA-256_48 signing.
- **Verification (`wire_tests.blood`, `budget_property_tests.blood`):** 48 test suites (official `rust-mavlink` byte-for-byte wire vectors, CRC-16/MCRF4XX & `CRC_EXTRA` descriptor proofs, v2 zero-truncation edge cases, SHA-256 signing tamper tests, noisy-stream resync, V1/V2 round-trips for all 19 `common` messages, `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests, and zero-trap fuzzing) passing `blood check`, `blood test --engine vm`, and `blood lint` with `0 lint findings`.
