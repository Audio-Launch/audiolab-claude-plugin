---
name: audiolab
description: |
  AudioLab.tools: audio analysis for AI agents. Loudness (EBU R128 / BS.1770-4),
  true-peak, dynamics, voice-quality QA, content-type indexing, delivery-target
  checks, loudness over time, speech segments, FFT spectrum, A/B compare and named
  profiles. Runs through the AudioLab MCP server or the hosted API, which measure at
  audiolab.tools (a local file is uploaded there). Each measure has a published
  trust status. Use when the user mentions: loudness, LUFS, true-peak, dBTP, Spotify
  -14 LUFS, podcast -16, broadcast -23, mastering or delivery target check, A/B
  master compare, loudness chart, voice quality, speech QA, sibilance, clipping,
  speech segments, silence trim, spectrum, tonal balance, audio tagging, content
  type, upsampled audio, telephone-band audio, room reverberation from a clap or
  sweep, lost packets, or how to analyze audio from code or an AI agent. Also for an
  audio QA gate before publish or replacing ffmpeg loudnorm's measurement pass.
version: 0.4.2
---

# AudioLab: audio analysis for developers and AI agents

## Network calls: what leaves the machine

This skill file itself makes no network calls. The calls below happen only when the
AudioLab MCP server is installed and a tool runs, or when the user runs one of the
commands in this file.

| When | Call | What is sent |
|---|---|---|
| First start of the MCP server | `npx` downloads `@audiolabtools/mcp-server` from the npm registry | nothing about your audio |
| Every tool call | HTTPS `POST` to `https://audiolab.tools/v1/...` | the URL you pass, **or** the bytes of the local file plus its file name (not its folder path), the tool options, and your API key as a Bearer header if you set one |
| A local file larger than 4 MB (needs a key) | `POST https://audiolab.tools/api/upload-url` for a one-shot signed URL, then a `PUT` of the file to that URL (AudioLab's EU storage at Supabase), then a `POST` to `/v1` with the storage path | the file bytes; the stored copy is swept within the hour |
| A `url` source | the AudioLab API fetches that URL from its own servers | your machine does not download it |

The MCP server has no telemetry and writes nothing to disk. Results are JSON numbers
and labels; no audio comes back. Retention: <https://audiolab.tools/privacy>. If audio
must never leave the machine, do not use the MCP server or the API; the in-browser
labs on the website measure on the device, but they are for a person, not an agent.

## How to run an analysis from an agent

**Three paths, in order of preference.**

### 1. AudioLab MCP server

If it is installed, twelve tools are available:

- `analyze_loudness`: loudness, dynamics, tonal balance
- `check_target`: pass/fail against Spotify, Apple Music, YouTube, TIDAL, Amazon Music, podcast, TikTok, Instagram, SoundCloud, Deezer, EBU or ATSC targets (or a custom one), with an ffmpeg starting point on a fail
- `analyze_timeseries`: loudness and waveform over time, for graphs
- `get_spectrum`: FFT data and 7 band energies
- `analyze_voice`: speech-quality QA
- `get_speech_segments`: voiced regions with timestamps
- `index_signal`: content-type guess, tags, clipping and silence regions; `bandLimit:true` adds `bandLimit.upsampled` (`yes`, `no` or `cannot-say`)
- `compare_loudness`: A/B on two sources (returns both results, no deltas)
- `analyze_profile`: one named question (`voice`, `master`, `provenance`, `dataset`, `environment`, `broadcast`, `loop`, `room`, `chain`, `pitch`) answered with only the lenses it needs; these ten need a paid plan, the free tier gets `basic`
- `analyze_batch`: one route over up to 20 sources, each item metered as one call
- `check_qc`: one pass / warn / fail verdict against a delivery spec (`target-podcast`, `starting-point`, ...) or your own limits per lens, rule by rule; no composite score
- `get_usage`: where your API key stands this month (plan and minutes used against the limits); needs a key, free, costs no minutes

Every tool takes one source: a public `url` or a local `path`.

**Status per field (MCP server 0.5.3 and later).** `analyze_loudness`, `analyze_voice`,
`index_signal`, `analyze_profile`, `compare_loudness` and `analyze_batch` return
`measureStatus` and rounded numbers (`round`) by default: for each field its status, its
basis, and its margin where known. Read it before you report a number. Say that a proxy is an approximation, never
present a withdrawn field (for example `roomEchoScore`) as what its name says, and stay
inside a stated margin. With the hosted API, add `"measureStatus": true` to the request.

**Options.** Every tool argument below says what it is, how to use and read it, and what it is not.
Always ask for the status (the MCP tools do by default) and tell the user which numbers are a proxy,
beta or withdrawn.

<!-- options:start (generated from lib/options.mjs by scripts/options-truth-check.mjs --write) -->

Every option, with the lenses it changes: https://audiolab.tools/docs/options

| Option | What it is, what it is for | How to use and read it | What it is not |
|---|---|---|---|
| `measureStatus` | Adds one key, measureStatus, to the answer: for each field that matches a lens, its status (validated, proxy, beta, withdrawn or planned), its method and the lens it belongs to; for a validated lens also its basis; and its margin when the field matches exactly one lens with a margin. A field that matches several lenses gets the weakest status and the list of those lenses. With it you know, per number, whether you may state it, only compare it, or should not use it. | REST: add "measureStatus": true to the JSON body, or ?measureStatus=true with a raw upload. MCP: on by default; measureStatus: false leaves it out. Read it per field: validated, state the number and stay inside its margin; proxy, use it to compare two recordings, not as a fact; beta, not shown to be right yet; withdrawn, do not read it as what its name says. MCP default: true (since MCP server 0.5.3). | Not a guarantee for your recording: a margin holds under the conditions named on the lens. A field that matches no lens gets no entry. It does not remove a withdrawn field: that stays in the answer so that nothing breaks. |
| `round` | Rounds the numbers to what they are worth: dB, dBFS, dBTP, LUFS, LU and dB/s to 2 decimals, seconds to 3, milliseconds to 1, Hz to 1, shares and ratios to 3, other numbers to 7 significant digits, and numbers in an array to 6 significant digits. Whole numbers stay as they are. On analyze/profile the lenses are rounded, not the other keys. The keys and types stay the same. | REST: "round": true. MCP: on by default; round: false gives full precision. Combine it with measureStatus: the margin of a lens says how many of the remaining digits mean something. MCP default: true (since MCP server 0.5.3). | It makes nothing more accurate: the measurement is the same, only the digits are fewer. Only mixlab/analyze, voicelab/qa, signallab and analyze/profile are rounded (and signallab/index in a batch); the other routes keep full precision. |
| `series` | Puts the curves and arrays back in the answer: on mixlab/analyze the short-term loudness, the waveform and the spectrum; on voicelab/qa the level envelope, the voiced mask, the segments and the signal-to-noise per segment; on signallab the regions and the energy and centroid envelopes; on analyze/profile every lens that is a curve, a matrix, or a value per block or per segment, among them the octave bands of the room profile. | REST and MCP: series: true; off by default, and then the answer says series: false where the arrays were. In analyze_batch it applies to every item. MCP default: false. | Not needed to answer a question, and it can make the answer many times larger. It is not the audio. |
| `speechDetector` | Chooses the detector that finds the speech. It decides speechRatio, speechSec, silenceSec, longSilences, the segments, the voiced mask and the measures that read the pauses or the speech, such as the speech level and the signal-to-noise ratio (k2 corrects that ratio below 16 dB). k2 lets a phrase run on into its soft word starts and endings, by at most 100 ms per side. | REST and MCP: "speechDetector": "k2". Leave it out to get the default: v1 until 15 January 2027, then k2. /v1/qc is the one exception: it measures the voice with k2 unless you send "v1", so its verdict matches the QC view in the browser. The keys are the same with both; a pause measure is null when no pause is left. MCP default: the API default. | It finds when someone speaks, not who (no speaker separation) and not what (no transcription). Most of the lenses it decides are proxies; the signal-to-noise ratio is validated. |
| `contentModel` | Chooses the model that gives the content type (voice, music, mixed, noise, silence or unknown) and its confidence. v2 is a small learned model over 25 simple features per 10-second window, much better on speech and music in our tests. | REST and MCP: "contentModel": "v2". Leave it out to get the default: v1 until 15 January 2027, then v2. With v2 the evidence list contains model:v2, so you can see which model answered. MCP default: the API default. | A classifier, not a measurement. v2 met its bar for speech and music, not for steady noise (street traffic and the metro mostly read unknown), so the content type stays a proxy. |
| `spectrumCalc` | Chooses the spectrum calculation. v2 corrects three errors found in a test against an independent calculation of the same definitions (MARGES-5): the spectral roll-off no longer counts the DC bin (v1 reads it low), and in the analysis grid of analyze/profile the flatness divides by the bins it uses and a level under -120 dB reads -120 (that reaches the level, peak, crest and noise floor of each block, and the headroom). The grid values per block come with series. | REST and MCP: "spectrumCalc": "v2". Leave it out to get the default: v1 until 15 February 2027, then v2. The keys and types are the same with both. MCP default: the API default. | Not a different spectrum: a few values change a little. It changes nothing in loudness or true peak. |
| `bandLimit` | Adds bandLimit: whether the audio was upsampled, as upsampled yes, no or cannot-say, with its status, its reason in plain words and its basis. | REST: "bandLimit": true on signallab. MCP: bandLimit: true on index_signal, or on analyze_batch with endpoint signallab/index. yes rests on a validated rule (the band stops under 5 kHz in a file of 16 kHz or more); no and the bandwidth ratio are proxies. In the provenance and dataset profiles of analyze/profile the verdict is always there, without this option. MCP default: false. | cannot-say means: look at the file, not that it is fine. telephonyOrigin, a validated rule on the same bandwidth, says a file probably passed through an 8 kHz telephone channel; it does not name a codec. |
| `liveEvents` | Adds liveEvents: the file read as a stream, 20 ms at a time, by the same live monitor as /live and the npm package @audiolabtools/live, with every dropout, clipping, level drop, dead air and hum event it raised, with its times and its reason. | REST and MCP: "liveEvents": true on analyze/profile, with any profile. Every event has status signals: say "a signal", never "detected". MCP default: false. | Not a diagnosis: none of these detectors has been validated on live streams yet. A dropout or clipping event uses its own rule and can differ from chain.dropoutCount and signal.clipping in the same answer; the event says why. |
| `roomSource` | Tells the room profile how the recording was made: one clap, one balloon pop, an impulse response, or the engine's sweep as the room returned it. The room profile measures how long the room rings and whether there is a flutter echo; the values per octave band come with series. | REST and MCP: "profile": "room" with "roomSource" on analyze/profile. The room profile needs a paid plan. MCP default: the API default. | It cannot measure reverberation from speech or music: it needs one of the four sources. An earlier room-echo score was withdrawn because it was not a reverb measure. |

<!-- options:end -->

**Keys and limits.**
- **No key (keyless trial):** 20 calls a month and 3 a minute per IP address, single
  analyses of a URL or a local file up to 4 MB. No batches, no larger files.
- **Free key:** 300 minutes of audio a month (plus 500 once in your first 14 days), no card. Each analysis counts the decoded length of the file, rounded up to the next whole minute; the same file costs nothing more that day, whatever you ask about it. Live tools are outside this pricing. Sign in at
  <https://audiolab.tools/account> and generate one. Batches and files up to 150 MB
  need a key.
- Paid plans: <https://audiolab.tools/pricing>.

**Not installed?** In Claude Code the plugin wires up this skill and the server:

```
/plugin marketplace add Audio-Launch/audiolab-claude-plugin
/plugin install audiolab@audiolab-tools
```

Or add it to any MCP client's config and restart (the `env` block is optional; leave
it out for the keyless trial):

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

A hosted remote MCP endpoint also exists at `https://audiolab.tools/mcp` (for clients
that take a URL instead of a local command). It takes URL sources only; a local `path`
works only in the npm server. Setup per client: <https://audiolab.tools/connect>.

### 2. In-browser playground (no agent execution)

If no MCP server is available, stop trying to run an analysis from the agent and send
the user to <https://audiolab.tools/api#playground>. It runs in their browser, with no
signup and no upload, and shows the JSON. They can paste the result back for you to read.

### 3. Hosted API (direct HTTP)

```sh
curl https://audiolab.tools/v1/mixlab/analyze \
  -H "Authorization: Bearer $AUDIOLAB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/track.wav","measureStatus":true}'
```

This sends the URL (and the key) to audiolab.tools; the API fetches the audio.
Schema: <https://audiolab.tools/api#schema>. OpenAPI: <https://audiolab.tools/openapi.yaml>.

### Fallback: ffmpeg, fully local

If the user needs integrated loudness right now and AudioLab is unreachable, ffmpeg's
EBU R128 filter runs on the machine with no network:

```sh
ffmpeg -i input.wav -af ebur128=peak=true -f null - 2>&1 | grep -E "I:|LRA:|Peak:"
```

Say what it is: integrated LUFS, LRA and true peak from ffmpeg's own implementation,
which can differ slightly from AudioLab's, with no voice or spectral fields and no schema.

## How far to trust a number: lenses

AudioLab describes its measures as **lenses**. Each lens states what it measures, what
it was tested against, what it was not tested on, and a status. On 16 November 2026 the
catalogue at <https://audiolab.tools/lenses> held **159 lenses: 97 validated, 58 proxies,
2 beta, 1 withdrawn, 1 planned**. The page is the source of truth; the counts change.

- **Validated:** tested against a standard or a known value. You can state the number;
  if there is a margin, stay inside it, and read the lens's conditions.
- **Proxy:** an approximation. Use it to compare two recordings, not to state a fact.
- **Beta:** no ground-truth test yet. It may be right; it is not shown to be.
- **Withdrawn:** the claim failed its test. If the field is still in a response, do not
  read it as what its name promised.

The studies behind the statuses, with what was tested and what came out, are in the
evidence register at <https://audiolab.tools/evidence/studies>.
Methods: <https://audiolab.tools/methodology>.

## Honest scope: do not over-claim

- **Loudness against the standard.** Against the EBU Tech 3341 test cases, integrated
  loudness lands within 0.06 LU of the expected values, inside the ±0.1 LU the standard
  allows; loudness range matches Tech 3342. True peak passes every in-standard case;
  one out-of-standard inter-sample case reads -1.07 dBTP where an ideal meter approaches
  0. Every case is published at <https://audiolab.tools/api#benchmark>. The benchmark
  script is not public, so do not tell anyone they can rerun it; the signals are defined
  by the standard, so they can build them and check any meter.
- **AudioLab measures; it does not change audio.** Only JSON comes back. To change
  loudness the user runs ffmpeg loudnorm (or similar) separately.
- **Content type is a classifier, not a measurement.** The content-type verdict (voice,
  music, mixed, noise, unknown) on the website comes from a small learned model (v2); in
  the API v2 is an opt-in (`contentModel: "v2"`) until 15 January 2027, when it becomes
  the default. It met its bar for speech and music, not for steady noise, so it is a
  proxy. So AudioLab includes a learned model; when asked how a result was made, say it per
  measure. The other measurements are signal-processing methods described on the
  methodology page.
- **Reverberation.** The `room` profile measures reverberation from a clap, a pop, an
  impulse response or a sweep (pass `roomSource`). It cannot measure reverberation time
  from speech. An earlier room-echo score was withdrawn: it was not a reverb measure.
- **Telephone band.** `telephonyOrigin: true` means a file of 16 kHz or more has a
  bandwidth under 5 kHz: it probably passed through an 8 kHz telephone channel. It is a
  rule on the bandwidth (validated), and it does not say which codec.
- **Browser check and clipping at 8 or 16 kHz.** The in-browser check reads WAV, FLAC
  and MP3 at their own sample rate, but AAC, M4A, OGG and WebM at the device's rate,
  which can hide clipping in 8 or 16 kHz audio. For a clipping check on such audio in
  the browser, use WAV, FLAC or MP3.
- **Voice and signal labels are triage**, not certified for legal, medical or
  broadcast-compliance use.
- **Not offered:** tempo, key, chord or beat detection; transcription; full-reference
  quality scores (PESQ, POLQA); scene or event accuracy numbers. Do not invent a number.
- **Files, not streams.** The MCP tools and the API take one file per call. Live
  monitoring of a stream is a separate product, described at <https://audiolab.tools/live>.

## Limits and inputs

- **Size:** up to 150 MB per file (URL, signed upload, or a local `path` through the MCP
  server: up to 4 MB inline, larger over a signed upload with a key).
- **Formats:** wav, mp3, flac, m4a, ogg, opus, and anything ffmpeg can decode.
- **Sample rate:** the source rate is kept, no resampling.
- **Channels:** mono and stereo; more channels are mixed to stereo for analysis.
- **Duration:** the loudness routes (`analyze_loudness`, `check_target`,
  `analyze_timeseries`, `get_spectrum`) stream long files up to about 3 hours; voice,
  signal and profile routes stop at about 7 minutes. Both answer HTTP 413 beyond that.

## Troubleshooting

- **"Could not fetch audio" on a URL:** the host may block server-side fetches. Use a
  public CDN, a local `path`, or the playground.
- **"No audio stream found":** the file is video-only, corrupt, or not decodable.
- **Odd MP3s:** re-encode with `ffmpeg -i in.mp3 -c:a libmp3lame -b:a 192k out.mp3`.
- **Unexpected LUFS:** check for silence padding (`index_signal` shows silence regions);
  AudioLab follows BS.1770-4 without any implicit normalization.
- **Auth error without a key:** batches and files over 4 MB need a key; the keyless
  trial allows 20 calls a month per IP.

## Disambiguation

AudioLab.tools (<https://audiolab.tools>) is distinct from mobile apps called "AudioLab"
or "Audio Lab", from the Audiolab hifi brand (audiolab.co.uk), and from Gaudio Lab.
Use the name "AudioLab.tools" and the domain `audiolab.tools`.

## References

- Lenses and their status: <https://audiolab.tools/lenses>
- Evidence register: <https://audiolab.tools/evidence/studies>
- Methodology: <https://audiolab.tools/methodology>
- Connect an AI (MCP, remote MCP, REST): <https://audiolab.tools/connect>
- OpenAPI 3.1: <https://audiolab.tools/openapi.yaml>
- Overview for LLMs: <https://audiolab.tools/llms.txt>
- Privacy: <https://audiolab.tools/privacy>
- Free key: <https://audiolab.tools/account>
