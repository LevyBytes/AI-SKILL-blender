# Blender Agent Skill

![Blender agent skill: Scenes + Workflows, Python + Operators, Nodes + Rendering](.github/readme-banner.png)

Gives Claude Code, Codex and other coding agents the Blender 5.1 manual and Python API reference, so they can check operator names, parameters and the context a call needs before they write a `bpy` script or explain a workflow.

**Status: early draft.** The reference pages are in place; scripts, assets and evaluations will be added over time.

## Install

```sh
npx skills add LevyBytes/AI-SKILL-blender -g
```

This installs the skill as `blender` for each coding agent it finds on your computer. Leave out `-g` to install it in the current project only. The command needs Node.js 22.20 or later.

<details>
<summary>Install without Node.js</summary>

Clone the repository into your agent's skills folder. The folder must be named `blender`, the skill's name.

| Agent | Command |
| --- | --- |
| Claude Code | `git clone https://github.com/LevyBytes/AI-SKILL-blender ~/.claude/skills/blender` |
| Codex | `git clone https://github.com/LevyBytes/AI-SKILL-blender ~/.agents/skills/blender` |

</details>

## Use

Ask your agent about Blender as usual; it loads the skill when a task matches. To call it by name, type `/blender` in Claude Code or `$blender` in Codex.

- "Which parameters does `bpy.ops.object.modifier_add` take in Blender 5.1?"
- "Why does `bpy.ops.object.mode_set` fail when I call it from a timer?"
- "What does the manual say about the Merge by Distance tool?"
- "Which Cycles settings control noise in a final render?"

## What's inside

| Area | Pages | Covers |
| --- | ---: | --- |
| [Manual](references/manual/INDEX.md) | 2,672 | Modeling, sculpting and painting, animation and rigging, Grease Pencil, physics, shading and rendering, compositing, tracking, video editing, add-ons |
| [RNA types](references/python-api/types/INDEX.md) | 7,895 | Data types, nodes, constraints, attributes and the rest of the data API |
| [Operators](references/python-api/operators/INDEX.md) | 2,680 | `bpy.ops` operators by area |
| [Python modules](references/python-api/modules/INDEX.md) | 1,222 | `bpy`, `bmesh`, `mathutils`, `gpu`, `blf`, `aud` and more |
| [Enumeration values](references/python-api/enums/INDEX.md) | 506 | Modes, events, attribute domains, file formats and other enum values |
| [Guides](references/python-api/guides/INDEX.md) | 68 | API overview, best practice, API limitations and release history |
| [Complete examples](references/python-api/examples/INDEX.md) | 7 | Custom render engine, USD hooks, BMesh, property accessors and more |

Every page is pinned to Blender 5.1. Before adapting an example, read the [version and context guidance](references/blender-version-and-context.md).

## When agents load this skill

Use when working with Blender workflows or Python APIs: .blend files, bpy scripting, operators, add-ons, extensions, animation, rigging, modeling, geometry and shader nodes, materials, UVs, sculpting, painting, cameras, lighting, rendering, compositing, video editing, linked libraries or user-interface controls. Not for other DCC applications or general Python unrelated to Blender.

## The work behind the references

The manual and Python API are reorganized into descriptive subject trees. Naming, navigation and source-preservation checks accompanied repairs to identified examples and content boundaries, keeping code and the context required to interpret it connected.

## Contributing

Pull requests are accepted from approved contributors only. To propose a fix or a feature, first open an issue that describes the change your pull request would make, such as a page that is wrong or out of date and the Blender documentation it should match. The maintainer reviews the issue and your GitHub account, then approves or declines. New maintainers are approved the same way. See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://docs.blender.org/) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.
