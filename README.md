# Claude Code skills

A Claude Code plugin marketplace: one repository, one plugin per skill.

| Plugin | What it does |
|---|---|
| [`diorama-image-creator`](plugins/diorama-image-creator/README.md) | Turns a real room or garden into aligned stylised 3D diorama images (day, night, lights on and off, one light layer per switch) with Blender and your own image model. |
| [`solax-power`](plugins/solax-power/README.md) | Solax solar inverter domain expert: Modbus registers, power control modes, VPP remote control, use modes, battery and grid behaviour, SolaxCloud. |

## Install

In Claude Code, add the marketplace once, then install what you want:

```
/plugin marketplace add thomasgodon/claude-skills
/plugin install diorama-image-creator@thomasgodon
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
```

To add a skill: a folder under `plugins/` in that layout and one entry in
`.claude-plugin/marketplace.json`. `claude plugin validate .` checks both.

## License

MIT
