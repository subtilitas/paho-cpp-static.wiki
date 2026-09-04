# Memory footprint

Every buffer and table in the client is sized from its `Config` type, so
`sizeof(Client<Cfg>)` is the whole RAM cost — there are no hidden allocations
behind a pointer. The numbers below are **measured on every push**, not written
down once and left to rot.

Measured with `c++ (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0` targeting `x86_64-linux-gnu`.

This is a **host** build. Treat the numbers as indicative for a Cortex-M rather than a promise; the relative shape is what transfers. Where a cross-compiled table exists for the same commit, that one is the number to trust.

## RAM: `sizeof(Client<Cfg>)`

| Configuration | rx buf | tx buf | inflight | subs | Total bytes |
|---|---|---|---|---|---|
| Sensor (QoS 0 only) | 256 | 256 | 0 | 2 | **1040** |
| DefaultConfig | 1024 | 1024 | 4 | 8 | **4552** |
| Reliable sensor | 512 | 1024 | 8 | 4 | **3576** |
| Gateway | 4096 | 4096 | 16 | 32 | **23376** |

The dominant term for QoS > 0 builds is
`max_inflight_out × max_persisted_msg_size` — the per-slot buffers holding
serialized packets for retransmission. Setting `max_inflight_out` to `0`
forbids QoS > 0 publishing and reclaims all of it, which is why the sensor
profile is so much smaller. See [Configuration](Configuration) for the
reasoning.

## Flash: non-template core

Compiled `-Os`, `.text` plus `.rodata` per object.

| Object | Bytes |
|---|---|
| `client.cpp` | 162 |
| `codec.cpp` | 4816 |
| `packet.cpp` | 1750 |
| `topic.cpp` | 957 |
| `utf8.cpp` | 223 |
| **total** | **7908** |

A `Client<Cfg>` instantiation that touches every public entry point adds
9194 bytes of code on top of the figures above — less in a real
application, because the linker drops whatever you never call.

## Budgeting in your own build

The cost is a compile-time constant, so it can be asserted:

```cpp
static_assert(sizeof(mqtt::Client<MyConfig>) <= 4096,
              "MQTT client budget exceeded");
```

That is the cheapest guard against someone quietly raising a buffer size past
what the target can afford.
