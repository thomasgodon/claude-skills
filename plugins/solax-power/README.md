# Solax power

A Claude Code skill that knows Solax solar inverters from the software side: what the
registers mean, how the modes behave, and how to integrate with them. It explains; it does
not install hardware.

## What it covers

- **Modbus TCP/RTU**: function codes, byte and word order, connection setup, block reads.
- **Registers**: input and holding registers with type, unit and scaling, per generation.
- **Use modes**: Self Use, Feed-in Priority, Back Up, Force Time Use, manual mode; which
  numbering applies to which generation.
- **VPP remote power control**: modes 1 to 12, the legacy (0x7C) and the newer (0xA0) command.
- **Battery**: SOC limits, charge and discharge limits, BMS protection.
- **Grid**: feed-in, export control, zero export, peak shaving, sign conventions.
- **Products**: X1, X3, Hybrid, Boost, MIC and the other families; serial number prefixes.
- **Connectivity**: Pocket WiFi, local HTTP API, SolaxCloud, DataHub, Home Assistant, evcc.

The register reference has been checked against a real X1-Hybrid-G4 where it says so; the
rest comes from Solax documentation and the community register map of
[homeassistant-solax-modbus](https://github.com/wills106/homeassistant-solax-modbus).

## Install

In Claude Code:
```
/plugin marketplace add thomasgodon/claude-skills
/plugin install solax-power@thomasgodon
```
Then ask something like *"which register holds the battery temperature on a Gen4 hybrid?"*
or *"how do I force the battery to charge from the grid over Modbus?"*, or call it with
`/solax-power <question>`.

## Layout

```
.claude-plugin/plugin.json
skills/solax-power/
  SKILL.md                     routing table, caveats, lock and unlock
  references/                  modbus, register-reference, use-modes, vpp, battery, grid,
                               products, connectivity
```

## License

MIT
