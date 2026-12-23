# Claude Code skills

A Claude Code plugin marketplace: one repository, one plugin per skill or agent.

| Plugin | What it does |
|---|---|
| [`alfen-modbus`](plugins/alfen-modbus/README.md) | Alfen EV charger Modbus TCP/IP domain expert: NG9xx registers, the max-current setpoint and its validity time, safe-current fallback, Mode 3 states, Smart Charging Network, Active Load Balancing setup. |
| [`diorama-image-creator`](plugins/diorama-image-creator/README.md) | Turns a real room or garden into aligned stylised 3D diorama images (day, night, lights on and off, one light layer per switch) with Blender and your own image model. |
| [`fluvius-dsmr-researcher`](plugins/fluvius-dsmr-researcher/README.md) | Research agent for the Belgian Fluvius DSMR / e-MUCS P1 smart-meter protocol: telegram structure, OBIS codes, M-Bus gas and water, peak demand, spec revisions. Official Fluvius sources, read-only. |
| [`power-meter-modbus`](plugins/power-meter-modbus/README.md) | Modbus power-meter domain expert: registers, data types and byte order, block reads, energy counter semantics, RS485-to-Ethernet gateways (Modbus TCP versus RTU over TCP). Covers the Eastron SDM120 Modbus (SDM120M). |
| [`solax-power`](plugins/solax-power/README.md) | Solax solar inverter domain expert: Modbus registers, power control modes, VPP remote control, use modes, battery and grid behaviour, SolaxCloud. |

## Install

In Claude Code, add the marketplace once, then install what you want:

```
/plugin marketplace add thomasgodon/claude-skills
/plugin install alfen-modbus@thomasgodon
/plugin install diorama-image-creator@thomasgodon
/plugin install fluvius-dsmr-researcher@thomasgodon
/plugin install power-meter-modbus@thomasgodon
/plugin install solax-power@thomasgodon
```

## Layout

```
.claude-plugin/marketplace.json      the list of plugins
plugins/<name>/
  .claude-plugin/plugin.json         name, version, description
  README.md
  skills/<name>/
    SKILL.md
    references/, scripts/, assets/   whatever the skill needs
  agents/<name>.md                   instead of skills/, for a plugin that ships a subagent
```

To add a skill or agent: a folder under `plugins/` in that layout and one entry in
`.claude-plugin/marketplace.json`. `claude plugin validate .` checks both.

## License

MIT
