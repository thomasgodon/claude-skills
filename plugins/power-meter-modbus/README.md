# Power-meter Modbus

A Claude Code skill that knows energy meters read over Modbus from the software side: what the
registers mean, how they are decoded and polled, and how an RS485 meter is reached through an
RS485-to-Ethernet gateway. It explains; it does not cover electrical installation.

It is the register reference of [PowerHub](https://github.com/thomasgodon/PowerHub), a service
that reads energy meters over Modbus TCP and publishes them on MQTT. The register tables and the
gateway reference hold for any integration.

## What it covers

- **Meters**: one reference file per meter type. Today the **Eastron SDM120 Modbus** (SDM120M,
  single phase): input and holding registers with documented number, wire address, data type and
  unit, the float format with the vendor's worked example, serial defaults, block reads, poll
  timing per baud rate.
- **Addressing**: documented register numbers versus zero-based wire addresses, input versus
  holding registers, word order of 32-bit values.
- **Energy counters**: import, export and total, and what each one counts.
- **Gateways**: Modbus TCP versus RTU over TCP (transparent mode), serial settings in two
  places, timeouts, cached values, several masters on one line, a check list for a meter that
  does not answer.
- **Adding a meter type**: what to take from the vendor's document, the reference file, the
  driver, and everything that changes with it.

Each reference file keeps apart what the vendor's protocol document states and what is only
common practice. The SDM120M reference comes from Eastron's *SDM120 Modbus Protocol
Implementation V2.4*.

## Install

In Claude Code:
```
/plugin marketplace add thomasgodon/claude-skills
/plugin install power-meter-modbus@thomasgodon
```
Then ask something like *"which register holds the import energy on an SDM120M?"* or *"my meter
times out behind the gateway although the connection opens, why?"*, or call it with
`/power-meter-modbus <question>`.

## Layout

```
.claude-plugin/plugin.json
skills/power-meter-modbus/
  SKILL.md                     routing table, supported meters, caveats for every meter
  references/                  eastron-sdm120m, gateways, adding-a-meter
```

## License

MIT
