# ID reader .NET: Wallet face login

Here is a ID reader .NET project in C# that handles this case. Signs a user into a mobile wallet with a live face check.

Used for login and small payments. Big transfers ask for a second check.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Setup

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

Not production code. Review the thresholds before you ship anything.
