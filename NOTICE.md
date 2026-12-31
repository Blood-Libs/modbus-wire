# NOTICE

`modbus_wire` (`Blood-Libs/modbus-wire`) is an independent, clean-room pure Blood
implementation of the industrial SCADA/PLC Modbus binary and ASCII wire protocols
(Modbus TCP, Modbus RTU, and Modbus ASCII), including 256-entry LUT CRC-16/MODBUS,
LRC checksums, zero-allocation frame/PDU codecs, and an in-memory PLC server context.

## Upstream Reference Studied

- **Project:** `alttch/rmodbus`
  - **Repository:** <https://github.com/alttch/rmodbus>
  - **Commit SHA studied:** `2c841185805c5c6d124ce2ee73151f036b9962be`
  - **Crate version studied:** `rmodbus` `0.13.0` (crates.io, verified byte-identical to HEAD)
  - **Original Author:** Serhij S. <div@altertech.com> (Altertech)
  - **Original License:** `Apache-2.0`

## Specifications Implemented

- **Modbus Application Protocol Specification v1.1b3** (Modbus Organization)
  - Function Codes `0x01`, `0x02`, `0x03`, `0x04`, `0x05`, `0x06`, `0x0F`, `0x10`, `0x16`, `0x17`
  - Exception Responses (`0x80 | fc`) and Exception Codes `0x01..=0x0B`
- **Modbus over Serial Line Specification and Implementation Guide v1.02**
  - RTU framing with CRC-16/MODBUS (reflected polynomial `0xA001`, init `0xFFFF`, Little-Endian wire order)
  - ASCII framing (`:` + uppercase hexadecimal + two's-complement LRC + `\r\n`)
- **Modbus Messaging on TCP/IP Implementation Guide v1.0b**
  - 7-byte MBAP header (`tr_id`, `proto_id == 0x0000`, `length`, `unit_id`)

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written to conform byte-for-byte with the Modbus
specifications and are licensed under the Apache License, Version 2.0 (see `LICENSE`).
