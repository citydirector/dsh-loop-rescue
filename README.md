# dsh-loop-rescue

**English** · [简体中文](README.zh-CN.md)

[![npm](https://img.shields.io/npm/v/dsh-loop-rescue)](https://www.npmjs.com/package/dsh-loop-rescue) [![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE) [![DSH plugin](https://img.shields.io/badge/DSH%20plugin-%E2%89%A50.2.1--rc.2-blue)](https://github.com/topics/dsh-plugin)

Stop repetitive DSH model output, prune the repetition from the committed message, and resume automatically. It catches recurring short phrases, reasoning and repeated passages of text.

Requires **DSH >=0.2.1-rc.2 <0.4.0** (including 0.3.0 prereleases) and **Node.js 24.9+**. Coverage includes 0.2.1-rc.3; installation does not require an alpha DSH release. Since 0.2.4 the npm peer ranges also admit DSH 0.2.3 prereleases (`@deepseek-ai/dsh-llm` 0.2.3-alpha, Cordis 4.2 alpha).

## Quick start

1. Enter `dsh-loop-rescue` in **Plugins → Add plugin**, then enable it.
2. Use this or `@mrweicodes/dsh-loop-guard`, so both do not cut the same stream.
3. The default mode rescues automatically. Use `mode: observe` to inspect detection before allowing cuts.

For a Web profile:

~~~sh
dsh plugin --profile web add dsh-loop-rescue
~~~

Stop the corresponding DSH instance before CLI changes and restart afterwards. Prefer the Plugins page on Desktop; CLI management of its desktop profile requires that installation's own CLI and the same DSH_HOME.

## Configuration

The profile's `cordis.patch.yml` stores settings under row ID `loop-rescue`:

~~~yaml
- set:
    - id: loop-rescue
      config:
        mode: rescue
        watch: both
        maxConsecutiveRescues: 3
        language: auto
~~~

| Setting | Default | Meaning |
| --- | --- | --- |
| `mode` | `rescue` | Prune and resume; `cut` prunes only, `observe` logs only |
| `watch` | `both` | Watch `reasoning`, `text` or both |
| `marker` | `true` | Leave a marker at the cut |
| `maxConsecutiveRescues` | `3` | Consecutive rescue cap; normal calls reset it |
| `stallCalls` | `3` | Nudge after reasoning-only calls; 0 disables |
| `stallMinReasoningChars` | `1024` | Minimum reasoning length counted as a stall |
| `retryTemperature` | Unset | Temperature for the requests after a rescue |
| `retryReasoningEffort` | Unset | Reasoning effort for the requests after a rescue. **DSH 0.2.1.x only** — see the note below |
| `retryRequests` | `1` | Number of requests using those overrides |
| `language` | `auto` | `auto`, `zh` or `en` |

> **`retryReasoningEffort` has no effect on DSH 0.2.2 and later (0.3.x included).**
> From 0.2.2 the host fixes provider, model and reasoning effort when it prepares a
> step, and an `agent/request` listener that changes the effort makes the step fail
> (`agent/request proposed reasoning effort … after step preparation fixed …`).
> On those hosts (detected by `agent.model.select`) the plugin leaves the effort
> alone, still applies `retryTemperature`, and logs one warning. Earlier versions
> of the plugin applied it anyway, so the resumed turn ended with that error.

The `detector` object adjusts thresholds; defaults usually suffice. See [advanced documentation](docs/advanced.md) for full examples, detection rules and offline tools.

## Updating

Install by npm name. Use DSH's version list when available. Otherwise, stop DSH and run:

~~~sh
dsh plugin --profile web add dsh-loop-rescue@latest
~~~

To migrate a GitHub dependency, back up the profile's `cordis.patch.yml`, remove the old package, add the npm name, and verify saved settings. Maintainer publishing instructions are in [PUBLISHING.md](PUBLISHING.md).

## Known limitations

- The committed message contains the pruned content; redrawing already streamed output depends on the DSH front end.
- Open tool calls prevent a cut, keeping incomplete arguments from executing.
- Repeated tool use across separate steps is outside the detector's scope.
- Saved history is not rewritten automatically. Close DSH and retain backups before offline cleaning.
- Sampling overrides require support from the model adapter.

## Development

~~~sh
npm ci --ignore-scripts --legacy-peer-deps
npm test
~~~

CI covers DSH 0.2.1-rc.3 and an alpha runtime, each on Node.js 24 and 26. Entry point: [src/index.js](src/index.js); detector: [src/detector.js](src/detector.js).

## Related projects

More DeepSeek Harness (DSH) projects from [@citydirector](https://github.com/citydirector):

| Project | Kind | What it does |
|---|---|---|
| [DSH-build](https://github.com/citydirector/DSH-build) | Build | Portable and desktop Windows builds of DSH, patched, smoke-tested and released daily |
| [dsh-remote-access-proxy](https://github.com/citydirector/dsh-remote-access-proxy) | Plugin | Use the DSH Web GUI from your phone, tablet, or another computer |
| [deepinfra-fusion-proxy](https://github.com/citydirector/deepinfra-fusion-proxy) | Plugin | DeepInfra Standard / Flex switching with automatic fallback, per session |
| [dsh-pwsh-plugin](https://github.com/citydirector/dsh-pwsh-plugin) | Plugin | Persistent pwsh session tool (`pwsh_run`), plus a WSL write boundary for `bash` |
| [ui-locate-mcp](https://github.com/citydirector/ui-locate-mcp) | MCP plugin | Pixel-exact coordinates for on-screen text and icons, for desktop automation |
| [dsh-session-manager](https://github.com/citydirector/dsh-session-manager) | Offline tool | Upgrade, archive, trash, loop cleanup and repair for DSH sessions |

## License

[Apache License 2.0](LICENSE); see also [NOTICE](NOTICE). Releases and commits before the switch from MIT remain available under the MIT License.
