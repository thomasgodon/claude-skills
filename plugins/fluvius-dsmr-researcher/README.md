# Fluvius DSMR researcher

A Claude Code subagent that researches the Belgian (Fluvius) DSMR / e-MUCS P1 smart-meter
protocol. It looks up the currently published Fluvius documents and answers from them, with
the document title, version and date it actually found. It is read-only: it searches and
reads, and never touches files or code.

Unlike the other plugins here it ships an agent, not a skill: it runs in its own context
with only `WebFetch`, `WebSearch` and `Read`, and returns its findings to the main session.

## What it covers

- **Telegram structure**: P1 port framing, header and footer, CRC, data lines.
- **OBIS codes**: which codes the spec defines, their meaning, units and scaling.
- **Belgium / e-MUCS specifics**: the e-MUCS extensions over plain DSMR, gas and water on
  M-Bus channels, capacity and peak-power (quarter-hourly demand) fields, tariff, breaker
  and switch fields.
- **Versioning**: which DSMR / e-MUCS revisions exist and how they differ.

Sources are the official Fluvius documentation on `fluvius.be`: the P1 port technical
specifications and the e-MUCS-P1 companion standard, which extends the Dutch DSMR P1
companion standard of Netbeheer Nederland. What it cannot confirm there, it says so.

## Install

In Claude Code:
```
/plugin marketplace add thomasgodon/claude-skills
/plugin install fluvius-dsmr-researcher@thomasgodon
```
Then ask something like *"which OBIS code carries the monthly peak demand?"* or *"what
changed in the latest e-MUCS P1 revision?"*; Claude delegates to the agent when the question
fits, or name it: *"use the fluvius-dsmr-researcher agent to ..."*.

## Layout

```
.claude-plugin/plugin.json
agents/fluvius-dsmr-researcher.md    the agent: sources, workflow, scope, reporting
```

## License

MIT
