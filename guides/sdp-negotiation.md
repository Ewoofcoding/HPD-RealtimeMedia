# SDP Negotiation

This guide runs the offer and answer yourself with `WebRtcSessionState`, `WebRtcSessionDescriptionBuilder`, and `WebRtcAudioMediaMap`, the types `WebRtcAudioCall` uses. It is for engineers who start a [media session](/guides/media-session) by hand, or who need to read or shape the SDP.

## When To Use This

Use these types when you compose the layers below `WebRtcAudioCall`, or when you need what the call keeps to itself: negotiation ids, glare handling, a non-default `a=setup`, a direction other than `sendrecv`, extra attributes, or the parsed descriptions. [Signaling](/concepts/signaling) explains what an offer and answer carry.

The three types split the work:

| Type | Package | Job |
| --- | --- | --- |
| `WebRtcSessionState` | `HPD-Media.WebRTC` | Tracks the offer/answer state, numbers offers, and completes a `WebRtcMediaGeneration` per exchange. Performs no I/O and is not thread-safe: call it from one signaling loop. |
| `WebRtcSessionDescriptionBuilder` | `HPD-Media.WebRTC` | Writes a local offer, or an answer to a parsed offer, from `WebRtcAudioSessionDescriptionOptions`. |
| `WebRtcAudioMediaMap` | `HPD-Audio.WebRTC` | Turns a generation into the RTP payload map and direction a media session uses. |

## Describe The Local Side

Both offers and answers start from `WebRtcAudioSessionDescriptionOptions`. This builds the description `WebRtcAudioCall` writes, from a list of `WebRtcAudioCodec`, the ICE factory's credentials, the DTLS certificate, and the gathered candidates:

```csharp
using System.Security.Cryptography.X509Certificates;
using HPD.Audio.WebRTC;
using HPD.Media.Sdp;
using HPD.Media.Transport;
using HPD.Media.WebRTC;

public static class LocalDescription
{
    // The same description WebRtcAudioCall writes: your codecs in order, ICE credentials,
    // the certificate's fingerprint, and every local candidate.
    public static WebRtcAudioSessionDescriptionOptions Create(
        IReadOnlyList<WebRtcAudioCodec> codecs,
        IceCredentials localIce,
        X509Certificate2 certificate,
        IReadOnlyList<IceCandidate> localCandidates) => new()
    {
        LocalIceCredentials = localIce,
        LocalCertificate = new LocalCertificate { Certificate = certificate },
        PayloadTypes = codecs.Select(codec => codec.RtpMap.PayloadType).ToArray(),
        RtpMaps = codecs.Select(codec => codec.RtpMap).ToArray(),
        Fmtps = codecs
            .Where(codec => codec.FmtpParameters is not null)
            .Select(codec => new SdpFmtp { PayloadType = codec.RtpMap.PayloadType, Parameters = codec.FmtpParameters! })
            .ToArray(),
        LocalCandidates = localCandidates.ToArray(),
        EndOfCandidates = true
    };
}
```

`localIce` is the ICE factory's `LocalCredentials` and `localCandidates` are its gathered candidates; [ICE Agent](/guides/ice-agent#create-a-factory-and-gather) shows both.

## Answer An Offer

Apply the remote offer, write the answer, then record it. Recording it completes the generation:

```csharp
using HPD.Media.Sdp;
using HPD.Media.WebRTC;

public static class Answering
{
    public static (WebRtcMediaGeneration Generation, string AnswerSdp) Answer(
        WebRtcSessionState state,
        string offerSdp,
        WebRtcAudioSessionDescriptionOptions local)
    {
        var offer = new WebRtcSessionDescription { Type = WebRtcSessionDescriptionType.Offer, Sdp = offerSdp };
        WebRtcSessionStatus status = state.ApplyRemoteOffer(offer, null, out WebRtcParsedSessionDescription parsed);
        if (status != WebRtcSessionStatus.Success)
        {
            throw new InvalidOperationException($"The offer was not applied ({status}).");
        }

        if (!WebRtcSessionDescriptionBuilder.TryCreateAnswer(parsed, local, new SdpWriter(), out WebRtcSessionDescription answer, out SdpStatus sdpStatus))
        {
            // Back to Stable, with the previous remote ICE credentials restored.
            state.ApplyRemoteRollback();
            throw new InvalidOperationException($"The offer could not be answered ({sdpStatus}).");
        }

        status = state.ApplyLocalAnswer(answer, out WebRtcMediaGeneration? generation);
        if (status != WebRtcSessionStatus.Success || generation is null)
        {
            throw new InvalidOperationException($"The answer was not accepted ({status}).");
        }

        return (generation, answer.Sdp);
    }
}
```

Create the state once per session: `new WebRtcSessionState(new WebRtcSessionStateOptions { SdpParser = new SdpParser() })`.

`TryCreateAnswer` accepts the first live audio m-line whose DTLS setup and codecs it can negotiate, and answers every other m-line as rejected (port 0, `inactive`) in the offer's order. It fails with `SdpStatus.UnsupportedMediaProfile` when no audio m-line qualifies or an m-line has an unknown media type; `WebRtcAudioCall` reports that as `no_common_codec`. Within the accepted m-line:

| Part | How the answer is chosen |
| --- | --- |
| Codecs | Your codecs that the offer also has, in your order, matched by encoding name, clock rate, and channel count, with the offer's payload type numbers. Payload types 0, 8, 9, 13, and 18 match without an `a=rtpmap` line. |
| fmtp | Your `Fmtps`, renumbered to the offer's payload types. |
| RTCP feedback, header extensions | Only those the offer also lists, with the offer's extension ids. |
| `a=setup` | `passive` to `active`, `active` to `passive`. To `actpass` it answers `active`, or `passive` when `Setup` is `WebRtcDtlsSetup.Passive`. |
| Direction | `sendrecv` gets your `Direction`; `sendonly` gets `recvonly` and `recvonly` gets `sendonly` when your `Direction` allows; anything else is `inactive`. |
| `a=mid`, BUNDLE | The offer's mid; a BUNDLE group only when the offer bundled that mid. |

## Make An Offer

The offering side writes the offer, records it to get a negotiation id, and applies the answer that names that id:

```csharp
using HPD.Media.Sdp;
using HPD.Media.WebRTC;

public static class Offering
{
    public static (string OfferSdp, string NegotiationId) CreateOffer(
        WebRtcSessionState state,
        WebRtcAudioSessionDescriptionOptions local)
    {
        if (!WebRtcSessionDescriptionBuilder.TryCreateOffer(local, new SdpWriter(), out WebRtcSessionDescription offer, out SdpStatus sdpStatus))
        {
            throw new InvalidOperationException($"The offer could not be written ({sdpStatus}).");
        }

        WebRtcSessionStatus status = state.ApplyLocalOffer(offer, out string negotiationId);
        if (status != WebRtcSessionStatus.Success)
        {
            throw new InvalidOperationException($"The offer was not recorded ({status}).");
        }

        return (offer.Sdp, negotiationId);
    }

    // Returns null for an answer to an older offer, or a repeat; ignore those.
    public static WebRtcMediaGeneration? AcceptAnswer(WebRtcSessionState state, string answerSdp, string negotiationId)
    {
        var answer = new WebRtcSessionDescription { Type = WebRtcSessionDescriptionType.Answer, Sdp = answerSdp };
        WebRtcSessionStatus status = state.ApplyRemoteAnswer(answer, negotiationId, out WebRtcMediaGeneration? generation);
        return status switch
        {
            WebRtcSessionStatus.Success => generation,
            WebRtcSessionStatus.StaleAnswer or WebRtcSessionStatus.DuplicateAnswer => null,
            _ => throw new InvalidOperationException($"The answer was rejected ({status}).")
        };
    }
}
```

`TryCreateOffer` writes one audio m-line with `Mid`, a BUNDLE group of that mid, and `a=setup:actpass` by default. Local offers are numbered `"1"`, `"2"`, and so on. Send the id with the offer and have the peer return it with the answer. An answer that names an older offer is `StaleAnswer`, a repeat is `DuplicateAnswer`, and an answer passed with a null id is not checked for either.

### Glare

When a remote offer arrives while your own offer is outstanding, `WebRtcSessionStateOptions.Polite` decides. A polite peer (the default) rolls its offer back, applies the remote one, and reports `NegotiationNeeded` once that exchange completes, so you offer again. An impolite peer returns `WebRtcSessionStatus.Glare` and keeps its offer. Exactly one side must be polite.

## Build The Media Map

A generation becomes a `WebRtcAudioMediaMap`. Pass the previous map on renegotiation:

```csharp
using HPD.Audio.WebRTC;
using HPD.Media.Rtp.Audio;
using HPD.Media.WebRTC;

public static class MediaMaps
{
    // Pass the previous generation's map on renegotiation, null the first time.
    public static WebRtcAudioMediaMap Create(WebRtcMediaGeneration generation, WebRtcAudioMediaMap? previous)
    {
        WebRtcAudioMediaMapStatus status = WebRtcAudioMediaMap.TryCreate(generation, previous, null, out WebRtcAudioMediaMap? map);
        if (status != WebRtcAudioMediaMapStatus.Success || map is null)
        {
            throw new InvalidOperationException($"The negotiated audio has no usable codec ({status}).");
        }

        return map;
    }

    public static string Describe(WebRtcAudioMediaMap map)
    {
        byte sending = map.NegotiatedMedia.PayloadTypes.Span[0];
        map.FormatMap.TryGetFormat(sending, out RtpAudioFormatBinding binding);
        return $"mid {map.Mid}, version {map.Version}, {map.LocalDirection}, " +
            $"sends payload type {sending} at {binding.EncodedFormat.SampleRate} Hz, {binding.EncodedFormat.ChannelCount} ch";
    }
}
```

The third argument selects an audio m-line by mid; null takes the first accepted one. `TryCreate` returns `AudioMediaNotFound` when the answer accepted no audio m-line, and `InvalidRtpAudioFormatMap` when its payloads do not form an RTP audio map.

The map reads the answer's accepted m-line. `LocalDirection` is that m-line's direction from your side, so `CanSend` and `CanReceive` follow it, and a media session sends with the first payload type in `NegotiatedMedia.PayloadTypes`. `Version` starts at 1 and rises only when the negotiated audio changes: payload types, codecs, fmtp, `ptime`, `maxptime`, header extensions, direction, or the m-line. A renegotiation that keeps all of these, such as an ICE restart, reuses the previous `FormatMap`.

## Renegotiation And ICE Generations

Each completed exchange produces a new `WebRtcMediaGeneration`, also available as `state.CurrentGeneration`:

| Member | Meaning |
| --- | --- |
| `Generation` | 1 for the first exchange, then one more for each. |
| `NegotiationId` | The id that tied offer and answer: your local offer's number, the id you passed to `ApplyRemoteOffer`, or `remote-1`, `remote-2`, and so on when you passed null. |
| `LocalRole` | `Offerer` or `Answerer`. |
| `Offer`, `Answer` | The parsed descriptions. |
| `LocalDescription`, `RemoteDescription` | The same two, by side. |
| `RemoteIceCredentials` | The peer's ICE username fragment and password for this generation. |
| `IceGeneration` | 1 at first; one more each time the remote ICE credentials change. |
| `IceRestart` | True when this exchange changed the remote ICE credentials. |

When `IceRestart` is true, restart ICE with `RemoteIceCredentials` (see [ICE Agent](/guides/ice-agent#restart)). Either way, build the next map from the session's current one and apply it with `UpdateMediaMap` (see [Media Session](/guides/media-session#apply-a-renegotiation)).

`WebRtcAudioCall` compares the offer's ufrag itself before writing the answer, because the answer must carry the rotated local credentials. Do the same: when the parsed offer's credentials differ from the current ones, begin the ICE restart, then write the answer with the factory's new `LocalCredentials`.

## Trickled Candidates

`WebRtcAudioCall` passes trickled candidates straight to ICE. The session state can also sort them: it holds candidates that arrive before a remote description supplies ICE credentials, or while your own ICE restart offer awaits its answer, and drops candidates whose `ufrag` attribute names a retired ICE generation:

```csharp
using HPD.Media.WebRTC;

public static class Trickle
{
    // A candidate from your signaling, such as "candidate:1 1 udp 2122260223 192.0.2.4 54400 typ host".
    public static async Task AddAsync(
        WebRtcSessionState state,
        IIceDatagramPathFactory ice,
        string line,
        string? sdpMid,
        CancellationToken cancellationToken = default)
    {
        if (!IceCandidateParser.TryParse(line, sdpMid, out IceCandidate candidate, out IceCandidateRejectReason reason))
        {
            throw new ArgumentException($"The candidate could not be parsed ({reason}).", nameof(line));
        }

        state.AddRemoteCandidate(candidate, out WebRtcRemoteCandidateDisposition disposition);
        if (disposition == WebRtcRemoteCandidateDisposition.Accepted)
        {
            await ice.AddRemoteCandidateAsync(candidate, cancellationToken);
        }
    }

    // Call after applying a remote description: hands ICE what arrived too early.
    public static async Task DrainAsync(WebRtcSessionState state, IIceDatagramPathFactory ice, CancellationToken cancellationToken = default)
    {
        while (state.TryTakePendingRemoteCandidate(out IceCandidate candidate))
        {
            await ice.AddRemoteCandidateAsync(candidate, cancellationToken);
        }
    }
}
```

The disposition is `Accepted` (pass it to ICE now), `Queued` (released by `TryTakePendingRemoteCandidate`), or `Stale` (dropped). At most `MaxPendingRemoteCandidates` (256) are held, oldest dropped first. `AddRemoteEndOfCandidates` and `TryTakePendingEndOfCandidates` do the same for the end-of-candidates signal.

## Options

`WebRtcAudioSessionDescriptionOptions`:

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `LocalIceCredentials` | `IceCredentials` | required | Written as `a=ice-ufrag` and `a=ice-pwd`. |
| `LocalCertificate` | `LocalCertificate` | required | Its fingerprint is written as `a=fingerprint`. |
| `PayloadTypes` | `ReadOnlyMemory<byte>` | required | Payload types in preference order. |
| `RtpMaps` | `ReadOnlyMemory<SdpRtpMap>` | required | Encoding, clock rate, and channels per payload type. |
| `Fmtps` | `ReadOnlyMemory<SdpFmtp>` | empty | `a=fmtp` lines. |
| `RtcpFeedback` | `ReadOnlyMemory<SdpRtcpFeedback>` | empty | `a=rtcp-fb` lines. |
| `ExtMaps` | `ReadOnlyMemory<SdpExtMap>` | empty | RTP header extensions. |
| `LocalCandidates` | `ReadOnlyMemory<IceCandidate>` | empty | `a=candidate` lines. |
| `EndOfCandidates` | `bool` | false | Writes `a=end-of-candidates`. |
| `Setup` | `WebRtcDtlsSetup` | `ActPass` | The offer's `a=setup`; in an answer, only `Passive` changes the result. |
| `Direction` | `SdpMediaDirection` | `SendRecv` | The preferred direction. |
| `FingerprintAlgorithm` | `CertificateFingerprintAlgorithm` | `Sha256` | `Sha384` and `Sha512` also work. |
| `Mid` | `string` | `"0"` | The offer's mid; an answer uses the offer's. |
| `Origin`, `SessionName` | `string` | `- 0 0 IN IP4 127.0.0.1`, `-` | The `o=` and `s=` lines. |
| `Port`, `Protocol` | `int`, `string` | 9, `UDP/TLS/RTP/SAVPF` | The m-line. |
| `RtcpMux`, `RtcpReducedSize` | `bool` | true, true | `a=rtcp-mux` and `a=rtcp-rsize`. |
| `SsrcAttributes`, `Msids`, `Attributes` | `ReadOnlyMemory<...>` | empty | Extra media-level lines. |

`WebRtcSessionStateOptions`: `SdpParser` (required), `Polite` (true), `MaxPendingRemoteCandidates` (256).

### Statuses

| `WebRtcSessionStatus` | Meaning |
| --- | --- |
| `Success` | Applied. |
| `InvalidDescription` | Wrong type, or SDP that does not parse as WebRTC: every live m-line needs ICE credentials, a fingerprint, and `a=setup`, at media or session level. |
| `InvalidState` | Not allowed now, such as a second remote offer before answering the first. |
| `StaleAnswer`, `DuplicateAnswer` | An answer to an older offer, or a repeat; ignored. |
| `Glare` | An impolite peer ignored a colliding remote offer. |
| `Closed` | `Close` was called. |

`SdpStatus` is `Success`, `InvalidSyntax`, `UnsupportedVersion`, `DestinationTooSmall`, `UnsupportedAttribute`, `MissingRequiredAttribute`, or `UnsupportedMediaProfile`.

## Pitfalls

### Leaving The State In HaveRemoteOffer

If you cannot answer an applied offer, call `ApplyRemoteRollback`. Otherwise the state stays in `HaveRemoteOffer` and refuses the next offer with `InvalidState`.

### Candidates In The First M-Line

`WebRtcAudioCall` reads remote candidates and the fingerprint from `RemoteDescription.MediaDescriptions.Span[0]`, as these samples do. That fits a bundled offer whose first m-line is audio. For other offers, find the audio m-line by `map.Mid`.

### Parsing Without State

To inspect SDP without changing any state, call `WebRtcSdpNegotiation.TryParse` with an `SdpParser`. It returns the same `WebRtcParsedSessionDescription` the state produces.

## Next

- [Media Session](/guides/media-session): start DTLS, SRTP, and RTP with the generation and map.
- [ICE Agent](/guides/ice-agent): the credentials and candidates the descriptions carry.
- [Signaling](/concepts/signaling): what the offer and answer contain, and how they travel.
- [Place A Call](/guides/place-a-call): the offering side with `WebRtcAudioCall`.
