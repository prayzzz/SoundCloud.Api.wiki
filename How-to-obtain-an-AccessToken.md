SoundCloud provides multiple ways to obtain an AccessToken for authorized access to their resources. You can read everything about it [here](https://developers.soundcloud.com/docs/api/guide#authentication).

## via connect screen
This is the recommended way to obtain an AccessToken - but it's not that easy to use.
First of all you need a uri to the connect screen.
```csharp
public Uri GetLoginUri(string clientId, string redirectUri)
{
    var builder = new LoginFormUriBuilder(clientid, redirectUri);
    builder.Display = Display.Popup;
    builder.ResponseType = ResponseType.Token;
    builder.Scope = Scope.NonExpiring;
    return builder.Create();
}
```