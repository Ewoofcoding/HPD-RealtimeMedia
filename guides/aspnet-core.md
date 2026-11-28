# ASP.NET Core

This guide hosts `WebRtcAudioCallEndpoint` in an ASP.NET Core app: registering the services, mapping the signaling routes, serving the OpenAPI document, and putting authorization, rate limits, HTTPS, and CORS around the endpoint. It is for developers deploying a call server built on ASP.NET Core.

## When To Use This

Use `HPD-RealtimeMedia.AspNetCore` when your server is an ASP.NET Core app. It maps the [signaling API](/reference/signaling-api) in one call and writes refusals as problem bodies. For any other server, see [Other Web Frameworks](/guides/other-web-frameworks).

## Register The Services

The package adds two methods to `IServiceCollection`, both in `HPD.RealtimeMedia.AspNetCore`:

| Method | What it registers |
| --- | --- |
| `AddWebRtcAudioCalls()` | Puts `WebRtcAudioCallJsonContext` and `WebRtcAudioCallProblemJsonContext` first in the HTTP JSON options' `TypeInfoResolverChain`, so the signaling types and the problem body use source-generated JSON. |
| `AddWebRtcAudioCallOpenApi(documentName)` | Calls `AddWebRtcAudioCalls`, then adds an OpenAPI document that holds only the signaling operations. |

Call one of them. Use `AddWebRtcAudioCallOpenApi` when you want the server to serve the contract; use `AddWebRtcAudioCalls` when you do not.

## Map The Endpoint

`MapWebRtcAudioCalls(calls, pattern)` maps two routes on one path:

- `POST {pattern}` reads a `WebRtcOfferRequest`, calls `HandleOfferAsync`, and returns 200 with a `WebRtcOfferResponse`.
- `PATCH {pattern}` reads a `WebRtcCandidateRequest`, calls `HandleCandidatesAsync`, and returns 204.

`pattern` defaults to `/offer`. Both handlers pass the request's `RequestAborted` token to the endpoint.

A `WebRtcAudioCallException` becomes an `application/problem+json` body, a `WebRtcAudioCallProblem`, with the status from `WebRtcAudioCallProblem.StatusCodeFor`. A body that is not valid JSON, is empty, or lacks a required member never reaches the endpoint: the handler answers 400 with `invalid_request`. [The Problem Body](/reference/failure-reasons#the-problem-body) lists every member.

The method returns the `RouteGroupBuilder` it created. Both routes carry the OpenAPI tag `WebRtcAudioCalls`, the value of `WebRtcAudioCallEndpointRouteBuilderExtensions.Tag`. Anything you add to the group applies to both routes; see [Protect The Endpoint](#protect-the-endpoint).

To run endpoints with different options side by side, map each at its own pattern, such as `app.MapWebRtcAudioCalls(gcmCalls, "/gcm/offer")`. See [Multiple Endpoints](/guides/multiple-endpoints).

## Create The Endpoint Once

Create one `WebRtcAudioCallEndpoint` per mapping when the app starts, not per request. It holds every live call by `pc_id`, so a `PATCH` or a renegotiation finds its call only on the same instance. Disposing it ends every call.

The quickstart declares it with `await using` before `app.Run()`. `app.Run()` returns when the host shuts down, and the endpoint is disposed after it. To resolve the endpoint from dependency injection instead, register it as a singleton. The container disposes it when the host shuts down (standard ASP.NET Core behavior for services the container creates):

```csharp
using HPD.Audio.Primitives;
using HPD.Audio.WebRTC;
using HPD.RealtimeMedia;
using HPD.RealtimeMedia.AspNetCore;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddWebRtcAudioCallOpenApi();
builder.Services.AddSingleton(_ => new WebRtcAudioCallEndpoint(WebRtcAudioCallDefaults.Options, EchoAsync));
var app = builder.Build();

app.MapWebRtcAudioCalls(app.Services.GetRequiredService<WebRtcAudioCallEndpoint>());
app.MapOpenApi();
app.Run(); // On shutdown the container disposes the endpoint, which ends every call.

static async Task EchoAsync(WebRtcAudioCall call)
{
    await call.WaitForConnectedAsync();
    while (true)
    {
        AudioReadResult frame = await call.InboundAudio!.ReadAsync();
        if (!frame.HasFrame)
        {
            return;
        }

        call.OutboundAudio!.TryWrite(frame.Frame);
    }
}
```

## Serve The OpenAPI Document

`AddWebRtcAudioCallOpenApi` registers a document named `hpd-realtime-media-v1` (`WebRtcAudioCallServiceCollectionExtensions.OpenApiDocumentName`). `app.MapOpenApi()` serves it at `/openapi/hpd-realtime-media-v1.json`. The document:

- is OpenAPI 3.1;
- includes only operations tagged `WebRtcAudioCalls`, so your other routes stay out of it;
- has the title `HPD Realtime Media signaling` and the version `1.0.0` (`ContractVersion`);
- lists no servers, because each deployment serves it at its own address;
- types integers as JSON numbers only. ASP.NET Core's web JSON defaults also read numbers from strings and say so in the schema; a schema transformer removes the string type and its pattern.

The served document equals the committed contract that clients are generated from. See [Generate A Client](/clients/generate-a-client). To describe your own routes as well, add a separate document with ASP.NET Core's `AddOpenApi()`.

## Protect The Endpoint

The endpoint answers any valid offer. Who may call, and how often, is up to your app. Because `MapWebRtcAudioCalls` returns a `RouteGroupBuilder`, ASP.NET Core's standard route conventions work on it:

```csharp
using HPD.Audio.WebRTC;
using HPD.RealtimeMedia;
using HPD.RealtimeMedia.AspNetCore;
using Microsoft.AspNetCore.RateLimiting;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddWebRtcAudioCallOpenApi();
// Register your authentication scheme with builder.Services.AddAuthentication().
builder.Services.AddAuthorization();
builder.Services.AddRateLimiter(limits => limits.AddFixedWindowLimiter("calls", window =>
{
    window.PermitLimit = 10;
    window.Window = TimeSpan.FromMinutes(1);
}));
var app = builder.Build();

await using var calls = new WebRtcAudioCallEndpoint(WebRtcAudioCallDefaults.Options, async call =>
{
    await call.WaitForConnectedAsync();
    // ...
});

app.UseRateLimiter();
app.MapWebRtcAudioCalls(calls)
    .RequireAuthorization()
    .RequireRateLimiting("calls");
app.Run();
```

The browser client sends extra headers on every signaling request through its `headers` option, which can be a function called per request:

```ts
import { RealtimeAudioCall } from '@hpd/realtime-media-client';

declare function getToken(): Promise<string>;

const call = await RealtimeAudioCall.connect({
  endpoint: 'https://calls.example.com/offer',
  headers: async () => ({ Authorization: `Bearer ${await getToken()}` }),
});
```

## Serve Over HTTPS

Serve the signaling routes over HTTPS in production. The SDP carries each side's DTLS certificate fingerprint, and the call checks the peer's certificate against it. Anyone who can rewrite the SDP in transit can substitute their own fingerprint. [Securing](/concepts/securing) explains the binding. Use ASP.NET Core's usual setup: an HTTPS endpoint in Kestrel or a TLS-terminating proxy, and `app.UseHttpsRedirection()`.

HTTPS also matters for the page: Chrome offers the microphone only to secure origins. `localhost` counts as one; a LAN or public address over plain HTTP does not.

## Allow Another Origin

When the page comes from a different origin than the signaling routes, the browser sends a CORS preflight first. Both requests need one: `PATCH` is not a simple method, and the client sends `Content-Type: application/json`. Add a policy with ASP.NET Core's CORS middleware and require it on the group:

```csharp
using HPD.Audio.WebRTC;
using HPD.RealtimeMedia;
using HPD.RealtimeMedia.AspNetCore;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddWebRtcAudioCalls();
builder.Services.AddCors(cors => cors.AddPolicy("calls", policy => policy
    .WithOrigins("https://app.example.com")
    .WithMethods("POST", "PATCH")
    .WithHeaders("Content-Type", "Authorization")));
var app = builder.Build();

await using var calls = new WebRtcAudioCallEndpoint(WebRtcAudioCallDefaults.Options, async call =>
{
    await call.WaitForConnectedAsync();
    // ...
});

app.UseHttpsRedirection();
app.UseCors();
app.MapWebRtcAudioCalls(calls).RequireCors("calls");
app.Run();
```

List every header you pass through the client's `headers` option in `WithHeaders`. Then set the client's `endpoint` to the absolute URL of the routes.

## Serve The Client Without A Bundler

The client's `dist` folder is plain ES modules. Serve it with `UseStaticFiles` and a `PhysicalFileProvider`, and import it from the page by URL, as [Call From The Browser](/getting-started/call-from-the-browser#without-a-bundler) shows.

## Options

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `pattern` on `MapWebRtcAudioCalls` | `string` | `"/offer"` | The path both routes share. Set the client's `endpoint` to match. |
| `documentName` on `AddWebRtcAudioCallOpenApi` | `string` | `"hpd-realtime-media-v1"` | The OpenAPI document name; `MapOpenApi` serves it at `/openapi/{documentName}.json`. |

## Pitfalls

- **Refusals that are not problem bodies.** A 401 from authorization, a 503 from the rate limiter (its default rejection status), or a proxy's error page has no `reason`. The browser client reports these as `unexpected_response`, with the HTTP status on `status`.
- **Cookies across origins.** The client calls `fetch` without a `credentials` setting, so the browser sends no cookies to another origin. Use a token through `headers`, or pass your own `fetch` option that sets `credentials: 'include'` and add `AllowCredentials()` to the CORS policy.
- **An endpoint per request.** A new `WebRtcAudioCallEndpoint` knows no calls, so every `PATCH` gets `unknown_call`. Create it once.
- **A rewritten path.** A reverse proxy that changes the path must leave `POST` and `PATCH` on the same one; the client sends both to its single `endpoint`.

## Next

- [Signaling API](/reference/signaling-api): the requests and refusals these routes serve.
- [Securing](/concepts/securing): what HTTPS protects and what DTLS-SRTP protects.
- [Multiple Endpoints](/guides/multiple-endpoints): several mappings with different options.
- [Other Web Frameworks](/guides/other-web-frameworks): the same endpoint without ASP.NET Core.
