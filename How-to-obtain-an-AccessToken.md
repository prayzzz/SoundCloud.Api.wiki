# How to obtain an AccessToken

SoundCloud provides multiple ways to obtain an *AccessToken* for authorized access to their resources. You can read everything about it [here](https://developers.soundcloud.com/docs/api/guide#authentication).

## via connect screen

This is the recommended way by SoundCloud to obtain an *AccessToken* - but it's not the easiest one.

First of all you need a uri to the connect screen. You can use the `LoginFormUriBuilder` for that:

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
**Parameters**

- ClientId

See [how to obtain a ClientId](How-to-obtain-a-ClientId.md)

- RedirectUri

After the user logged into SoundCloud and authorized your application, he's getting redirected to that uri.
Extract the *AccessToken* from the `code` parameter and use it to create a `SoundCloudClient`.

*Note:*
The *RedirectUri* must match the one you entered while registering your application.

**Web-Applications**

Using this workflow in web-applications should be no problem, since it's also web based.
I don't have a sample for this so far. Feel free to create one!

** Desktop Applications**

Using this workflow for desktop-applications is a bit tricky. You need to register a custom protocol scheme.
[Here](https://msdn.microsoft.com/en-us/library/aa767914.aspx) is described how to do this.
I made my application a Single-Instance-Application so the *AccessToken* from SoundCloud gets passed into the currently running instance.
If you know another way to pass the *AccessToken* into a running application, tell me!

** Mobile Applications**

Unfortunatly this is no portable library at the moment.

## via login and password

This is the easy way to get authorized access to the SoundCloud resources.

Just create a unauthorized `SoundCloudClient` with your *ClientId* and use the OAuth resources to obtain an *AccessToken*.
```csharp
ISoundCloudClient client = SoundCloudClient.CreateUnauthorized(clientId);

Credentials credentials = new Credentials();
credentials.username = username;
credentials.password = password;

IWebResult<Credentials> loginResult = client.OAuth2.Login(credentials);
if (!loginResult.IsSuccess)
{
    // handle error
}

client = SoundCloudClient.CreateAuthorized(loginResult.Data.access_token);
``` 