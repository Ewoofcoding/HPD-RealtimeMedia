# WebRtcAudioCall

Every public member of `WebRtcAudioCall` and the types it uses: its options, codecs, states, failures, exception, and the ready-made defaults. This page is for developers who drive a call directly or need the exact behavior behind the endpoint.

| Type | Kind | Namespace | Summary |
| --- | --- | --- | --- |
| `WebRtcAudioCall` | class | `HPD.Audio.WebRTC` | One WebRTC audio call: ICE, offer and answer, DTLS-SRTP, RTP, RTCP, and the codecs. |
| `WebRtcAudioCallOptions` | record | `HPD.Audio.WebRTC` | Configures a call. |
| `WebRtcAudioCodec` | class | `HPD.Audio.WebRTC` | A codec a call may negotiate, with the Opus, PCMU, and PCMA presets. |
| `WebRtcAudioCallState` | enum | `HPD.Audio.WebRTC` | The call's state, named as `RTCPeerConnectionState` names it. |
| `WebRtcAudioCallFailure` | enum | `HPD.Audio.WebRTC` | Why a call operation failed. |
| `WebRtcAudioCallException` | class | `HPD.Audio.WebRTC` | A failed call operation, with the reason. |
| `WebRtcAudioCallDefaults` | static class | `HPD.RealtimeMedia` | Ready-made options with DTLS and codecs. |

All but `WebRtcAudioCallDefaults` are in the `HPD-Audio.WebRTC` package. `WebRtcAudioCallDefaults` is in `HPD-RealtimeMedia`.

## WebRtcAudioCall

```csharp
public sealed class WebRtcAudioCall : IAsyncDisposable
```

A call is created by one of two static methods: `AnswerAsync` answers a peer's offer, and `OfferAsync` makes an offer whose answer goes to `AcceptAnswerAsync`. The constructor is private.

The call connects in the background as soon as both descriptions are known. `InboundAudio` and `OutboundAudio` exist as soon as the codec is negotiated, before the call connects, so you can wire audio up front. Inbound audio arrives once the call connects; outbound frames written before that are dropped, not queued. Await `WaitForConnectedAsync` to learn the outcome.

Local candidates are gathered before the description is written, so `LocalDescription` carries all of them and ends with end-of-candidates. The call does not trickle its own candidates. Remote candidates can come in the peer's description or later through `AddRemoteCandidateAsync`.

| Member | Kind | Summary |
| --- | --- | --- |
| `AnswerAsync` | static method | Answers a remote offer and starts connecting. |
| `OfferAsync` | static method | Creates an offer. |
| `AcceptAnswerAsync` | method | Applies the answer to an offer from `OfferAsync` and starts connecting. |
| `RenegotiateAsync` | method | Answers a later offer from the peer, such as an ICE restart. |
| `AddRemoteCandidateAsync` | method | Adds a trickled remote candidate. |
| `WaitForConnectedAsync` | method | Waits until the call connects, or throws why it could not. |
| `ReadStateChangesAsync` | method | Reads state changes until the call closes. |
| `DisposeAsync` | method | Ends the call. |
| `LocalDescription` | property | The local SDP to send to the peer. |
| `State` | property | The call's state. |
| `Failure` | property | Why the call failed, or null. |
| `InboundAudio` | property | Decoded audio from the peer. |
| `OutboundAudio` | property | The sink for audio to send. |
| `Session` | property | The running media session once connected. |
| `RoundTripTime` | property | Round-trip time from the peer's RTCP reports. |
| `RemoteReceptionReport` | property | The peer's latest RTCP report about the audio this call sends. |
| `ReceivedRtpPackets` | property | RTP packets received and decoded. |
| `DroppedRtpPackets` | property | RTP packets dropped. |

### AnswerAsync

```csharp
public static async Task<WebRtcAudioCall> AnswerAsync(
    string offerSdp,
    WebRtcAudioCallOptions options,
    CancellationToken cancellationToken = default)
```

Answers a remote offer. The call takes the ICE controlled role. It gathers local candidates for up to `options.GatheringTimeout`, writes the answer into `LocalDescription`, applies the offer's candidates, and starts connecting. Send `LocalDescription` back to the peer.

**Returns** the call, which has moved to `Connecting`.

**Throws**

| Exception | When |
| --- | --- |
| `ArgumentNullException` | `offerSdp`, `options`, or `options.Dtls` is null. |
| `ArgumentException` | `options.Codecs` is empty. |
| `WebRtcAudioCallException` with `IceFailed` | No local candidate was gathered within `GatheringTimeout`. The message reads `No local ICE candidate was gathered; with relay-only, check the TURN server.` |
| `WebRtcAudioCallException` with `OfferRejected` | The offer could not be parsed, applied, or answered. |
| `WebRtcAudioCallException` with `NoCommonCodec` | The offer has no audio section with a codec in `options.Codecs`, or the negotiated audio has no usable codec. |
| `WebRtcAudioCallException` with `InvalidState` | The local answer was not accepted. |

When it throws after gathering, the call is disposed first.

### OfferAsync

```csharp
public static async Task<WebRtcAudioCall> OfferAsync(
    WebRtcAudioCallOptions options,
    CancellationToken cancellationToken = default)
```

Creates an offer. The call takes the ICE controlling role. It gathers local candidates for up to `options.GatheringTimeout` and writes the offer into `LocalDescription`. Send it to the peer, then pass the peer's answer to `AcceptAnswerAsync`. The call does not connect until then. See [Place A Call](/guides/place-a-call).

**Returns** the call, in state `New`.

**Throws**

| Exception | When |
| --- | --- |
| `ArgumentNullException` | `options` or `options.Dtls` is null. |
| `ArgumentException` | `options.Codecs` is empty. |
| `WebRtcAudioCallException` with `IceFailed` | No local candidate was gathered within `GatheringTimeout`. |
| `WebRtcAudioCallException` with `InvalidState` | The offer could not be written, or was not accepted as the local description. |

### AcceptAnswerAsync

```csharp
public async Task AcceptAnswerAsync(string answerSdp, CancellationToken cancellationToken = default)
```

Applies the peer's answer to an offer from `OfferAsync`, applies the answer's candidates, and starts connecting. The call moves to `Connecting`.

**Throws**

| Exception | When |
| --- | --- |
| `ArgumentNullException` | `answerSdp` is null. |
| `ObjectDisposedException` | The call was disposed. |
| `WebRtcAudioCallException` with `InvalidState` | No offer is waiting for an answer: the call was answered with `AnswerAsync`, or an answer was already accepted. |
| `WebRtcAudioCallException` with `AnswerRejected` | The answer could not be parsed or does not match the offer. |
| `WebRtcAudioCallException` with `NoCommonCodec` | The negotiated audio has no usable codec. |

### RenegotiateAsync

```csharp
public async Task<string> RenegotiateAsync(string offerSdp, CancellationToken cancellationToken = default)
```

Answers a later offer from the peer on a connected call. An offer with new ICE credentials is an ICE restart: the call moves to a new path while audio keeps flowing on the old one. During the move `State` reads `Connecting`, then returns to `Connected`. A restart that fails leaves the call on its old path. Other changes apply to the running call. Candidates in the offer are added to the call.

**Returns** the answer SDP to send back. `LocalDescription` is set to it as well.

**Throws**

| Exception | When |
| --- | --- |
| `ArgumentNullException` | `offerSdp` is null. |
| `ObjectDisposedException` | The call was disposed. |
| `WebRtcAudioCallException` with `InvalidState` | The call has not connected, or the local answer was not accepted. |
| `WebRtcAudioCallException` with `OfferRejected` | The offer could not be parsed, applied, or answered, or it carries no ICE credentials. |
| `WebRtcAudioCallException` with `NoCommonCodec` | The offer shares no codec with `Codecs`. |
| `WebRtcAudioCallException` with `RenegotiationRejected` | The offer changes the sending codec, which needs a new call. The call keeps running as before. |

See [Restart And Recovery](/guides/restart-and-recovery).

### AddRemoteCandidateAsync

```csharp
public async Task AddRemoteCandidateAsync(string candidate, string? sdpMid = null, CancellationToken cancellationToken = default)
```

Adds a trickled remote candidate: the `candidate:` line from the peer, as `RTCIceCandidate.candidate` gives it. An `a=` prefix is removed. An empty or whitespace string is the browser's end-of-candidates marker and is ignored.

**Throws**

| Exception | When |
| --- | --- |
| `ArgumentNullException` | `candidate` is null. |
| `ObjectDisposedException` | The call was disposed. |
| `ArgumentException` | The candidate could not be parsed, such as an unresolved mDNS name. |

`WebRtcAudioCallEndpoint.HandleCandidatesAsync` catches the `ArgumentException` and skips that candidate.

### WaitForConnectedAsync

```csharp
public async Task WaitForConnectedAsync(CancellationToken cancellationToken = default)
```

Completes when the call first reaches `Connected`. A failure after that point does not affect it; watch `Failure` or the end of `InboundAudio` instead.

**Throws**

| Exception | When |
| --- | --- |
| `WebRtcAudioCallException` with `IceFailed` | ICE found no working candidate pair. |
| `WebRtcAudioCallException` with `DtlsFailed` | The DTLS-SRTP handshake or the certificate fingerprint check failed. |
| `WebRtcAudioCallException` with `InvalidState` | The call was disposed before it connected. `Failure` stays null. |
| `OperationCanceledException` | `cancellationToken` was canceled. The call is not affected. |

### ReadStateChangesAsync

```csharp
public IAsyncEnumerable<WebRtcAudioCallState> ReadStateChangesAsync(CancellationToken cancellationToken = default)
```

Reads state changes until the call closes. Each transition is written once, starting with the first change after `New`. The sequence completes when the call is disposed, after `Closed`.

::: warning
The state stream has a single consumer: each change goes to one reader. Two readers split the changes between them. `WebRtcAudioCallEndpoint` already reads it for every call it runs, so an endpoint handler must not. In a handler, detect the end of a call by the inbound read loop finishing, then check `Failure`.
:::

### DisposeAsync

```csharp
public async ValueTask DisposeAsync()
```

Ends the call: stops media, releases the TURN allocation, and closes the socket. It disposes the DTLS certificate if the call created it. `InboundAudio` completes, so a reader can take the frames that already arrived and then sees the end. `State` becomes `Closed`, and the state stream completes. A second call does nothing.

### LocalDescription

```csharp
public string LocalDescription { get; private set; }
```

The local SDP to send to the peer: the answer from `AnswerAsync` or `RenegotiateAsync`, or the offer from `OfferAsync`. It carries every gathered local candidate and ends with end-of-candidates.

With default options it advertises one host candidate at `127.0.0.1`. Set `AdvertisedAddress` or use TURN for a peer on another machine; see [Network Scenarios](/guides/network-scenarios).

### State

```csharp
public WebRtcAudioCallState State { get; }
```

The call's current state. See [WebRtcAudioCallState](#webrtcaudiocallstate).

### Failure

```csharp
public WebRtcAudioCallFailure? Failure { get; }
```

Why the call failed, or null. Set only when the call moves to `Failed`, so only to `IceFailed` or `DtlsFailed`. The first reason stays. Failures thrown by method calls do not set it.

### InboundAudio

```csharp
public IAudioSource? InboundAudio { get; }
```

Decoded audio from the peer, as 16-bit PCM frames in the negotiated codec's sample rate and channel count: 48000 Hz and 2 channels for Opus, 8000 Hz and 1 channel for PCMU and PCMA. It buffers up to `InboundFrameCapacity` frames and drops frames beyond that. It completes when the call is disposed. `WebRtcAudioCallEndpoint` disposes a call that fails, so under the endpoint the read loop also finishes on failure.

Null when `WebRtcAudioCallOptions.InboundAudioSink` is set, or when the negotiated direction does not receive. For a call from `OfferAsync`, null until `AcceptAnswerAsync` applies the answer. See [Audio Frames](/concepts/audio-frames).

### OutboundAudio

```csharp
public IAudioSink? OutboundAudio { get; }
```

The sink for audio to send, in the same PCM format as `InboundAudio`. Write 20 ms frames (`SampleRate / 50` samples per channel); the Opus encoder also accepts 2.5 to 60 ms. Frames written before the call connects are dropped. `WriteAsync` throws `InvalidOperationException` when a frame cannot be encoded and sent; check its format and frame size.

Null when the negotiated direction does not send, and for a call from `OfferAsync` until `AcceptAnswerAsync` applies the answer.

### Session

```csharp
public WebRtcAudioMediaSession? Session { get; }
```

The running media session once connected, for anything the call does not expose; null before. See [Media Session](/guides/media-session).

### RoundTripTime

```csharp
public TimeSpan? RoundTripTime { get; }
```

The round-trip time from the peer's RTCP reports, or null before one. It stays null until the call has sent RTP. See [Call Quality](/guides/call-quality).

### RemoteReceptionReport

```csharp
public RtcpReceptionReportBlock? RemoteReceptionReport { get; }
```

The peer's latest RTCP report about the audio this call sends, or null before one. Like `RoundTripTime`, it stays null until the call has sent RTP. `RtcpReceptionReportBlock` is in `HPD.Media.Rtcp`.

### ReceivedRtpPackets

```csharp
public long ReceivedRtpPackets { get; }
```

The number of RTP packets received and decoded. 0 before the call connects.

### DroppedRtpPackets

```csharp
public long DroppedRtpPackets { get; }
```

The number of RTP packets dropped. 0 before the call connects.

## WebRtcAudioCallOptions

```csharp
public sealed record WebRtcAudioCallOptions
{
    public required Func<DtlsRole, ISecureHandshake> Dtls { get; init; }
    public IReadOnlyList<WebRtcAudioCodec> Codecs { get; init; } = [WebRtcAudioCodec.Pcmu()];
    public ReadOnlyMemory<IceServerOptions> IceServers { get; init; }
    public IceGatheringPolicy IcePolicy { get; init; } = IceGatheringPolicy.All;
    public IPAddress BindAddress { get; init; } = IPAddress.Any;
    public IPAddress? AdvertisedAddress { get; init; }
    public X509Certificate2? Certificate { get; init; }
    public IReadOnlyList<SrtpProtectionProfile> SrtpProfiles { get; init; } =
        [SrtpProtectionProfile.AeadAes128Gcm, SrtpProtectionProfile.Aes128CmHmacSha1_80];
    public TimeSpan RtcpInterval { get; init; } = TimeSpan.FromSeconds(5);
    public IAudioFrameViewSink? InboundAudioSink { get; init; }
    public int InboundFrameCapacity { get; init; } = 50;
    public TimeSpan GatheringTimeout { get; init; } = TimeSpan.FromSeconds(5);
}
```

A record, so you adjust ready-made options with `with { ... }`. The defaults in the table are the record's own; `WebRtcAudioCallDefaults.Options` sets `Dtls` and `Codecs` for you.

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `Dtls` | `Func<DtlsRole, ISecureHandshake>` | required | Creates the DTLS-SRTP handshake for a call in the role the SDP gives it. `BouncyCastleDtlsSrtpHandshake.ForCalls()` is the implementation the defaults use. |
| `Codecs` | `IReadOnlyList<WebRtcAudioCodec>` | `[WebRtcAudioCodec.Pcmu()]` | The codecs to offer or accept, in preference order. Must not be empty. |
| `IceServers` | `ReadOnlyMemory<IceServerOptions>` | empty | STUN and TURN servers. Only `turn:` entries produce a candidate (a relay candidate); a `stun:` entry gathers nothing on the server. |
| `IcePolicy` | `IceGatheringPolicy` | `All` | Which local candidates are gathered: `All`, `HostOnly`, or `RelayOnly`. `RelayOnly` hides the host candidate. |
| `BindAddress` | `IPAddress` | `IPAddress.Any` | The local address to bind. The UDP port is always ephemeral; no option pins it. |
| `AdvertisedAddress` | `IPAddress?` | null | The address to advertise in the host candidate when `BindAddress` is a wildcard. With the default `BindAddress` and no `AdvertisedAddress`, the host candidate is `127.0.0.1`. |
| `Certificate` | `X509Certificate2?` | null | The DTLS certificate. Null creates a fresh self-signed ECDSA P-256 certificate per call. |
| `SrtpProfiles` | `IReadOnlyList<SrtpProtectionProfile>` | `AeadAes128Gcm`, `Aes128CmHmacSha1_80` | The SRTP profiles, in preference order. |
| `RtcpInterval` | `TimeSpan` | 5 seconds | The mean RTCP report interval. |
| `InboundAudioSink` | `IAudioFrameViewSink?` | null | Receives decoded inbound frames directly on the receive loop, with no copy and no queue. Frames are valid only during the call. When set, `InboundAudio` is null. See [Allocation-Free Audio](/guides/allocation-free-audio). |
| `InboundFrameCapacity` | `int` | 50 | How many decoded frames `InboundAudio` buffers before dropping. |
| `GatheringTimeout` | `TimeSpan` | 5 seconds | How long gathering local candidates may take before the description is written with what was found. |

`DtlsRole`, `ISecureHandshake`, and `SrtpProtectionProfile` are in `HPD.Media.Transport`. `IceServerOptions` and `IceGatheringPolicy` are in `HPD.Media.WebRTC`. `IAudioFrameViewSink` is in `HPD.Audio.Primitives`.

ICE consent timing is not configurable here: a connected call shows `Disconnected` about 8 seconds after consent stops and fails with `ice_failed` about 16 seconds after. Every option is explained with examples in [Call Options](/guides/call-options).

## WebRtcAudioCodec

```csharp
public sealed class WebRtcAudioCodec
{
    public required SdpRtpMap RtpMap { get; init; }
    public string? FmtpParameters { get; init; }
    public required IAudioCodecFactory Factory { get; init; }

    public static WebRtcAudioCodec Opus(IAudioCodecFactory opus);
    public static WebRtcAudioCodec Pcmu();
    public static WebRtcAudioCodec Pcma();
}
```

An audio codec a call may negotiate: its SDP description and the factory that runs it.

| Member | Type | Description |
| --- | --- | --- |
| `RtpMap` | `SdpRtpMap` | The SDP `rtpmap`: payload type, encoding name, clock rate, and channels. `SdpRtpMap` is in `HPD.Media.Sdp`. |
| `FmtpParameters` | `string?` | The SDP `fmtp` parameters, or null. |
| `Factory` | `IAudioCodecFactory` | Creates the encoder and decoder. `IAudioCodecFactory` is in `HPD.Audio.Codecs`. |

The presets:

| Preset | Payload type | `rtpmap` | `fmtp` | Factory |
| --- | --- | --- | --- | --- |
| `Opus(opus)` | 111 | `opus/48000/2` | `minptime=10;useinbandfec=1` | The factory you pass, usually `new OpusCodecFactory(libOpusFactory)` |
| `Pcmu()` | 0 | `PCMU/8000` | none | `G711CodecFactory` |
| `Pcma()` | 8 | `PCMA/8000` | none | `G711CodecFactory` |

`Opus` matches the way browsers offer Opus, with in-band FEC. PCMU and PCMA use their static payload types. See [Codecs](/guides/codecs).

## WebRtcAudioCallState

```csharp
public enum WebRtcAudioCallState
{
    New,
    Connecting,
    Connected,
    Disconnected,
    Failed,
    Closed
}
```

| Value | Meaning |
| --- | --- |
| `New` | Created; not yet connecting. A call from `OfferAsync` stays here until `AcceptAnswerAsync`. |
| `Connecting` | Both descriptions are known and ICE and DTLS are running, or an ICE restart is moving the call to a new path. |
| `Connected` | Media can flow. |
| `Disconnected` | ICE consent on the current path has lapsed; the call may return to `Connected` or fail. |
| `Failed` | ICE or DTLS failed; `Failure` holds the reason. Only `Closed` can follow. |
| `Closed` | The call was disposed. Nothing follows. |

## WebRtcAudioCallFailure

```csharp
[JsonConverter(typeof(JsonStringEnumConverter<WebRtcAudioCallFailure>))]
public enum WebRtcAudioCallFailure
{
    OfferRejected,
    AnswerRejected,
    NoCommonCodec,
    IceFailed,
    DtlsFailed,
    RenegotiationRejected,
    InvalidState,
    UnknownCall,
    Busy,
    InvalidRequest
}
```

Each member serializes to a snake_case wire name through `JsonStringEnumMemberName`, such as `UnknownCall` to `unknown_call`.

| C# name | Wire name | Meaning |
| --- | --- | --- |
| `OfferRejected` | `offer_rejected` | The remote offer could not be parsed or applied. |
| `AnswerRejected` | `answer_rejected` | The remote answer could not be parsed or applied. |
| `NoCommonCodec` | `no_common_codec` | The peer offered no audio codec this call accepts. |
| `IceFailed` | `ice_failed` | ICE found no working candidate pair. |
| `DtlsFailed` | `dtls_failed` | The DTLS-SRTP handshake or the certificate fingerprint check failed. |
| `RenegotiationRejected` | `renegotiation_rejected` | A renegotiation asked for something a running call cannot change, such as the sending codec. |
| `InvalidState` | `invalid_state` | The operation does not fit the call's current state. |
| `UnknownCall` | `unknown_call` | An endpoint request named a call it does not have. |
| `Busy` | `busy` | An endpoint in single-call mode already has a call. |
| `InvalidRequest` | `invalid_request` | A signaling request was not valid JSON or lacked a required member. |

Causes, HTTP statuses, and fixes for each reason are in [Failure Reasons](/reference/failure-reasons).

## WebRtcAudioCallException

```csharp
public sealed class WebRtcAudioCallException(WebRtcAudioCallFailure reason, string message) : Exception(message)
{
    public WebRtcAudioCallFailure Reason { get; }
}
```

A failed call operation. `Reason` holds why; `Message` describes what went wrong with this operation. `WebRtcAudioCall` and `WebRtcAudioCallEndpoint` throw it, and `WaitForConnectedAsync` throws it for a call that could not connect.

## WebRtcAudioCallDefaults

```csharp
public static class WebRtcAudioCallDefaults
{
    public static WebRtcAudioCallOptions Options { get; }
    public static IReadOnlyList<WebRtcAudioCodec> Codecs { get; }
    public static string? OpusVersion { get; }
}
```

Ready-made settings for `WebRtcAudioCall` and `WebRtcAudioCallEndpoint`, in the `HPD-RealtimeMedia` package.

| Member | Description |
| --- | --- |
| `Options` | Call options with `Dtls = BouncyCastleDtlsSrtpHandshake.ForCalls()` and `Codecs` from the `Codecs` property. Every other option keeps the record's default. A new instance is returned on each read; adjust it with `with { ... }`. |
| `Codecs` | Opus, then PCMU, when libopus loads; PCMU alone when it does not, for example on a platform without a bundled build. |
| `OpusVersion` | The loaded libopus version, such as `libopus 1.5.2`, or null when Opus is unavailable. |

libopus is loaded once, on first use, and the factory is shared by every call. Reading `Options` evaluates `Codecs`, which loads libopus, even if you then replace `Codecs`. Where it looks for libopus is in [Native libopus](/reference/native-libopus#how-the-library-is-found).

## Related

- [WebRtcAudioCallEndpoint](/reference/webrtc-audio-call-endpoint): runs calls from HTTP signaling.
- [Call Options](/guides/call-options): when to change each option.
- [Failure Reasons](/reference/failure-reasons): every reason, where it surfaces, and how to respond.
- [How A Call Works](/concepts/how-a-call-works): the layers behind these members.
