<a href="https://junkyard-robotics.github.io"><img src="assets/banner.png" alt="Junkyard: four mechanism plates from the library (Jansen walking leg, planetary gear set, Geneva drive, crank-rocker four-bar)" width="100%"></a>

Junkyard is an open library of robot mechanisms and their computed motion, for people and AI agents.

### The idea

- AI agents can write code, but they do not know how to make things move.
- Junkyard gives any agent and any person an open, computable library of mechanisms and their motion.
- Biomimicry builds on it: it turns videos of an animal into a robot kinematic model.

### Repositories

| Repository | What it does | Status |
|---|---|---|
| [Junkyard-library](https://github.com/Junkyard-robotics/Junkyard-library) | Mechanisms with computed motion: search by need or by motion, inspect, simulate, compare. Python, CLI, MCP server, static JSON. [Site](https://junkyard-robotics.github.io/Junkyard-library/) | ✅ works |
| [biomimicry](https://github.com/Junkyard-robotics/biomimicry) | Videos of an animal → skeleton, joints, motion signatures, MJCF/URDF and an offline interactive page. [Showcase](https://junkyard-robotics.github.io/biomimicry/) | ✅ steps 1–3 on synthetic examples · 🚧 filmed dog in progress · ⏳ steps 4–8 |
| [junkyard-robotics.github.io](https://github.com/Junkyard-robotics/junkyard-robotics.github.io) | The organization website. [Site](https://junkyard-robotics.github.io) | ✅ works |
| `engine` | Composing mechanisms into a machine from a need | ⏳ planned |
| `simulation` | Simulation beyond planar kinematics (dynamics, loads) | ⏳ planned |

### See it move

<table>
  <tr>
    <td align="center"><a href="https://junkyard-robotics.github.io/Junkyard-library/mechanisms/linkage.jansen_leg/"><img src="assets/library-jansen-leg.gif" alt="Jansen walking leg from the library, computed motion with the traced foot path" height="180"></a></td>
    <td align="center"><a href="https://junkyard-robotics.github.io/biomimicry/synth_dog-a/index.html"><img src="assets/biomimicry-synth-dog.gif" alt="Synthetic quadruped: rendered side-view clip next to the fitted kinematic model, from the biomimicry showcase" height="180"></a></td>
  </tr>
  <tr>
    <td align="center">Library: Jansen walking leg</td>
    <td align="center">Biomimicry: synthetic quadruped, clip → kinematic model</td>
  </tr>
</table>

### Use it with an agent

After `git clone` and `uv sync` of the library, register its MCP server (stdio):

```json
"junkyard": {
  "command": "uv", "args": ["run", "--directory", "/path/to/Junkyard-library", "junkyard", "mcp"]
}
```

Tools, CLI and Python use: [library README](https://github.com/Junkyard-robotics/Junkyard-library#readme) and [docs/agents.md](https://github.com/Junkyard-robotics/Junkyard-library/blob/main/docs/agents.md). Without installing anything: [llms.txt](https://junkyard-robotics.github.io/Junkyard-library/llms.txt) and [catalog.json](https://junkyard-robotics.github.io/Junkyard-library/catalog.json).

### Open by construction

- Code: Apache-2.0. Data, text and renders: CC BY 4.0.
- No account, no paid tier.
- Works with any agent that speaks MCP, runs a command line or reads JSON.

Values are computed kinematics. Not checked for strength, fit or manufacture.

### Contribute

[Contributing guide](https://github.com/Junkyard-robotics/.github/blob/main/CONTRIBUTING.md) · [Issues](https://github.com/Junkyard-robotics/Junkyard-library/issues) · [Discussions](https://github.com/Junkyard-robotics/Junkyard-library/discussions)
