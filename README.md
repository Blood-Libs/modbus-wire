# `modbus_wire` — Pure Blood Zero-Alloc Modbus TCP / RTU / ASCII Wire Codec & PLC Server Context

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/modbus-wire@v0.1.0 --name modbus_wire` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## License

Licensed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
