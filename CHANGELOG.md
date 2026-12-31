# Changelog

All notable changes to `modbus_wire` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-allocation error & exception taxonomy (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `ModbusError` covering truncated frames, MBAP `proto_id`/`length`
    violations, CRC-16/LRC mismatches, strict ASCII hex framing errors, quantity/byte-count bounds,
    address range violations, response mismatch checks, and exception responses.
  - Complete `ExceptionCode` enum (`0x01..=0x0B`) with wire byte conversion and spec names.
- **Checksums, ASCII Framing & Length Estimators (`checksum.blood`):**
  - 256-entry `const` LUT `crc16_modbus` (`0xA001`, init `0xFFFF`) with streaming
    `crc16_modbus_init`/`crc16_modbus_update` (4× unrolled).
  - `lrc_modbus` (two's complement mod 256) and strict uppercase hex Modbus ASCII codecs
    (`encode_ascii_wire_into_slice`, single-pass `encode_ascii_with_lrc_into_slice`,
    `decode_ascii_wire_into_slice`).
  - `guess_request_frame_len` and `guess_response_frame_len` for TCP, RTU, and ASCII across
    `FC01..06`, `FC0F`, `FC10`, `FC16`, `FC17`, and exception frames.
- **PDUs, MBAP Header & Zero-Alloc Iterators (`pdu.blood`):**
  - `ModbusProto` (`Tcp`, `Rtu`, `Ascii`), `FunctionCode` (`FC01..06`, `FC0F`, `FC10`, `FC16`,
    `FC17`), `MbapHeader`, `@derive(Copy)` `CoilIter` (LSB-first) and `RegisterIter` (`u16_be`),
    `pack_coils_into_slice`, `pack_registers_into_slice`, `RequestPduView`, `ResponsePduView`,
    `parse_request_pdu`, `parse_response_pdu`, and zero-alloc PDU slice encoders.
- **Transport Frame Codecs (`frame.blood`):**
  - `@derive(Copy)` `RequestView` and `ResponseView` with zero-alloc `.coils()` / `.registers()`.
  - `parse_tcp_request`, `parse_tcp_response`, `parse_rtu_request`, `parse_rtu_response`,
    `parse_ascii_request`, `parse_ascii_response`, unified `parse_request` / `parse_response`,
    and `verify_response_matches`.
  - Direct-into-slice encoders (`encode_*_into_slice`, `encode_write_coils_request_into_slice`,
    `encode_write_registers_request_into_slice`) and owned `std.bytes.Bytes` convenience encoders.
- **Server / Slave Storage Context (`context.blood`):**
  - Stack-backed `ModbusStorageSmall` (1,000 coils, discretes, holdings, inputs; 0 heap allocs)
    and dynamically-sized `ModbusContext` (with `u32` register helpers).
  - Direct-write `process_request_frame` / `process_request_frame_slices` handling TCP, RTU, and
    ASCII requests (including `FC16` mask write, `FC17` write-before-read, broadcast `unit_id == 0`,
    and Exception PDU generation `0x80 | fc`) with **0 heap allocations**.
- **Verification suite (39 tests):**
  - `checksum_framing_tests.blood`, `codec_context_tests.blood`, and `budget_property_tests.blood`
    covering official CRC-16/LRC/modbustools vectors, all 10 FCs, all 11 Exception Codes across
    TCP/RTU/ASCII, boundary limits (`2000` coils / `125` registers), `@budget(max_heap_allocs: 0)`
    proofs, `std.Tape` round-trip properties, and zero-trap fuzzing.
