# Automotive Ethernet Fundamentals

[![CI](https://github.com/satyanar-lab/automotive-ethernet-fundamentals/actions/workflows/ci.yml/badge.svg)](https://github.com/satyanar-lab/automotive-ethernet-fundamentals/actions/workflows/ci.yml)

Hand-built C++ implementations of automotive Ethernet protocols on Linux
using only POSIX sockets — no middleware, no vsomeip, no ara::com.

The goal is to understand the *bytes on the wire* at a level normally
hidden behind the AUTOSAR Adaptive stack. Every header field is constructed
and parsed by hand, every byte order conversion is explicit, and every
design choice is documented.

---

## What this project demonstrates

- **SOME/IP** REQUEST/RESPONSE round trip with hand-built 16-byte header
  serialization, parsed semantically on both sides
- **UDS / ISO 14229** Read Data By Identifier service (`0x22 → 0x62`) with
  three negative response codes (service not supported, incorrect length,
  request out of range)
- **Shared codec library** (`common/byte_order.hpp`) for big-endian
  serialization and deserialization, used by both protocols
- **GoogleTest unit tests** — 50 tests across three suites covering
  boundaries, endianness, offset independence, neighbor safety, round-trip
  consistency, and full protocol header integration
- **CMake build system** with out-of-source builds, `find_package(GTest)`,
  and `gtest_discover_tests` registering all tests with CTest
- **GitHub Actions CI** with three parallel jobs: strict build (`-Werror`),
  ASan + UBSan instrumented test run, and gcov/lcov code coverage report
  (100% line and function coverage on codec modules)
- **Wireshark verification** of the SOME/IP wire format using Wireshark's
  built-in dissector against a real capture

---

## Demo

### SOME/IP REQUEST sent by the client
Sending 20 bytes: 51 00 00 01 00 00 00 0C 00 01 00 01 01 01 00 00 01 01 64 00

### SOME/IP REQUEST parsed by the server
Received 20 bytes from 127.0.0.1:46889
Service ID:        0x5100
Method ID:         0x0001
Length:            12
Client ID:         0x0001
Session ID:        0x0001
Protocol Version:  0x01
Interface Version: 0x01
Message Type:      0x00 (REQUEST)
Return Code:       0x00 (E_OK)
Payload (4 bytes): 01 01 64 00

### SOME/IP RESPONSE parsed by the client
Received 20 bytes:
Service ID:        0x5100
Method ID:         0x0001
Length:            12
Client ID:         0x0001
Session ID:        0x0001
Protocol Version:  0x01
Interface Version: 0x01
Message Type:      0x80 (RESPONSE)
Return Code:       0x00
Payload (4 bytes): 01 01 01 00
Status:            0x01 (COMMAND ACCEPTED)
Lamp function:     0x01 (echoed)
Lamp state:        0x01 (echoed)
Sequence counter:  0

### UDS Read DID 0xF190 (VIN) response
Positive response (0x62) for DID 0xF190
Data (17 bytes): 56 49 4E 31 32 33 34 35 36 37 38 39 30 41 42 43 44
As ASCII: "VIN1234567890ABCD"

### Wireshark dissection

The same SOME/IP packet, decoded by Wireshark's built-in dissector,
shows identical field values — independent confirmation that the
implementation matches the AUTOSAR PRS specification.

![Wireshark dissection screenshot](someip/wireshark_someip_list.png)

---

## Repository structure
automotive-ethernet-fundamentals/
├── CMakeLists.txt              Build system, with options for sanitizers and coverage
├── README.md                   This file
├── .github/workflows/ci.yml    GitHub Actions: build, sanitizers, coverage
├── common/
│   └── byte_order.hpp          read/write u16/u32 big-endian helpers
├── someip/
│   ├── someip_codec.hpp        SomeIpHeader struct + parse/write functions
│   ├── someip_client.cpp       Builds REQUEST, parses RESPONSE
│   ├── someip_server.cpp       Parses REQUEST, builds RESPONSE
│   └── someip_capture.pcap     Wireshark capture for verification
├── uds/
│   ├── uds_codec.hpp           Request/response structs + parse/build functions
│   ├── uds_client.cpp          Sends Read DID 0xF190
│   └── uds_server.cpp          Replies with VIN or NRC
└── tests/
├── test_byte_order.cpp     27 tests for the shared codec
├── test_someip_codec.cpp   8 tests for SOME/IP parsing and serialization
└── test_uds_codec.cpp      15 tests for UDS parsing and response building

---

## SOME/IP wire format

16-byte header, all multi-byte fields big-endian:

| Offset | Size | Field             | Example   |
|-------:|-----:|:------------------|:----------|
| 0      | 2 B  | Service ID        | 0x5100    |
| 2      | 2 B  | Method ID         | 0x0001    |
| 4      | 4 B  | Length            | 12        |
| 8      | 2 B  | Client ID         | 0x0001    |
| 10     | 2 B  | Session ID        | 0x0001    |
| 12     | 1 B  | Protocol Version  | 0x01      |
| 13     | 1 B  | Interface Version | 0x01      |
| 14     | 1 B  | Message Type      | 0x00/0x80 |
| 15     | 1 B  | Return Code       | 0x00      |

**Length field semantic:** the number of bytes *after* the Length field
itself — 8 bytes of remaining header plus the payload. A 4-byte payload
gives Length = 12.

---

## UDS wire format

A ReadDataByIdentifier request is 3 bytes: SID (`0x22`) followed by the
2-byte big-endian DID.

A positive response is `0x62` (= request SID + `0x40`) followed by the
echoed DID and the requested data.

A negative response is `0x7F` followed by the rejected SID and a single
NRC byte (`0x11` service not supported, `0x13` incorrect length, `0x31`
request out of range).

---

## Build

Requires Linux (or WSL2 with Ubuntu), g++ with C++17 support, CMake 3.14+,
and GoogleTest (`apt install libgtest-dev`).

```bash
cmake -B build
cmake --build build
```

Optional build variants:

```bash
cmake -B build-asan -DENABLE_SANITIZERS=ON     # ASan + UBSan
cmake -B build-coverage -DENABLE_COVERAGE=ON   # gcov coverage
cmake -B build -DENABLE_WERROR=ON              # strict warnings
```

## Run

Two terminals.

```bash
cd build
./someip_server     # terminal 1
./someip_client     # terminal 2
```

For UDS:

```bash
./uds_server        # terminal 1
./uds_client        # terminal 2
```

## Tests

```bash
cd build
ctest --output-on-failure
```

All 50 unit tests must pass.

---

## Continuous Integration

Every push to `main` and every pull request runs three CI jobs on
GitHub-hosted Ubuntu 22.04 runners (see `.github/workflows/ci.yml`):

1. **Build and run tests** — compile with `-Wall -Wextra -Werror`,
   run the full GoogleTest suite via CTest. Any warning or test failure
   fails the build.
2. **ASan + UBSan** — rebuild with `-fsanitize=address,undefined`,
   re-run all tests. Catches buffer overruns, use-after-free, signed
   integer overflow, and other undefined behavior.
3. **Code coverage** — build with gcov instrumentation (`-O0 --coverage`),
   run tests, generate an lcov report. Currently 100% line and 100%
   function coverage on codec modules.

The badge at the top of this README reflects the current state of `main`.

---

## What this project demonstrates as engineering practice

- **Honesty about scope.** Limitations explicitly documented (no Service
  Discovery, no security, no DoIP framing, no middleware). Real production
  AUTOSAR Adaptive nodes use vsomeip and ara::com on top of these primitives.
- **Separation of concerns.** Protocol parsing and message construction
  live in pure header-only modules (`someip_codec.hpp`, `uds_codec.hpp`),
  separate from socket I/O in `main()`. Pure functions enable unit testing
  without networking.
- **Defensive coding.** Every system call's return value is checked. All
  buffer reads bounds-checked. Negative-length responses for malformed
  inputs. ASan and UBSan in CI catch what manual review might miss.
- **Reproducibility.** CMake makes the build platform-independent. One
  command (`cmake -B build && cmake --build build && ctest`) produces a
  working tested build on any Linux machine, verified by CI on a fresh VM.
- **Verification beyond self-testing.** Wireshark's independent SOME/IP
  dissector confirms the wire format matches the AUTOSAR PRS — not just
  "my code agrees with itself."

---

## Scope and limitations

This is a learning project. It demonstrates protocol fundamentals at the
wire level, not production-grade automotive software.

**What's deliberately NOT implemented:**

- SOME/IP Service Discovery (SD) — no multicast `OfferService` /
  `FindService` / `SubscribeEventgroup` exchange
- Event / notification messages — only request/response method calls
- DoIP / ISO 13400 transport for diagnostics — UDS runs directly over
  UDP in this demo, without the 8-byte DoIP header and TCP transport
- ara::com / vsomeip middleware integration
- AUTOSAR Adaptive ARXML service description
- Security: TLS, MACsec, UDS Security Access (SID 0x27)
- TCP transport for large SOME/IP messages
- Multiple concurrent clients or session management
- UDS services beyond ReadDID: no DiagnosticSessionControl (0x10),
  ECUReset (0x11), ReadDTC (0x19), or download services (0x34/0x36/0x37)

A production AUTOSAR Adaptive node would use ara::com on top of a tested
SOME/IP middleware stack like vsomeip. This project shows what's
underneath that abstraction.

---

## References

- AUTOSAR PRS — SOME/IP Protocol Specification (foundation release)
- ISO 14229-1 — Unified Diagnostic Services (UDS)
- ISO 13400-2 — Diagnostic communication over IP (DoIP)
- RFC 768 — User Datagram Protocol
- Wireshark SOME/IP dissector documentation
