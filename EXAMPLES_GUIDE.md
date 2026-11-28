# Examples guide

Every example is a .NET file-based app: one `.cs` file, run with `dotnet run <file>.cs`. Writers
read this in full first; the validator builds and runs every example against it.

## Where and what

- Folder: `/Users/localdmluser/Desktop/HPD-Agent/vendor/HPD-AI-Framework/dotnet/shared/src/HPD-RealtimeMedia/examples/`
  (`EX` below). One file per example, kebab-case: `EX/echo-call.cs`.
- Nothing else per example: no csproj, no folder, no README. A browser page lives inside the
  file as a raw string literal. The catalog `EX/README.md` is written by the validator.

## The file

```csharp
#:sdk Microsoft.NET.Sdk.Web
#:property TargetFramework=net10.0
#:project ../src/HPD-RealtimeMedia/HPD-RealtimeMedia.csproj
#:project ../src/HPD-RealtimeMedia.AspNetCore/HPD-RealtimeMedia.AspNetCore.csproj

// <Title>: one sentence on what this example demonstrates.
//
//   dotnet run dotnet/shared/src/HPD-RealtimeMedia/examples/<file>.cs
//
// Then open http://localhost:<port>/ in Chrome and click Call. <What you should see or hear.>
// In your own app, reference the packages instead of the projects:
//   dotnet add package HPD-RealtimeMedia
//   dotnet add package HPD-RealtimeMedia.AspNetCore
// Docs: <the matching documentation pages, as https paths are unknown: write /guides/... paths>

using ...;

<top-level code: the call-specific part first>

<local functions and helpers below>

<the page, last:>
partial class Program
{
    const string Page = """
        <!doctype html>
        ...
        """;
}
```

- Console examples (no browser) use `#:sdk Microsoft.NET.Sdk` and only the first `#:project` if
  they need nothing from ASP.NET Core.
- Serve the page with `app.MapGet("/", () => Results.Content(Page, "text/html"));`.
- File-based apps publish as Native AOT by default, so the AOT and trim analyzers run on every
  example. Build with zero warnings: `dotnet build <file>.cs` must report no warnings.
- To find files next to the example (for example the client package), use the source path:
  `static string Here([System.Runtime.CompilerServices.CallerFilePath] string path = "") => Path.GetDirectoryName(path)!;`
  The working directory is wherever the reader runs `dotnet run` from.

## Ports

Each browser example listens on its own port with `builder.WebHost.UseUrls("http://localhost:<port>")`:

| File | Port |
| --- | --- |
| echo-call.cs | 5201 |
| tone-call.cs | 5202 |
| record-call.cs | 5203 |
| play-file.cs | 5204 |
| bridge-call.cs | 5206 |
| own-signaling.cs | 5207 |
| browser-client.cs | 5208 |
| relay-only.cs | 5209 |
| native-aot.cs | 5210 |

## Code rules

- Use only the current API: find every type and member in `EX/../src` before using it. The
  validated documentation at `/Users/localdmluser/Desktop/HPD-RealtimeMedia` shows working
  shapes (getting-started/, guides/, concepts/); prefer them. Read
  `/Users/localdmluser/Desktop/HPD-RealtimeMedia/WRITING_GUIDE.md` "Verified facts" and "Known
  pitfalls" and respect them.
- Handlers catch and log their own exceptions (the endpoint discards them) and never read
  `ReadStateChangesAsync` (the endpoint consumes it).
- Default options advertise `127.0.0.1`: examples assume Chrome on the same machine unless they
  are about networking.
- Keep each file readable top to bottom, short as the topic allows. Comments explain why, not what.
- No mention of any other HPD framework. Present tense, plain words, no hype.

## The browser page

Start from the page validated in Chrome, in
`/Users/localdmluser/Desktop/HPD-RealtimeMedia/getting-started/answer-a-browser-call.md`
("Write The Page"): plain `RTCPeerConnection`, microphone, wait for gathering (1 s), `POST /offer`
JSON with `Content-Type: application/json`, `<audio autoplay>` for the remote stream, a log
line, and a Call button. Change only what the example needs. `browser-client.cs` is the one
example that uses `@hpd/realtime-media-client`.

## Your report

1. The files you wrote.
2. For each: `dotnet build <file>.cs` output (warning count), and whether you ran it and what it
   printed. Browser examples cannot be clicked by you; say so, the validator runs them in Chrome.
3. Anything in the sources that contradicts this guide or the documentation.
