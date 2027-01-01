# `modbus_wire` — Pure Blood Zero-Alloc Modbus TCP / RTU / ASCII Wire Codec & PLC Server Context

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/modbus-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/modbus-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/modbus-wire@v0.1.0 --name modbus_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/modbus-wire/](https://blood-libs.github.io/modbus-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.400 ms | 0.863 ms | **Blood 2.16× faster** |
| WASM32 `Oz` gz | 5.1 KiB | 10.5 KiB | -51% |
| Native ELF / RSS | 152.0 KiB / 1908 KiB | 310.3 KiB / 2224 KiB | -51% ELF |
| LLVM Tests | 39/39 passed (0.74s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Compact, clean-room, zero-allocation binary wire codec and in-memory PLC server context for
industrial SCADA/PLC **Modbus** protocols in pure **Blood `v0.0.26`**, implementing:

- **Modbus Application Protocol v1.1b3** — All standard Function Codes (`FC01` Read Coils,
  `FC02` Read Discrete Inputs, `FC03` Read Holding Registers, `FC04` Read Input Registers,
  `FC05` Write Single Coil, `FC06` Write Single Register, `FC0F` Write Multiple Coils,
  `FC10` Write Multiple Registers, `FC16` Mask Write Register, `FC17` Read/Write Multiple
  Registers) and Exception Responses (`0x80 | fc` + Exception Codes `0x01..=0x0B`).
- **Modbus over Serial Line v1.02 (RTU)** — 256-entry LUT CRC-16/MODBUS (`0xA001`, init `0xFFFF`,
  Little-Endian wire emission & verification) with 4× unrolled update loop.
- **Modbus over Serial Line v1.02 (ASCII)** — `:` + strict uppercase hexadecimal + two's-complement
  LRC + `\r\n` framing with single-pass zero-copy emission.
- **Modbus Messaging on TCP/IP v1.0b** — 7-byte MBAP header (`tr_id`, `proto_id == 0`, `length`,
  `unit_id`).
- **In-memory PLC Server Context** — Stack-backed `ModbusStorageSmall` (1,000 slots per bank,
  0 heap allocations even on creation) and dynamically-sized `ModbusContext`, with direct-write
  `process_request_frame` across TCP, RTU, and ASCII.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot path:** Parsing, encoding into `mut [u8]`, `CoilIter` / `RegisterIter`
  iteration, and full server `process_request_frame` (request decode -> storage read/write ->
  MBAP/CRC-16/ASCII+LRC response encode) execute with **0 heap allocations** (mechanically proved
  via `@budget(max_heap_allocs: 0)` tests and benchmark kernel).
- **Wire-for-wire parity with `alttch/rmodbus 0.13.0`:** Verified byte-for-byte identical across
  1,500 TCP/RTU/ASCII SCADA frames (including FC01..FC06, FC0F, FC10, and Exception PDUs).

## Installation

Add `modbus_wire` to your `package.blood`:

```blood
Package {
    name: "my_plc_gateway"
    src: "."
    deps: [
        Dep { name: "modbus_wire", git: "https://github.com/Blood-Libs/modbus-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Server Request Processing (TCP, RTU & ASCII)

```blood
let store: modbus_wire.ModbusStorageSmall = modbus_wire.ModbusStorageSmall.new()
store.set_holding(0u16, 0x1234u16)?
store.set_coil(5u16, true)?

let resp_buf: [u8; 520] = [0u8; 520]
let resp_len: u64 = store.process_request_frame(.Rtu, 1u8, incoming_rtu_frame, mut resp_buf)?
// `resp_buf[0..resp_len]` contains the complete RTU frame with Little-Endian CRC-16/MODBUS.
```

### Zero-Alloc Client Frame Encode & Response Decode

```blood
let req_buf: [u8; 64] = [0u8; 64]
let n: u64 = modbus_wire.encode_tcp_request_into_slice(
    0x0042u16,
    1u8,
    .ReadHoldingRegisters { start_addr: 0u16, quantity: 4u16 },
    mut req_buf,
)?

let resp: modbus_wire.ResponseView = modbus_wire.parse_tcp_response(tcp_reply)?
modbus_wire.verify_response_matches(.Tcp, 0x0042u16, 1u8, .ReadHoldingRegisters, resp)?
let regs: modbus_wire.RegisterIter = resp.registers()
loop {
    let .Some(word) = regs.next() else { break }
    // process big-endian 16-bit register value `word`
}
```

### Streaming Frame Length Detection

```blood
let expected_rtu_len: u64 = modbus_wire.guess_request_frame_len(leading_bytes, .Rtu)?
let expected_resp_len: u64 = modbus_wire.guess_response_frame_len(reply_prefix, .Ascii)?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-allocation `@derive(Copy, Eq, Show)` `ModbusError` taxonomy and `ExceptionCode` (`0x01..=0x0B`) |
| `checksum.blood` | 256-entry LUT `crc16_modbus` (`0xA001`), `lrc_modbus`, strict uppercase ASCII hex/LRC wire codecs, `guess_request_frame_len`, `guess_response_frame_len` |
| `pdu.blood` | `ModbusProto`, `FunctionCode` (`FC01..06`, `0F`, `10`, `16`, `17`), `MbapHeader`, `CoilIter`, `RegisterIter`, `RequestPduView`, `ResponsePduView`, PDU parsers & slice encoders |
| `frame.blood` | `RequestView`, `ResponseView`, `parse_tcp_*`, `parse_rtu_*`, `parse_ascii_*`, unified `parse_request`/`parse_response`, `verify_response_matches`, `encode_*_into_slice`, owned `std.bytes.Bytes` encoders |
| `context.blood` | `ModbusStorageSmall` (1,000-slot stack-backed storage), `ModbusContext` (dynamic capacity + `u32` helpers), direct-write zero-alloc `process_request_frame` & `process_request_frame_slices` |

## Feature Parity vs Upstream (`alttch/rmodbus` `0.13.0`)

| Feature | Status | Notes |
|---|---|---|
| Modbus TCP (7-byte MBAP header, `proto_id == 0`, length checks) | Full | Strict frame-length & `proto_id == 0` enforcement |
| Modbus RTU (CRC-16/MODBUS `0xA001` LE) | Full | 256-entry LUT with 4× unrolled loop |
| Modbus ASCII (`:` + uppercase hex + LRC + `\r\n`) | Full | Single-pass zero-copy hex+LRC encoder |
| `guess_request_frame_len` / `guess_response_frame_len` | Full | Supports TCP, RTU, ASCII, exceptions, plus FC16 & FC17 |
| FC01..FC06, FC0F, FC10 | Full | Byte-for-byte wire parity with `rmodbus 0.13.0` |
| FC16 (`MaskWriteRegister`) & FC17 (`ReadWriteMultipleRegisters`) | Extended | Full spec v1.1b3 §6.16 & §6.17 (beyond `rmodbus`) |
| Broadcast handling (unit `0` default; unit `255` answered normally) | Full | Matches `rmodbus 0.13.0` broadcast default |
| In-memory PLC storage (`ModbusStorageSmall` & `ModbusContext`) | Full | `0` heap allocs proved via `@budget(max_heap_allocs: 0)` |

## Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `rmodbus` 0.13.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`3547517327375268515`), ABBA interleaving, and `5×` liveness gates. Full harness and all 148 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 148-modbus-wire Benchmark Workload (Modbus TCP / RTU / ASCII Server Frame Processing & Wire Response Generation)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.400 ms/call | 0.863 ms/call | **Blood 2.16× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1908 KiB | 2224 KiB | -14% |
| **Native ELF binary** (stripped release) | 152.0 KiB | 310.3 KiB | -51% |
| **Release build time** (cold) | 1.6s | 4.1s | 2.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.441 ms/call | 0.955 ms/call | **Blood 2.17× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 15.4 KiB / **6.2 KiB** | 27.0 KiB / 10.7 KiB | -42% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 10.7 KiB / **5.1 KiB** | 23.4 KiB / 10.5 KiB | -51% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=39 executed=39 passed=39 failed=0 skipped=0 refused=0` (0.74s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.16× faster natively** (`0.400 ms` vs `0.863 ms`) and **Blood is 2.17× faster in WASM32** (-51% `Oz` gz), with `0 unsafe`, `caps: []`, -51% native ELF, and -14% Peak RSS.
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

## License

Licensed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
