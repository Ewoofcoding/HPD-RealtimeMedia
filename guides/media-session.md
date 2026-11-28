# Media Session

This guide runs DTLS, SRTP, RTP, RTCP, and the codecs over a datagram path you supply, by starting a `WebRtcAudioMediaSession` yourself. It is for engineers who need a layer below `WebRtcAudioCall`: their own ICE or transport, their own DTLS, or control over a step the call fixes.

## When To Use This

`WebRtcAudioCall` composes four layers, and you can compose them the same way by hand:

```text:no-line-numbers
WebRtcSessionState + WebRtcSessionDescriptionBuilder   offer and answer
        |  WebRtcMediaGeneration
        v
WebRtcAudioMediaMap.TryCreate                         negotiated audio
        |
FullIceDatagramPathFactory.ConnectAsync               ICE -> IDatagramPath
        |
        v
WebRtcAudioMediaSession.StartAsync                    DTLS, SRTP, RTP, RTCP
        |
        +--> InboundAudio, OutboundAudio, counters, RTCP figures
```

Start a session yourself when:

- You have your own `IDatagramPath`: another ICE implementation, a TURN path you allocated, or a test transport.
- You bring your own DTLS. `SecureHandshake` takes any `ISecureHandshake`.
- You want something the call fixes: the SRTP protector, the send payload type, the local SSRC, or the ICE timeouts on the factory.

A running call already exposes its session as `call.Session`, so read that instead when you only need the session's properties. [SDP Negotiation](/guides/sdp-negotiation) and [ICE Agent](/guides/ice-agent) cover the layers above the session.

## Start A Session

`StartAsync` needs the path, the completed `WebRtcMediaGeneration` from negotiation, its `WebRtcAudioMediaMap`, the certificate whose fingerprint your description carried, and a codec factory. This is the session `WebRtcAudioCall` starts once ICE connects:

```csharp
using System.Security.Cryptography.X509Certificates;
using HPD.Audio.Codecs;
using HPD.Audio.WebRTC;
using HPD.Media.Dtls.BouncyCastle;
using HPD.Media.Srtp;
using HPD.Media.Transport;
using HPD.Media.WebRTC;

public static class MediaSessionStart
{
    public static ValueTask<WebRtcAudioMediaSession?> StartAsync(
        IDatagramPath path,
        WebRtcMediaGeneration generation,
        WebRtcAudioMediaMap map,
        X509Certificate2 certificate,
        IAudioCodecFactory codecs,
        CancellationToken cancellationToken = default)
    {
        DtlsRole role = DtlsRoles.Resolve(generation);
        return WebRtcAudioMediaSession.StartAsync(new WebRtcAudioMediaSessionOptions
        {
            Path = path,
            SecureHandshake = BouncyCastleDtlsSrtpHandshake.ForCalls()(role),
            LocalCertificate = new LocalCertificate { Certificate = certificate },
            HandshakeOptions = new SecureHandshakeOptions
            {
                PreferredLocalRole = role,
                SrtpProfiles = new[] { SrtpProtectionProfile.AeadAes128Gcm, SrtpProtectionProfile.Aes128CmHmacSha1_80 }
            },
            KeySchedule = new WebRtcSrtpKeySchedule(),
            PacketProtectorFactoryProvider = new SrtpProvider(),
            PeerIdentityVerifier = new CertificateFingerprintPeerIdentityVerifier(),
            ExpectedPeerIdentity = generation.RemoteDescription.MediaDescriptions.Span[0].ExpectedPeerIdentity!.Value,
            MediaMap = map,
            CodecFactory = codecs
        }, cancellationToken);
    }
}

public sealed class SrtpProvider : IWebRtcAudioPacketProtectorFactoryProvider
{
    public IPacketProtectorFactory Create(SrtpProtectionMaterial material) =>
        new AesCmSha1SrtpPacketProtectorFactoryBuilder().Create(material, new SrtpPacketProtectionOptions());
}
```

The DTLS role follows `a=setup` in the two descriptions, as [Securing](/concepts/securing) explains:

```csharp
using HPD.Media.Transport;
using HPD.Media.WebRTC;

public static class DtlsRoles
{
    // a=setup:active is the DTLS client, passive the server; an offerer's actpass follows the answer.
    public static DtlsRole Resolve(WebRtcMediaGeneration generation)
    {
        WebRtcDtlsSetup local = generation.LocalDescription.MediaDescriptions.Span[0].Setup;
        WebRtcDtlsSetup remote = generation.RemoteDescription.MediaDescriptions.Span[0].Setup;
        return local switch
        {
            WebRtcDtlsSetup.Active => DtlsRole.Client,
            WebRtcDtlsSetup.Passive => DtlsRole.Server,
            _ => remote == WebRtcDtlsSetup.Passive ? DtlsRole.Client : DtlsRole.Server
        };
    }
}
```

`CodecFactory` must create a decoder and an encoder for whichever codec was negotiated. To support every codec your description offered, wrap them in one factory, as the call does:

```csharp
using HPD.Audio.Codecs;
using HPD.Audio.Primitives;
using HPD.Audio.WebRTC;

// Every codec your description offered, as one factory: the first that can make the format wins.
public sealed class CodecSet(IReadOnlyList<WebRtcAudioCodec> codecs) : IAudioCodecFactory
{
    public bool TryCreateDecoder(in EncodedAudioFormat format, out IAudioDecoder decoder)
    {
        foreach (WebRtcAudioCodec codec in codecs)
        {
            if (codec.Factory.TryCreateDecoder(format, out decoder))
            {
                return true;
            }
        }

        decoder = null!;
        return false;
    }

    public bool TryCreateEncoder(in AudioFormat inputFormat, in EncodedAudioFormat outputFormat, out IAudioEncoder encoder)
    {
        foreach (WebRtcAudioCodec codec in codecs)
        {
            if (codec.Factory.TryCreateEncoder(inputFormat, outputFormat, out encoder))
            {
                return true;
            }
        }

        encoder = null!;
        return false;
    }
}
```

Pass `new CodecSet(WebRtcAudioCallDefaults.Codecs)` to use the same codecs as the defaults.

### What StartAsync Returns

`StartAsync` starts reading the path at once, so the peer's ICE checks keep being answered, then runs the handshake on a DTLS-only view of the path. It returns:

- The running session, once the handshake succeeded and SRTP keys exist.
- `null` when the handshake fails, when the peer's certificate does not match `ExpectedPeerIdentity`, when `ExpectedPeerIdentity` is set without a `PeerIdentityVerifier`, or when SRTP keys cannot be derived. The session has already disposed itself; the path has not been disposed.

It throws `ArgumentNullException` when `Path`, `MediaMap`, or `CodecFactory` is null, `ArgumentOutOfRangeException` when `InboundFrameCapacity` or `RtcpInterval` is not positive, and `OperationCanceledException` when the token is canceled.

## Use The Session

`InboundAudio` and `OutboundAudio` behave as on a call (see [Audio Frames](/concepts/audio-frames)):

```csharp
using HPD.Audio.WebRTC;

public static class SessionAudio
{
    public static async Task EchoAsync(WebRtcAudioMediaSession session, CancellationToken cancellationToken = default)
    {
        // InboundAudio completes when the session is disposed.
        while (await session.InboundAudio!.ReadAsync(cancellationToken) is { HasFrame: true } read)
        {
            session.OutboundAudio!.TryWrite(read.Frame);
        }
    }

    public static void Report(WebRtcAudioMediaSession session)
    {
        Console.WriteLine(
            $"rtp in {session.ReceivedRtpPackets}, dropped {session.DroppedRtpPackets}; " +
            $"rtcp in {session.ReceivedRtcpPackets}, rejected {session.RejectedRtcpPackets}, sent {session.SentRtcpPackets}; " +
            $"rtt {session.RoundTripTime?.TotalMilliseconds.ToString() ?? "-"} ms; " +
            $"peer saw {session.RemoteReceptionReport?.CumulativePacketsLost.ToString() ?? "-"} lost; " +
            $"srtp {session.Security.Handshake.NegotiatedSrtpProfile}, dtls {session.Security.Handshake.LocalRole}; " +
            $"path {session.Path.State} to {session.Path.RemoteEndPoint}");
    }
}
```

| Property | What it holds |
| --- | --- |
| `InboundAudio` | Decoded 16-bit PCM frames. Null when the map does not receive, or when `InboundAudioSink` is set. |
| `OutboundAudio` | The sink for frames to send. Null when the map does not send, or the codec factory has no encoder for the sending payload type. |
| `ReceivedRtpPackets`, `DroppedRtpPackets` | SRTP packets accepted by the inbound pump, and dropped for authentication, format, or backpressure. |
| `ReceivedRtcpPackets`, `RejectedRtcpPackets`, `SentRtcpPackets` | SRTCP packets authenticated, failed, and sent. |
| `RoundTripTime`, `RemoteReceptionReport` | From the peer's reports about the local stream; null until one arrives, which needs the session to have sent RTP. |
| `Security` | The `WebRtcAudioSecurityContext`: `Handshake` (local role, negotiated SRTP profile) and `ProtectionMaterial`. |
| `Path` | The path the session reads and sends on now. |
| `MediaMap` | The media map in force. |

The session decodes one remote SSRC at a time and recreates its decoder when the SSRC or payload type changes. Outbound frames must match `OutboundAudio.PreferredFormat`; [Realtime Networking](/concepts/realtime-networking) covers the RTCP figures.

## Move To A New Path

`ReplacePathAsync` moves the session to another path without a new DTLS handshake: the DTLS association and SRTP keys carry on. It runs your function to produce the new path, keeps reading the old one meanwhile, then switches and disposes the old path. It returns `false`, still on the old path, when your function throws.

To answer a peer's ICE restart, run the ICE factory's `RestartAsync` inside it. Your answer needs the rotated local credentials, which exist once `RestartAsync` has begun:

```csharp
using HPD.Audio.WebRTC;
using HPD.Media.Transport;
using HPD.Media.WebRTC;

public static class SessionRestart
{
    // Answers a peer's ICE restart: returns the rotated local credentials for your answer at once,
    // and a task that completes with true once the session has moved to the new path.
    public static async Task<(IceCredentials NewLocal, Task<bool> Moved)> RestartAsync(
        WebRtcAudioMediaSession session,
        IIceDatagramPathFactory ice,
        IceCredentials remote,
        CancellationToken cancellationToken = default)
    {
        var rotated = new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously);
        Task<bool> moved = session.ReplacePathAsync(token =>
        {
            ValueTask<IDatagramPath> next = ice.RestartAsync(
                new IceRestartRequest { RemoteCredentials = remote, RestartId = remote.UsernameFragment }, token);
            rotated.TrySetResult();
            return next;
        }, cancellationToken).AsTask();

        // If the restart could not begin, moved completes (false or faulted) without a rotation.
        await Task.WhenAny(rotated.Task, moved);
        if (!rotated.Task.IsCompleted)
        {
            await moved;
            throw new InvalidOperationException("The ICE restart did not start.");
        }

        return (ice.LocalCredentials, moved);
    }
}
```

With the built-in ICE factories, media keeps flowing on the old pair until the new one is selected. [Restart And Recovery](/guides/restart-and-recovery) describes the same flow inside a call.

## Apply A Renegotiation

A later offer and answer complete a new generation. Build its map from the session's current one and apply it:

```csharp
using HPD.Audio.WebRTC;
using HPD.Media.WebRTC;

public static class SessionRenegotiation
{
    // After a later offer and answer completed a new generation.
    public static bool Apply(WebRtcAudioMediaSession session, WebRtcMediaGeneration generation)
    {
        WebRtcAudioMediaMap next = MediaMaps.Create(generation, session.MediaMap);

        // False when the new map drops or changes the codec the session sends with:
        // the session is unchanged, and that change needs a new session.
        return session.UpdateMediaMap(next);
    }
}
```

`MediaMaps.Create` is in [SDP Negotiation](/guides/sdp-negotiation#build-the-media-map). Payload maps swap in place, so SSRCs, sequence numbers, timestamps, and SRTP rollover counters carry on. A map with the same `Version` is accepted as is.

## Dispose

Disposing the session stops its loops and completes `InboundAudio`. It does not dispose the path, the ICE factory, or the certificate; those are yours:

```csharp
using System.Security.Cryptography.X509Certificates;
using HPD.Audio.WebRTC;
using HPD.Media.WebRTC;

public static class SessionShutdown
{
    public static async Task CloseAsync(WebRtcAudioMediaSession session, IIceDatagramPathFactory ice, X509Certificate2 certificate)
    {
        await session.DisposeAsync();       // stops the loops, completes InboundAudio
        await session.Path.DisposeAsync();  // the current path; the session does not dispose it
        await ice.DisposeAsync();           // closes the socket and releases any TURN allocation
        certificate.Dispose();
    }
}
```

## Options

`WebRtcAudioMediaSessionOptions` is in `HPD.Audio.WebRTC`.

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `Path` | `IDatagramPath` | required | The selected path. The session is its only reader from start to dispose. |
| `SecureHandshake` | `ISecureHandshake` | required | The DTLS-SRTP handshake. |
| `LocalCertificate` | `LocalCertificate` | required | The certificate whose fingerprint the local SDP carries. |
| `HandshakeOptions` | `SecureHandshakeOptions` | required | `PreferredLocalRole` (the DTLS role) and `SrtpProfiles`. |
| `KeySchedule` | `ISrtpKeySchedule` | required | Derives SRTP keys; `WebRtcSrtpKeySchedule` for WebRTC. |
| `PacketProtectorFactoryProvider` | `IWebRtcAudioPacketProtectorFactoryProvider` | required | Creates the SRTP and SRTCP protectors. |
| `PeerIdentityVerifier` | `IPeerIdentityVerifier?` | null | Checks the peer certificate; `CertificateFingerprintPeerIdentityVerifier` for SDP fingerprints. |
| `ExpectedPeerIdentity` | `ExpectedPeerIdentity?` | null | The remote SDP fingerprint. Null skips the check. |
| `MediaMap` | `WebRtcAudioMediaMap` | required | The negotiated audio of the current generation. |
| `CodecFactory` | `IAudioCodecFactory` | required | Creates decoders and encoders for negotiated formats. |
| `SendPayloadType` | `byte?` | null | The payload type to send; null sends the first negotiated one. |
| `LocalSsrc` | `uint?` | null | The local RTP SSRC; null picks a random one. |
| `InboundFrameCapacity` | `int` | 50 | Frames `InboundAudio` buffers before dropping. |
| `InboundAudioSink` | `IAudioFrameViewSink?` | null | Receives decoded frames directly on the receive loop; `InboundAudio` is then null. See [Allocation-Free Audio](/guides/allocation-free-audio). |
| `EarlyMediaCapacity` | `int` | 64 | SRTP and SRTCP datagrams kept and replayed when they arrive before the keys exist. |
| `RtcpInterval` | `TimeSpan` | 5 s | The mean report interval, randomized between 0.5 and 1.5 times; the first report comes after half of one. |

## Pitfalls

### Leaving Out ExpectedPeerIdentity

With `ExpectedPeerIdentity` null, the session never compares the peer's certificate with anything, so any DTLS peer on the path is accepted. Always pass the fingerprint from the remote description, as above.

### Reading The Path Yourself

The session must be the only reader of `Path`. An ICE path answers connectivity checks and keeps consent fresh only while it is read, so start the session as soon as `ConnectAsync` returns. If anything else calls `ReceiveAsync` on the path, the session misses those datagrams.

### Writing The SRTP Provider

`WebRtcAudioCall` keeps its SRTP provider private, so supply your own, like `SrtpProvider` above. `AesCmSha1SrtpPacketProtectorFactoryBuilder` builds protectors for both `AeadAes128Gcm` and `Aes128CmHmacSha1_80`.

### No Events From The Session

The session reports no state. Watch `session.Path.ReadStateChangeAsync` for consent (see [ICE Agent](/guides/ice-agent#watch-the-path)), and read `session.Path` again after a restart, because `ReplacePathAsync` replaces it.

## Next

- [SDP Negotiation](/guides/sdp-negotiation): produce the generation and media map a session needs.
- [ICE Agent](/guides/ice-agent): produce the path, and restart it.
- [Securing](/concepts/securing): DTLS roles, fingerprints, and SRTP profiles.
- [Call Quality](/guides/call-quality): read the RTCP figures the session exposes.
