# Multiple Endpoints

This guide shows how to limit an endpoint to one call at a time, and how to run several `WebRtcAudioCallEndpoint` instances side by side, each with its own options, handler, and path. It is for developers whose calls need different settings, or who serve one caller at a time.

## When To Use This

One `WebRtcAudioCallEndpoint` gives every call the same `WebRtcAudioCallOptions` and the same handler. Use several endpoints when calls need different options: an SRTP policy, a codec list, a relay-only network policy, or a different handler. Use `SingleCall` when only one call may run at a time, such as a device with one speaker.

## One Call At A Time

Pass `WebRtcAudioCallEndpointOptions` with `SingleCall` set:

```csharp
using HPD.Audio.WebRTC;
using HPD.RealtimeMedia;

await using var calls = new WebRtcAudioCallEndpoint(
    WebRtcAudioCallDefaults.Options,
    call => Task.Delay(TimeSpan.FromMinutes(1)),
    new WebRtcAudioCallEndpointOptions { SingleCall = true });
```

While a call is in progress, `HandleOfferAsync` refuses a new call with `busy`, and `MapWebRtcAudioCalls` returns 409. A call is in progress until its handler returns, or until it fails or closes, whichever comes first. A connected call whose handler is still running holds the line.

Two offers are never `busy`:

- A renegotiation of the running call, such as an ICE restart, with its `pc_id`.
- An offer with `restart_pc: true` and the running call's `pc_id`. The endpoint ends the old call first, then answers the new one.

In the browser, retry `busy` with a delay or tell the caller the line is taken. [Failures And Errors](/guides/failures-and-errors#retry-a-busy-endpoint) has a retry loop.

## Endpoints Side By Side

Each endpoint keeps its own calls and its own `pc_id` values. Map each at its own path with `MapWebRtcAudioCalls(calls, pattern)`. This server runs three, as the repository's browser harness runs `/offer` and `/gcm/offer`:

```csharp
using HPD.Audio.WebRTC;
using HPD.Media.Transport;
using HPD.RealtimeMedia;
using HPD.RealtimeMedia.AspNetCore;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddWebRtcAudioCallOpenApi();
var app = builder.Build();

WebRtcAudioCallOptions options = WebRtcAudioCallDefaults.Options;
await using var calls = new WebRtcAudioCallEndpoint(options, EchoAsync);
await using var gcmCalls = new WebRtcAudioCallEndpoint(
    options with { SrtpProfiles = [SrtpProtectionProfile.AeadAes128Gcm] },
    EchoAsync);
await using var desk = new WebRtcAudioCallEndpoint(
    options,
    EchoAsync,
    new WebRtcAudioCallEndpointOptions { SingleCall = true });

app.UseDefaultFiles();
app.UseStaticFiles();
app.MapWebRtcAudioCalls(calls);                   // POST and PATCH /offer
app.MapWebRtcAudioCalls(gcmCalls, "/gcm/offer");  // POST and PATCH /gcm/offer
app.MapWebRtcAudioCalls(desk, "/desk/offer");     // POST and PATCH /desk/offer
app.MapGet("/calls", () => $"offer={calls.ActiveCalls} gcm={gcmCalls.ActiveCalls} desk={desk.ActiveCalls}");
app.MapOpenApi();
app.Run();

static async Task EchoAsync(WebRtcAudioCall call)
{
    try
    {
        await call.WaitForConnectedAsync();
        while (await call.InboundAudio!.ReadAsync() is { HasFrame: true } read)
        {
            call.OutboundAudio!.TryWrite(read.Frame);
        }
    }
    catch (Exception exception)
    {
        Console.WriteLine($"Call ended with {exception.Message}");
    }
}
```

`/offer` allows both SRTP profiles, `/gcm/offer` allows only AES-GCM, and `/desk/offer` takes one call at a time. The three share one handler here; each could have its own.

### Point The Client At The Right Path

The browser client's `endpoint` option must match the pattern. It defaults to `/offer`, and the client sends every later offer and candidate for the call to the same path:

```ts
import { RealtimeAudioCall } from '@hpd/realtime-media-client';

// Calls the endpoint mapped at /gcm/offer; every later request uses the same path.
const call = await RealtimeAudioCall.connect({ endpoint: '/gcm/offer' });
console.log(call.pcId);
```

A `pc_id` belongs to the endpoint that issued it. Sent to another mapping, it gets `unknown_call` (404).

### Two Mappings And OpenAPI

`MapWebRtcAudioCalls` sets the operation IDs `SendOffer` and `SendCandidates` through an OpenAPI operation transformer, not through endpoint names. ASP.NET Core endpoint names must be unique across the application, so mapping twice would otherwise collide. The repository's test `TwoMappings_CanServeSideBySide` maps `/offer` and `/gcm/offer` in one application, and each path answers on its own.

Both mappings carry the `WebRtcAudioCalls` tag, so the served `/openapi/hpd-realtime-media-v1.json` lists both paths, each with `SendOffer` and `SendCandidates`. The committed contract describes one path. Generate clients from the contract and set each client's endpoint, rather than generating from a document with several mappings.

`MapWebRtcAudioCalls` returns the `RouteGroupBuilder` for its path, so you can add conventions, such as authorization, to one mapping and not another. See [ASP.NET Core](/guides/aspnet-core).

## Count And End Calls

`ActiveCalls` is the number of calls an endpoint has in progress. It drops when a handler returns or a call fails or closes. The sample serves the counts at `/calls`.

Disposing an endpoint ends every call it holds: each call is disposed, and its handler's read loop finishes with `call.Failure` null. The endpoint does not wait for handlers to return. With `await using`, as in the sample, that happens when `app.Run()` returns at shutdown.

## Options

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `WebRtcAudioCallEndpointOptions.SingleCall` | `bool` | `false` | Refuses a new call with `busy` while a call is in progress. |
| `MapWebRtcAudioCalls` `pattern` | `string` | `"/offer"` | The path of both `POST` and `PATCH`. |
| Client `endpoint` | `string` | `/offer` | The path the TypeScript client posts to; must match `pattern`. |

## Pitfalls

### The Client Path Does Not Match

When the client posts to a path nothing is mapped at, ASP.NET Core returns 404 with no body. The client reports `unexpected_response` with status 404, not `unknown_call`. Compare the client's `endpoint` with each `pattern`.

### New Calls Wait For Each Other

An endpoint answers new calls one at a time: an offer waits while the previous new call gathers its candidates, for up to `GatheringTimeout`. Renegotiations do not wait.

### One Sink Receives Every Call

Options with an `InboundAudioSink` give the same sink instance to every call of that endpoint. To keep calls apart, read `InboundAudio` in the handler instead. See [Allocation-Free Audio](/guides/allocation-free-audio).

## Next

- [Call Options](/guides/call-options): the options each endpoint can vary.
- [ASP.NET Core](/guides/aspnet-core): mapping, OpenAPI, authorization, and CORS.
- [Signaling API](/reference/signaling-api): the `POST` and `PATCH` bodies each mapping serves.
- [Failures And Errors](/guides/failures-and-errors): handling `busy` and other refusals.
