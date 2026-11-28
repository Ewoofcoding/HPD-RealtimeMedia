# Packages

Every HPD-RealtimeMedia package, what it is for, and what it depends on. This page is for developers choosing what to reference and for anyone who needs the dependency graph.

| You are building | Reference |
| --- | --- |
| A server that answers browser calls over HTTP with ASP.NET Core | `HPD-RealtimeMedia` and `HPD-RealtimeMedia.AspNetCore` |
| A server with another web framework, or your own signaling | `HPD-RealtimeMedia` |
| A browser page that calls the server | `@hpd/realtime-media-client` |
| A call with your own DTLS implementation | `HPD-Audio.WebRTC` |

Most apps need the first three:

```bash
dotnet add package HPD-RealtimeMedia
dotnet add package HPD-RealtimeMedia.AspNetCore
npm install @hpd/realtime-media-client
```

`HPD-RealtimeMedia` brings the call API, BouncyCastle DTLS, G.711, Opus, and the bundled libopus. `HPD-RealtimeMedia.AspNetCore` maps a `WebRtcAudioCallEndpoint` to HTTP. The other .NET packages arrive through these two; reference one directly only when you work with that layer.

## The Main Path

The packages a call loads, from the top. An arrow means "references directly".

```text:no-line-numbers
HPD-RealtimeMedia.AspNetCore --> HPD-Audio.WebRTC

HPD-RealtimeMedia
 +--> HPD-Audio.WebRTC
 |     +--> HPD-Media.WebRTC --> Rtcp, Rtp, Sdp, Transport
 |     +--> HPD-Media.Srtp ----> Transport, Diagnostics
 |     +--> HPD-Media.Rtp.Audio.Sdp --> Rtp.Audio, Sdp, Codecs
 |     +--> HPD-Media.Rtp.Audio ------> Rtp, Codecs
 |     +--> HPD-Media.Rtcp ----> Rtp, Diagnostics
 |     +--> HPD-Media.Sdp
 |     +--> HPD-Media.Transport --> HPD-Buffers
 |     +--> HPD-Audio.Codecs.G711 --> Codecs, Primitives, Diagnostics
 |     +--> HPD-Audio.Codecs -------> Primitives, HPD-Buffers
 |     +--> HPD-Audio.Primitives ---> HPD-Buffers
 +--> HPD-Media.Dtls.BouncyCastle --> Transport
 +--> HPD-Audio.Codecs.Opus --------> Codecs, Primitives
 +--> HPD-Audio.Codecs.Opus.Native    (native libopus only)
```

Short names drop the `HPD-Media.` or `HPD-Audio.` prefix. `HPD-Audio.WebRTC` does not reference a DTLS implementation or Opus; `HPD-RealtimeMedia` adds both. The architecture tests in the framework repository pin every direct reference shown here and check that the graph has no cycles.

## Call And Hosting

| Package | Namespace | What it is for | Direct dependencies |
| --- | --- | --- | --- |
| `HPD-RealtimeMedia` | `HPD.RealtimeMedia` | One install for WebRTC audio calls: `WebRtcAudioCallDefaults`, with BouncyCastle DTLS, Opus with the bundled libopus, and G.711 wired in. | `HPD-Audio.WebRTC`, `HPD-Media.Dtls.BouncyCastle`, `HPD-Audio.Codecs.Opus`, `HPD-Audio.Codecs.Opus.Native` |
| `HPD-RealtimeMedia.AspNetCore` | `HPD.RealtimeMedia.AspNetCore` | Maps a `WebRtcAudioCallEndpoint` into ASP.NET Core: `POST` and `PATCH /offer`, problem bodies with the failure reason, and the OpenAPI document clients are generated from. | `HPD-Audio.WebRTC`; the `Microsoft.AspNetCore.App` framework; `Microsoft.AspNetCore.OpenApi` (10.0.15 on `net10.0`, 11.0.0 on `net11.0`) |
| `HPD-Audio.WebRTC` | `HPD.Audio.WebRTC` | `WebRtcAudioCall`, `WebRtcAudioCallEndpoint`, and `WebRtcAudioMediaSession`: the call assembled from the layers below, and the signaling JSON types. | `HPD-Audio.Codecs`, `HPD-Audio.Codecs.G711`, `HPD-Audio.Primitives`, `HPD-Media.Rtcp`, `HPD-Media.Rtp.Audio`, `HPD-Media.Rtp.Audio.Sdp`, `HPD-Media.Sdp`, `HPD-Media.Srtp`, `HPD-Media.Transport`, `HPD-Media.WebRTC` |

`@hpd/realtime-media-client` is the browser client, an npm package. It is described in [TypeScript Client API](/reference/typescript-client-api).

## Transport And Protocols

| Package | Namespace | What it is for | Direct dependencies |
| --- | --- | --- | --- |
| `HPD-Media.WebRTC` | `HPD.Media.WebRTC` | SDP offer and answer negotiation, ICE, STUN, and TURN, including `IceServerOptions` and `IceGatheringPolicy`. | `HPD-Media.Rtcp`, `HPD-Media.Rtp`, `HPD-Media.Sdp`, `HPD-Media.Transport` |
| `HPD-Media.Dtls.BouncyCastle` | `HPD.Media.Dtls.BouncyCastle` | The DTLS 1.2 handshake with the `use_srtp` extension (RFC 5764), backed by BouncyCastle. | `HPD-Media.Transport`; `BouncyCastle.Cryptography` 2.6.2 |
| `HPD-Media.Srtp` | `HPD.Media.Srtp` | SRTP packet protection. | `HPD-Media.Diagnostics`, `HPD-Media.Transport` |
| `HPD-Media.Transport` | `HPD.Media.Transport` | Datagram paths and their states, and the DTLS and SRTP contracts. | `HPD-Buffers` |
| `HPD-Media.Sdp` | `HPD.Media.Sdp` | SDP parsing and writing. | None |
| `HPD-Media.Rtp` | `HPD.Media.Rtp` | RTP packet parsing and writing. | `HPD-Buffers`, `HPD-Media.Diagnostics` |
| `HPD-Media.Rtp.Audio` | `HPD.Media.Rtp.Audio` | RTP audio packetization and depacketization. | `HPD-Audio.Codecs`, `HPD-Media.Rtp` |
| `HPD-Media.Rtp.Audio.Sdp` | `HPD.Media.Rtp.Audio.Sdp` | Maps SDP payload descriptions to RTP audio formats. | `HPD-Audio.Codecs`, `HPD-Media.Rtp.Audio`, `HPD-Media.Sdp` |
| `HPD-Media.Rtcp` | `HPD.Media.Rtcp` | RTCP packet parsing and writing, including sender and receiver reports. | `HPD-Media.Diagnostics`, `HPD-Media.Rtp` |
| `HPD-Media.Rtcp.Feedback` | `HPD.Media.Rtcp.Feedback` | RTCP feedback packets. A call does not use it. | `HPD-Media.Rtcp`, `HPD-Media.Rtp` |
| `HPD-Media.Rtcp.Twcc` | `HPD.Media.Rtcp.Twcc` | RTCP transport-wide congestion control feedback. A call does not use it. | `HPD-Media.Rtcp`, `HPD-Media.Rtp` |
| `HPD-Media.Rtp.Repair` | `HPD.Media.Rtp.Repair` | RTP repair and RTX packet handoff. A call does not use it. | `HPD-Media.Rtp`, `HPD-Media.Rtcp.Feedback` |

## Audio And Codecs

| Package | Namespace | What it is for | Direct dependencies |
| --- | --- | --- | --- |
| `HPD-Audio.Primitives` | `HPD.Audio.Primitives` | Decoded audio: `AudioFrame`, `AudioFormat`, `IAudioSource`, `IAudioSink`. | `HPD-Buffers` |
| `HPD-Audio.Codecs` | `HPD.Audio.Codecs` | Codec contracts, such as `IAudioCodecFactory`. | `HPD-Audio.Primitives`, `HPD-Buffers` |
| `HPD-Audio.Codecs.G711` | `HPD.Audio.Codecs.G711` | Managed G.711 PCMU and PCMA codecs. | `HPD-Audio.Codecs`, `HPD-Audio.Primitives`, `HPD-Media.Diagnostics` |
| `HPD-Audio.Codecs.Opus` | `HPD.Audio.Codecs.Opus` | Opus through a libopus loaded at run time: `LibOpusCodecProviderFactory` and `OpusCodecFactory`. | `HPD-Audio.Codecs`, `HPD-Audio.Primitives` |
| `HPD-Audio.Codecs.Opus.Native` | none | libopus 1.5.2 built from the pinned upstream source, one shared library per runtime identifier. It carries native files only, no assembly. See [Native libopus](/reference/native-libopus). | None |
| `HPD-Audio.Connections` | `HPD.Audio.Connections` | Lifecycle contracts for sessionful audio connections. A call does not use it. | `HPD-Audio.Primitives` |

## Infrastructure

| Package | Namespace | What it is for | Direct dependencies |
| --- | --- | --- | --- |
| `HPD-Buffers` | `HPD.Buffers` | Ownership contracts for retained byte buffers shared by the media layers. | None |
| `HPD-Media.Diagnostics` | `HPD.Media.Diagnostics` | Struct-event telemetry samples for the media layers. | `HPD-Events` |

`HPD-Media.Diagnostics` is the only package that references `HPD-Events`; the architecture tests enforce that. The call and endpoint emit no logs or metrics of their own; see [Debugging A Call](/guides/debugging-a-call).

## Target Frameworks

Every package targets `net10.0` and `net11.0`. You need .NET 10 or later.

## Native AOT

Every package sets `IsAotCompatible`, `EnableTrimAnalyzer`, and `EnableSingleFileAnalyzer`. The architecture tests fail if a package under the source tree leaves any of the three off. The signaling JSON is source-generated and the ASP.NET Core routes use the request delegate generator. See [Native AOT](/guides/native-aot) for publishing and for which targets were verified.

## Related

- [How A Call Works](/concepts/how-a-call-works): what each layer does during a call.
- [WebRtcAudioCall](/reference/webrtc-audio-call): the call API in `HPD-Audio.WebRTC`.
- [Native libopus](/reference/native-libopus): what `HPD-Audio.Codecs.Opus.Native` carries.
- [Compatibility](/reference/compatibility): the browsers, platforms, and .NET versions verified.
