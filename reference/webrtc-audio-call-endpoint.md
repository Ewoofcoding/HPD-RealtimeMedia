# WebRtcAudioCallEndpoint

Every public member of `WebRtcAudioCallEndpoint`, its options, the signaling JSON types, and the ASP.NET Core members that map it to HTTP. This page is for developers hosting calls behind HTTP signaling, with ASP.NET Core or another web framework.

| Type | Kind | Package | Namespace | Summary |
| --- | --- | --- | --- | --- |
| `WebRtcAudioCallEndpoint` | class | `HPD-Audio.WebRTC` | `HPD.Audio.WebRTC` | Turns signaling requests into calls and runs a handler for each. |
| `WebRtcAudioCallEndpointOptions` | class | `HPD-Audio.WebRTC` | `HPD.Audio.WebRTC` | Configures the endpoint. |
| `WebRtcOfferRequest` | class | `HPD-Audio.WebRTC` | `HPD.Audio.WebRTC` | An offer posted by a client. |
| `WebRtcOfferResponse` | class | `HPD-Audio.WebRTC` | `HPD.Audio.WebRTC` | The answer returned to the client. |
| `WebRtcCandidateRequest` | class | `HPD-Audio.WebRTC` | `HPD.Audio.WebRTC` | Trickled candidates for a call. |
| `WebRtcCandidate` | class | `HPD-Audio.WebRTC` | `HPD.Audio.WebRTC` | One trickled candidate. |
| `WebRtcAudioCallJsonContext` | class | `HPD-Audio.WebRTC` | `HPD.Audio.WebRTC` | Source-generated JSON for the request and response types. |
| `WebRtcAudioCallEndpointRouteBuilderExtensions` | static class | `HPD-RealtimeMedia.AspNetCore` | `HPD.RealtimeMedia.AspNetCore` | `MapWebRtcAudioCalls` and the OpenAPI tag. |
| `WebRtcAudioCallServiceCollectionExtensions` | static class | `HPD-RealtimeMedia.AspNetCore` | `HPD.RealtimeMedia.AspNetCore` | `AddWebRtcAudioCalls`, `AddWebRtcAudioCallOpenApi`, and the contract constants. |
| `WebRtcAudioCallProblem` | class | `HPD-RealtimeMedia.AspNetCore` | `HPD.RealtimeMedia.AspNetCore` | The `application/problem+json` refusal body. |
| `WebRtcAudioCallProblemJsonContext` | class | `HPD-RealtimeMedia.AspNetCore` | `HPD.RealtimeMedia.AspNetCore` | Source-generated JSON for the problem body and the failure reasons. |

What each request means on the wire, how a `POST` is routed, and every refusal are in [Signaling API](/reference/signaling-api). This page covers the .NET side.

## WebRtcAudioCallEndpoint

```csharp
public sealed class WebRtcAudioCallEndpoint : IAsyncDisposable
```

A new call id answers a new call, a known one renegotiates it (an ICE restart included), and candidates trickle in by id. The JSON follows the shape of pipecat's SmallWebRTC signaling.

| Member | Kind | Summary |
| --- | --- | --- |
| `WebRtcAudioCallEndpoint(options, onCall, endpointOptions)` | constructor | Creates an endpoint that runs `onCall` for each new call. |
| `HandleOfferAsync` | method | Answers a new call or renegotiates an existing one. |
| `HandleCandidatesAsync` | method | Adds trickled candidates to a call. |
| `ActiveCalls` | property | The number of calls in progress. |
| `DisposeAsync` | method | Ends every call. |

### Constructor

```csharp
public WebRtcAudioCallEndpoint(
    WebRtcAudioCallOptions options,
    Func<WebRtcAudioCall, Task> onCall,
    WebRtcAudioCallEndpointOptions? endpointOptions = null)
```

| Parameter | Description |
| --- | --- |
| `options` | The options every call is answered with. All calls share this one instance, so an `InboundAudioSink` in it receives frames from every call. |
| `onCall` | The handler, run once for each new call. See [The Handler](#the-handler). |
| `endpointOptions` | Endpoint settings; null uses a default `WebRtcAudioCallEndpointOptions`. |

**Throws** `ArgumentNullException` when `options` or `onCall` is null.

### HandleOfferAsync

```csharp
public async Task<WebRtcOfferResponse> HandleOfferAsync(WebRtcOfferRequest request, CancellationToken cancellationToken = default)
```

Answers a new call or renegotiates an existing one, routed by `request.Type`, `request.PcId`, and `request.RestartPc` as [How The Endpoint Routes A POST](/reference/signaling-api#how-the-endpoint-routes-a-post) describes. A new call is answered with `WebRtcAudioCall.AnswerAsync` and its handler starts; a renegotiation goes to `WebRtcAudioCall.RenegotiateAsync` on the running call. New calls are answered one at a time.

**Returns** a `WebRtcOfferResponse` with the answer SDP and the call id: a fresh `pc_` id for a new call, or the request's `pc_id` for a renegotiation or a `restart_pc` replacement.

**Throws**

| Exception | When |
| --- | --- |
| `ArgumentNullException` | `request` is null. |
| `WebRtcAudioCallException` with `OfferRejected` | `Type` is not `offer` (ignoring case), or the call refused the offer. |
| `WebRtcAudioCallException` with `UnknownCall` | `PcId` names no live call and `RestartPc` is not `true`. |
| `WebRtcAudioCallException` with `Busy` | `SingleCall` is set and a call is in progress, for a new call. |
| `WebRtcAudioCallException` with another reason | Thrown by `AnswerAsync` or `RenegotiateAsync`: `NoCommonCodec`, `IceFailed`, `RenegotiationRejected`, or `InvalidState`. See [WebRtcAudioCall](/reference/webrtc-audio-call). |

### HandleCandidatesAsync

```csharp
public async Task HandleCandidatesAsync(WebRtcCandidateRequest request, CancellationToken cancellationToken = default)
```

Adds each candidate in `request.Candidates` to the call named by `request.PcId`, through `WebRtcAudioCall.AddRemoteCandidateAsync` with the candidate's `Candidate` and `SdpMid`. A candidate the call cannot parse, such as an unresolved mDNS name, is skipped and the rest still apply. An empty `Candidate` is the end-of-candidates marker and is ignored.

**Throws**

| Exception | When |
| --- | --- |
| `ArgumentNullException` | `request` is null. |
| `WebRtcAudioCallException` with `UnknownCall` | `PcId` names no live call. |

### ActiveCalls

```csharp
public int ActiveCalls { get; }
```

The number of calls in progress. A call counts from the moment it is answered until it is removed.

### DisposeAsync

```csharp
public async ValueTask DisposeAsync()
```

Ends every call: disposes each one and waits for the endpoint's own bookkeeping for it to finish. It does not wait for handlers to return.

### The Handler

`onCall` runs once per new call, on the thread pool, as soon as the call is answered. The call may not have connected yet; await `WaitForConnectedAsync` to know. The call ends when the first of these happens:

- The handler returns, or its task completes with an exception.
- The call moves to `Failed`.
- The call moves to `Closed`, for example because a `restart_pc` offer replaced it or the endpoint was disposed.

The endpoint then removes the call, so its `pc_id` gets `unknown_call`, and disposes it. Disposal completes `InboundAudio`, so a handler blocked reading it sees the end and can return. The endpoint does not wait for a handler that keeps running.

Exceptions thrown by the handler are discarded. Catch and log inside the handler.

The endpoint reads every call's `ReadStateChangesAsync` to notice the end. That stream has a single consumer, so a handler must not read it. Detect the end of a call by the inbound read loop finishing, then check `call.Failure`. A complete handler is in [Handle Failures On The Server](/reference/failure-reasons#handle-failures-on-the-server).

## WebRtcAudioCallEndpointOptions

```csharp
public sealed class WebRtcAudioCallEndpointOptions
{
    public bool SingleCall { get; init; }
}
```

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `SingleCall` | `bool` | `false` | Only one call may run at a time. A second new call is refused with `busy`. Renegotiating the running call, or replacing it with `restart_pc`, is not refused. |

To serve calls with different options, create one endpoint per set of options; see [Multiple Endpoints](/guides/multiple-endpoints).

## WebRtcOfferRequest

```csharp
public sealed class WebRtcOfferRequest
{
    [JsonPropertyName("sdp")]
    public required string Sdp { get; init; }

    [JsonPropertyName("type")]
    public string Type { get; init; } = "offer";

    [JsonPropertyName("pc_id")]
    public string? PcId { get; init; }

    [JsonPropertyName("restart_pc")]
    public bool? RestartPc { get; init; }
}
```

| Property | JSON | Description |
| --- | --- | --- |
| `Sdp` | `sdp` | The offer SDP. |
| `Type` | `type` | The description type; `offer` by default. |
| `PcId` | `pc_id` | The call this offer renegotiates, or null for a new call. |
| `RestartPc` | `restart_pc` | Whether to replace the call with a new one under the same id. |

## WebRtcOfferResponse

```csharp
public sealed class WebRtcOfferResponse
{
    [JsonPropertyName("sdp")]
    public required string Sdp { get; init; }

    [JsonPropertyName("type")]
    public string Type { get; init; } = "answer";

    [JsonPropertyName("pc_id")]
    public required string PcId { get; init; }
}
```

| Property | JSON | Description |
| --- | --- | --- |
| `Sdp` | `sdp` | The answer SDP. |
| `Type` | `type` | The description type; `answer`. |
| `PcId` | `pc_id` | The call id to send with later offers and candidates. |

## WebRtcCandidateRequest

```csharp
public sealed class WebRtcCandidateRequest
{
    [JsonPropertyName("pc_id")]
    public required string PcId { get; init; }

    [JsonPropertyName("candidates")]
    public required IReadOnlyList<WebRtcCandidate> Candidates { get; init; }
}
```

| Property | JSON | Description |
| --- | --- | --- |
| `PcId` | `pc_id` | The call id. |
| `Candidates` | `candidates` | The candidates. |

## WebRtcCandidate

```csharp
public sealed class WebRtcCandidate
{
    [JsonPropertyName("candidate")]
    public required string Candidate { get; init; }

    [JsonPropertyName("sdp_mid")]
    public string? SdpMid { get; init; }

    [JsonPropertyName("sdp_mline_index")]
    public int? SdpMLineIndex { get; init; }
}
```

One trickled candidate, as `RTCIceCandidate.toJSON()` gives it in snake case.

| Property | JSON | Description |
| --- | --- | --- |
| `Candidate` | `candidate` | The `candidate:` line; empty marks the end of candidates. |
| `SdpMid` | `sdp_mid` | The media id. |
| `SdpMLineIndex` | `sdp_mline_index` | The m-line index. Accepted but not used. |

## WebRtcAudioCallJsonContext

```csharp
[JsonSerializable(typeof(WebRtcOfferRequest))]
[JsonSerializable(typeof(WebRtcOfferResponse))]
[JsonSerializable(typeof(WebRtcCandidateRequest))]
public sealed partial class WebRtcAudioCallJsonContext : JsonSerializerContext;
```

Source-generated JSON for the endpoint types, for trimmed and Native AOT hosts. `MapWebRtcAudioCalls` reads and writes with it. In another web framework, pass `WebRtcAudioCallJsonContext.Default.WebRtcOfferRequest` and the other type infos to `System.Text.Json`; see [Other Web Frameworks](/guides/other-web-frameworks).

## MapWebRtcAudioCalls

```csharp
public static RouteGroupBuilder MapWebRtcAudioCalls(
    this IEndpointRouteBuilder endpoints,
    WebRtcAudioCallEndpoint calls,
    string pattern = "/offer")
```

Maps `POST {pattern}` to `HandleOfferAsync` and `PATCH {pattern}` to `HandleCandidatesAsync`, in a route group tagged `WebRtcAudioCalls`.

| Request | Operation ID | Success |
| --- | --- | --- |
| `POST {pattern}` | `SendOffer` | 200 with a `WebRtcOfferResponse` |
| `PATCH {pattern}` | `SendCandidates` | 204, no body |

A body that is empty, not valid JSON, or missing a required member gets a 400 `invalid_request` problem before the endpoint sees it. A `WebRtcAudioCallException` from the endpoint becomes a `WebRtcAudioCallProblem` with the status from `StatusCodeFor`. The handlers use source-generated JSON and the request delegate generator, so they are safe under Native AOT.

**Returns** the `RouteGroupBuilder` for both operations, so conventions you add, such as authorization, apply to both. See [ASP.NET Core](/guides/aspnet-core).

**Throws** `ArgumentNullException` when `endpoints` or `calls` is null.

The tag is a constant on the same class:

```csharp
public const string Tag = "WebRtcAudioCalls";
```

## AddWebRtcAudioCalls

```csharp
public static IServiceCollection AddWebRtcAudioCalls(this IServiceCollection services)
```

Adds `WebRtcAudioCallProblemJsonContext` and `WebRtcAudioCallJsonContext` to the front of the HTTP JSON options' `TypeInfoResolverChain`. `AddWebRtcAudioCallOpenApi` calls it for you.

**Throws** `ArgumentNullException` when `services` is null.

## AddWebRtcAudioCallOpenApi

```csharp
public static IServiceCollection AddWebRtcAudioCallOpenApi(this IServiceCollection services, string documentName = OpenApiDocumentName)
```

Calls `AddWebRtcAudioCalls`, then adds an OpenAPI document named `documentName` that `app.MapOpenApi()` serves at `/openapi/hpd-realtime-media-v1.json` under the default name. The document:

- is OpenAPI 3.1;
- holds only operations tagged `WebRtcAudioCalls`, from every `MapWebRtcAudioCalls` mapping;
- is titled `HPD Realtime Media signaling`, with `info.version` set to `ContractVersion`;
- types integers as JSON numbers only;
- names no server.

The served document matches the committed contract in `contracts/hpd-realtime-media-v1.json`. See [The OpenAPI Document](/reference/signaling-api#the-openapi-document).

**Throws** `ArgumentNullException` when `services` is null.

## OpenApiDocumentName

```csharp
public const string OpenApiDocumentName = "hpd-realtime-media-v1";
```

The OpenAPI document name the clients are generated from, on `WebRtcAudioCallServiceCollectionExtensions`.

## ContractVersion

```csharp
public const string ContractVersion = "1.0.0";
```

The signaling contract version, written to the document's `info.version`, on `WebRtcAudioCallServiceCollectionExtensions`.

## WebRtcAudioCallProblem

```csharp
public sealed class WebRtcAudioCallProblem
{
    [JsonPropertyName("type")]
    public required string Type { get; init; }

    [JsonPropertyName("title")]
    public required string Title { get; init; }

    [JsonPropertyName("status")]
    [JsonNumberHandling(JsonNumberHandling.Strict)]
    public required int Status { get; init; }

    [JsonPropertyName("detail")]
    public string? Detail { get; init; }

    [JsonPropertyName("reason")]
    public required WebRtcAudioCallFailure Reason { get; init; }

    public static int StatusCodeFor(WebRtcAudioCallFailure reason);
    public static WebRtcAudioCallProblem From(WebRtcAudioCallException exception);
}
```

The `application/problem+json` body (RFC 9457) for a refused signaling request. Clients branch on `reason`; the other members are for people. Each member's value is in [The Problem Body](/reference/failure-reasons#the-problem-body).

| Method | Description |
| --- | --- |
| `StatusCodeFor(reason)` | The HTTP status for a reason: 404 for `UnknownCall`; 409 for `Busy` and `InvalidState`; 500 for `IceFailed` and `DtlsFailed`; 400 for every other reason. |
| `From(exception)` | Builds the body from a `WebRtcAudioCallException`: `type` is `urn:hpd:realtime-media:` plus the wire name, `title` is the wire name with spaces for underscores, `status` is from `StatusCodeFor`, `detail` is the exception message, and `reason` is the exception's `Reason`. Throws `ArgumentNullException` when `exception` is null. |

Outside ASP.NET Core, `From` builds the same refusal bodies. `WebRtcAudioCallProblem` is in the `HPD-RealtimeMedia.AspNetCore` package.

## WebRtcAudioCallProblemJsonContext

```csharp
[JsonSerializable(typeof(WebRtcAudioCallProblem))]
[JsonSerializable(typeof(WebRtcAudioCallFailure))]
public sealed partial class WebRtcAudioCallProblemJsonContext : JsonSerializerContext;
```

Source-generated JSON for the problem body and the `WebRtcAudioCallFailure` wire names.

## Related

- [Signaling API](/reference/signaling-api): the HTTP requests, routing, and refusals.
- [WebRtcAudioCall](/reference/webrtc-audio-call): the call each handler receives.
- [ASP.NET Core](/guides/aspnet-core): mapping, OpenAPI, authorization, and CORS.
- [Other Web Frameworks](/guides/other-web-frameworks): `HandleOfferAsync` and `HandleCandidatesAsync` without ASP.NET Core.
