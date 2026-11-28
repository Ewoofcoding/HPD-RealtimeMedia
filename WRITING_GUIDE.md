# Writing guide

Every page in this site follows this guide. Writers read it in full before writing; the
validator checks every page against it.

## Ground rules

1. **Facts come from the seed sources, never memory.** Every type, member, option, default,
   wire name, HTTP status, and RFC you mention must be found in a seed source below. Before
   using an identifier, find it in the source (grep). If you cannot find it, do not write it.
2. **Code compiles.** C# samples compile against the current packages; TypeScript samples
   type-check against `@hpd/realtime-media-client`. Copy shapes from the tests and the
   framework README rather than inventing call patterns.
3. **Present tense, current API.** Describe the API as it is. No "new", "now", "no longer",
   "previously", version history, or roadmap. Only `changelog/` pages describe change.
4. **Standalone.** HPD-RealtimeMedia is documented on its own. Never mention HPD Agent or any
   other HPD framework.
5. **Stay in scope.** Write only the pages assigned to you. Do not edit other pages, the theme,
   the config, the homepage, or this guide.

## Voice

- Second person, plain words, short sentences. One idea per paragraph.
- Say what something does, not how good it is. No hype: no "seamless", "powerful",
  "blazing", "effortless", "simply", "just", "easily", "robust", "cutting-edge".
- Name things exactly as the code does: `WebRtcAudioCall`, `InboundAudio`, `pc_id`,
  `unknown_call`. Put identifiers, paths, commands, and wire values in backticks.
- Spell out what is not supported when a reader would reasonably expect it.
- US spelling. "Opus", "G.711", "PCMU", "PCMA", "ICE", "STUN", "TURN", "DTLS", "SRTP", "RTP",
  "RTCP", "SDP", "NAT", "Native AOT", ".NET 10".
- Browsers: say Chrome where behavior was verified in Chrome. Do not claim other browsers were
  tested.

## Page format

- File names: kebab-case `.md`. No frontmatter.
- One `#` heading: the page title in Title Case, matching the sidebar text exactly.
- First paragraph, one or two sentences: what the page does or explains, and who it is for.
- `##` and `###` headings in Title Case ("Run The Server", "You Succeeded If").
- Code fences always carry a language: `csharp`, `ts`, `html`, `xml`, `dockerfile`, `yaml`, `bash`, `json`, `http`, `text`.
  Use `text` for diagrams and expected output.
- Diagrams and expected output use `text:no-line-numbers` fences; diagrams are plain ASCII boxes
  and arrows, under 80 columns.
- Tables for options, members, reasons, and comparisons: one row per item.
- Callouts sparingly, at most two per page: `::: tip`, `::: warning`, `::: info`, closed by `:::`.
- Links: root-absolute without `.md`, for example `/concepts/securing` or
  `/guides/turn-and-relay#relay-only-calls`. Link only to pages that exist; the
  sidebar structure in `.vitepress/config.js` lists them, and the build fails on a dead link. Link the first mention of a concept on each page, not every mention.
- End every page with `## Next` (or `## Related` on reference pages): two to four links with a
  few words on why to go there.
- Length: Start Here pages 400 to 900 words; concepts 600 to 1,200; guides 500 to 1,100;
  reference as long as the facts require.

## Templates

### Start Here page (a tutorial)

```text
# Title
One-sentence purpose.

## Prerequisites        what is needed, and what is not
## <Steps>              one ## per step, commands then complete code
## Run It
## You Succeeded If     the exact output or behavior to see
## What Happens         the code explained in order, one short paragraph per piece
## Troubleshooting      three to five likely failures, each a ### with the fix
## Next
```

### Concept page

```text
# Title
One-sentence purpose.

## What Needs Solving               the problem, without HPD names
## How HPD-RealtimeMedia Solves It  the mechanism, the types involved, a text diagram
## <optional deeper sections>
## Where To Learn More              RFCs and specs as links, one line each
## Next
```

### Guide page

```text
# Title
One-sentence purpose: the task this page accomplishes.

## When To Use This
## <Steps or scenarios>   working code for each
## Options                table: option, type, default, effect (if the guide has options)
## Pitfalls               what goes wrong and how to tell
## Next
```

### Reference page

```text
# Title
One sentence on what is listed.

<the main table first>

## <one section per item or group, as needed>
## Related
```

## Known pitfalls to respect in samples

- `WebRtcAudioCall.ReadStateChangesAsync` has a single consumer: each change goes to one
  reader. `WebRtcAudioCallEndpoint` already reads it for every call it runs, so handlers must
  not. In a handler, detect the end of a call by the inbound read loop finishing, then check
  `call.Failure`.

## Verified facts

The validator confirmed these by running code in Chrome. Use them as stated, and keep pages
consistent with them.

- **Default addressing.** With default options a call binds `IPAddress.Any` on an ephemeral UDP
  port and advertises one host candidate at `127.0.0.1`. Chrome on the same machine connects to
  it. Any other browser needs `AdvertisedAddress` or TURN.
- **No server-side STUN.** A `stun:` entry in `IceServers` gathers nothing on the server. Only
  `turn:` entries produce a (relay) candidate. No option pins the UDP port.
- **macOS firewall.** A newly built app run with `dotnet run` can trigger "accept incoming network
  connections?"; until allowed, Chrome's connectivity checks get no response.
- **Frame formats.** Opus calls carry 48000 Hz, 2 channels (confirmed in Chrome); PCMU and PCMA
  carry 8000 Hz, 1 channel (confirmed from the code and loopback tests, not in Chrome); always
  16-bit little-endian PCM. Outbound frames are 20 ms (`SampleRate / 50`).
- **Hanging up.** The browser client's `close()` sends nothing to the server; the server's call
  ends when ICE consent expires, as `Failed` with `ice_failed`, and its inbound audio completes.
- **Mid-call failure in a handler.** The inbound read loop finishes, then `call.Failure` holds the
  reason.
- **Consent timing.** A connected call shows `Disconnected` about 8 s after consent stops and
  fails with `ice_failed` about 16 s after; these defaults are not configurable through
  `WebRtcAudioCallOptions`.
- **Relay candidates.** Every relay candidate is written with `raddr 0.0.0.0 rport 0`; relay-only
  additionally drops the host candidate.
- **Handler exceptions.** `WebRtcAudioCallEndpoint` discards exceptions thrown by the handler;
  catch and log inside the handler.
- **No diagnostics switch.** The call and endpoint emit no logs, `EventSource`, `Activity`, or
  metrics; observe a call through its properties.
- **RTCP needs sending.** `RoundTripTime` and `RemoteReceptionReport` stay null until the call has
  sent RTP (a Sender Report carries them).
- **Defaults load libopus.** Reading `WebRtcAudioCallDefaults.Options` evaluates `Codecs`, which
  loads libopus, even if you then replace `Codecs`.
- **Frame sizes.** Recommend 20 ms outbound frames; the Opus encoder also accepts 2.5 to 60 ms.
  Do not say Opus accepts only 20 ms.
- **Pipecat.** Say the JSON follows pipecat's SmallWebRTC shape; do not claim a pipecat client
  was run.
- **One sink for all calls.** `WebRtcAudioCallEndpoint` gives every call the same options, so one
  `InboundAudioSink` instance receives frames from every call.

## Pages already written

Link to these and stay consistent with them. Read the ones your pages build on before writing.

- Start Here: `getting-started/index`, `answer-a-browser-call` (the 25-line echo server with a
  plain RTCPeerConnection page), `call-from-the-browser`, `work-with-audio`, `troubleshooting`.
- Concepts: `how-a-call-works`, `signaling`, `connecting`, `securing`, `realtime-networking`,
  `audio-frames`, `glossary`.
- Guides: `network-scenarios`, `restart-and-recovery`, `turn-and-relay`, `codecs`,
  `call-quality`, `native-aot`, `debugging-a-call`.
- Clients: `clients/index`, `clients/typescript/index`, `clients/generate-a-client`,
  `clients/pipecat`.
- Reference: `failure-reasons`, `signaling-api`, `typescript-client-api`.

## Install commands and package names

Use these exactly:

```bash
dotnet add package HPD-RealtimeMedia
dotnet add package HPD-RealtimeMedia.AspNetCore
npm install @hpd/realtime-media-client
```

Namespaces: `HPD.RealtimeMedia`, `HPD.RealtimeMedia.AspNetCore`, `HPD.Audio.WebRTC`,
`HPD.Audio.Primitives`, `HPD.Audio.Codecs.Opus`, `HPD.Media.WebRTC`.

Requirements to state: .NET 10 or later. A browser with WebRTC (verified with Chrome).

Opus: libopus 1.5.2 is bundled by `HPD-Audio.Codecs.Opus.Native` for `osx-arm64`, `osx-x64`,
`linux-x64`, `linux-arm64`, and `win-x64`. On any other platform the defaults fall back to
PCMU, and `WebRtcAudioCallDefaults.OpusVersion` is null.

## Seed directory

Paths below are absolute. `FW` is
`/Users/localdmluser/Desktop/HPD-Agent/vendor/HPD-AI-Framework`, and `RM` is
`FW/dotnet/shared/src/HPD-RealtimeMedia`.

| Topic | Read |
| --- | --- |
| Overview, getting started, signaling, clients, libopus | `RM/README.md` |
| The call: options, states, failures, codecs presets | `RM/src/HPD-Audio.WebRTC/WebRtcAudioCall.cs` |
| The endpoint and its JSON types | `RM/src/HPD-Audio.WebRTC/WebRtcAudioCallEndpoint.cs` |
| The media session (lower level) | `RM/src/HPD-Audio.WebRTC/WebRtcAudioMediaSession.cs` |
| Defaults (DTLS, codecs, Opus version) | `RM/src/HPD-RealtimeMedia/WebRtcAudioCallDefaults.cs` |
| DTLS for calls | `RM/src/HPD-Media.Dtls.BouncyCastle/BouncyCastleDtlsSrtpHandshake.cs` (`ForCalls`) |
| ASP.NET Core mapping, problem JSON, OpenAPI | `RM/src/HPD-RealtimeMedia.AspNetCore/*.cs` |
| The signaling contract | `RM/contracts/hpd-realtime-media-v1.json` |
| Signaling examples (bodies, refusals) | `RM/contracts/conformance/signaling.json` |
| Audio frames and formats | `RM/src/HPD-Audio.Primitives/` (grep `AudioFrame`, `AudioFormat`, `IAudioSource`, `IAudioSink`, `AudioReadResult`) |
| Opus and libopus | `RM/src/HPD-Audio.Codecs.Opus/`, `RM/src/HPD-Audio.Codecs.Opus.Native/README.md`, `.../pack/prepare-libopus.cs` |
| G.711 | `RM/src/HPD-Audio.Codecs.G711/` |
| ICE, STUN, TURN options | `RM/src/HPD-Media.WebRTC/WebRtcContracts.cs` (large; grep `IceServerOptions`, `IceGatheringPolicy`, `IceDatagramPathOptions`) |
| Behavior proven by tests | `FW/dotnet/shared/test/HPD-RealtimeMedia/HPD.Media.Dtls.BouncyCastle.Tests/WebRtcAudioCallTests.cs`, `FW/dotnet/shared/test/HPD-RealtimeMedia/HPD.RealtimeMedia.AspNetCore.Tests/WebRtcAudioCallHttpTests.cs` |
| A complete server and page used against Chrome | `FW/dotnet/shared/test/HPD-RealtimeMedia/HPD.Media.WebRTC.BrowserHarness/Program.cs` and `index.html` |
| The TypeScript client | `FW/typescript/hpd-realtime-media-client/src/call.ts`, `src/http.ts`, `src/generated/models.ts`, `src/generated/services.ts`, `README.md`, `test/call.test.mjs` |
| Design reasons and known limits (internal; do not quote section or slice names) | `/Users/localdmluser/Desktop/HPD-Agent-InternalDocs/HPD-AI-Framework/HPD.Audio/investigation - webrtc/L4-remaining-implementation-proposal.md` |
| The page list and where each page fits | `/Users/localdmluser/Desktop/HPD-RealtimeMedia/.vitepress/config.js` (the sidebar structure) |

## Your report

When you finish, report:

1. The files you wrote.
2. Every C# and TypeScript sample, with the source file you copied its shape from.
3. Every factual claim you were not able to confirm in a seed source (ideally none).
4. Anything in the sources that contradicts the plan or this guide.
