# ID reader .NET — Tenant move-in check

Matches the tenant at move-in to their application. This repo is the ID reader .NET version (C#).

The agent takes a selfie at handover and compares it with the photo from the application.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Getting started

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

## Related

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Only tested on the hardware I had around, so your mileage may vary.
