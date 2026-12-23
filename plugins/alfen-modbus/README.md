# Alfen Modbus

A Claude Code skill that knows the Modbus Slave TCP/IP interface of Alfen EV chargers
(NG9xx platform: Eve Single and Eve Double Pro-line) from the software side: what the
registers mean, how charging is controlled, and how to integrate with it. It explains; it
does not cover electrical installation.

## What it covers

- **Registers**: product identification, station status, socket measurements, socket status
  and transaction, with address, data type, unit and access.
- **Slave addressing**: 200 for the station and the SCN, 1 and 2 for the sockets.
- **Charging control**: writing the max-current setpoint, its validity time, the fallback to
  the safe current, requested versus actually applied current.
- **Framing**: function codes, big-endian word order, multi-register values in one request,
  NaN for "not available".
- **Charging state**: the Mode 3 / IEC 61851 states and which of them mean charging.
- **Phases**: switching between 1-phase and 3-phase charging, phase rotation.
- **Smart Charging Network (SCN)**: the network-wide current budget per phase.
- **Configuration**: the Active Load Balancing license, ACE Service Installer, master versus
  slave, EMS mode, network settings, OCPP next to Modbus.

The content comes from two Alfen documents: *Implementation of Modbus Slave TCP/IP for Alfen
NG9xx platform* (v2.3, firmware 4.10) and *Active Load Balancing via Modbus TCP/IP* (v1.0).

## Install

In Claude Code:
```
/plugin marketplace add thomasgodon/claude-skills
/plugin install alfen-modbus@thomasgodon
```
Then ask something like *"which register holds the charging power of socket 1?"* or
*"why does my Alfen fall back to 6 A a minute after I write the max current?"*, or call it
with `/alfen-modbus <question>`.

## Layout

```
.claude-plugin/plugin.json
skills/alfen-modbus/
  SKILL.md                     routing table, caveats, most-used registers
  references/                  register-table, writing-and-control, configuration, scn
```

## License

MIT
