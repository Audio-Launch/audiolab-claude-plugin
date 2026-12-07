# AudioLab: Claude Code plugin and marketplace

A [Claude Code](https://www.anthropic.com/claude-code) plugin that gives Claude (and
any MCP client) twelve audio-analysis tools from [AudioLab.tools](https://audiolab.tools):
loudness (EBU R128 / ITU-R BS.1770-4), true-peak, dynamics, tonal balance,
voice-quality QA, signal and content-type indexing, delivery-target checks, loudness
over time, speech segments, FFT spectrum, A/B compare, and named profiles.

Installing the plugin does two things:

1. Adds the **`audiolab` skill**, which tells Claude when and how to use AudioLab
   (MCP, hosted API, playground), how far to trust each number, and what is out of scope.
2. Wires up the **AudioLab MCP server** (`@audiolabtools/mcp-server`) and asks for an
   API key, which is optional.

## Network calls: what leaves your machine

The MCP server is a thin client: nothing is measured on your machine.

- **At first start**, `npx` downloads `@audiolabtools/mcp-server` from the npm registry.
- **Every tool call** is an HTTPS `POST` to `https://audiolab.tools/v1/...`. It carries
  the URL you gave, or the bytes of the local file plus its file name (not its folder
  path), the tool options, and your API key if you set one.
- **A local file over 4 MB** (needs a key) goes through a one-shot signed URL: a `POST`
  to `https://audiolab.tools/api/upload-url`, then a `PUT` of the file to AudioLab's EU
  storage at Supabase. The stored copy is swept within the hour.
- **A URL source** is fetched by the AudioLab API, not by your machine.

Only numbers and labels come back. The server has no telemetry and writes nothing to
disk. Retention: <https://audiolab.tools/privacy>. If audio must never leave the
machine, do not use this plugin; the in-browser labs on the website measure on the
device, but they are for a person, not an agent.

## Install (Claude Code)

```
/plugin marketplace add Audio-Launch/audiolab-claude-plugin
/plugin install audiolab@audiolab-tools
```

You are asked for an **AudioLab API key**. You can leave it empty:

- **Without a key** (keyless trial): 20 calls a month and 3 a minute per IP address,
  single analyses of a URL or a local file up to 4 MB.
- **With a free key**: 300 minutes of audio a month (plus 500 once in the first 14 days), no card. Sign in at
  <https://audiolab.tools/account> and generate one. Batches and files up to 150 MB
  need a key.

Then ask: *"check the loudness of this file"* or *"does this master hit Spotify's target?"*

## Manual MCP config (any MCP client)

```json
{
  "mcpServers": {
    "audiolab": {
      "command": "npx",
      "args": ["-y", "@audiolabtools/mcp-server"],
      "env": { "AUDIOLAB_API_KEY": "YOUR_AUDIOLAB_API_KEY" }
    }
  }
}
```

Leave out the `env` block for the keyless trial.

## Options

The tools take options (measureStatus and round are on by default; series, speechDetector, contentModel,
spectrumCalc, bandLimit, liveEvents and roomSource on request). Each one, with what it is, how to use it and what it
is not: <https://audiolab.tools/docs/options>.

## How far to trust the numbers

AudioLab describes its measures as lenses, each with a status: validated, proxy, beta,
withdrawn or planned. On 16 November 2026 there were 159 lenses: 97 validated, 58
proxies, 2 beta, 1 withdrawn, 1 planned. Current list: <https://audiolab.tools/lenses>.
The studies behind them: <https://audiolab.tools/evidence/studies>.

## Repo layout

```
.claude-plugin/marketplace.json   the marketplace (lists the audiolab plugin)
audiolab/                         the plugin
  .claude-plugin/plugin.json      manifest, MCP server, optional key prompt
  skills/audiolab/SKILL.md        the skill (triggers, network calls, trust, scope)
```

The skill also works on its own: copy `audiolab/skills/audiolab/SKILL.md` into
`~/.claude/skills/audiolab/`.

This repo contains no engine code: only the skill, the manifests, and an MCP config
that calls the hosted API.

## License

MIT. The plugin and skill are free to copy and fork; the analysis API behind them has
a free tier and paid plans.
