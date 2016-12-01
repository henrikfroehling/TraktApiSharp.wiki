Authentication is necessary if you need to call Trakt API requests, that require OAuth authorization.
Every method in the library, that requires OAuth authorization, indicates this in its method documentation.

The Trakt API provides [two](https://github.com/henrikfroehling/TraktApiSharp/wiki/05-Authentication#oauth-authentication) [methods](https://github.com/henrikfroehling/TraktApiSharp/wiki/05-Authentication#device-authentication) for authenticating users and both are supported by TraktApiSharp. See [here](https://github.com/henrikfroehling/TraktApiSharp/wiki/05-Authentication#oauth-authentication) and [here](https://github.com/henrikfroehling/TraktApiSharp/wiki/05-Authentication#device-authentication) for more information.

***

### Authorization

Authorization information for the Trakt API contains not only the access token but also a refresh token, that makes it possible to retrieve new authorization information without authenticating the user again and without the need of the user to interact.

The **`TraktAuthorization`** class represents such authorization information. It also contains the UTC DateTime, when it was created and can tell you if it is expired and if the containing authorization information can be [refreshed](https://github.com/henrikfroehling/TraktApiSharp/wiki/05-Authentication#refresh-authentication).
You can get a new **`TraktAuthorization`** instance by authenticating the user either with [OAuth](https://github.com/henrikfroehling/TraktApiSharp/wiki/05-Authentication#oauth-authentication)- or [Device](https://github.com/henrikfroehling/TraktApiSharp/wiki/05-Authentication#device-authentication)-Authentication.

If you already have an access token (and optionally a refresh token), you can create a new **`TraktAuthorization`** instance in one of the following ways:

```csharp
var authorization = TraktAuthorization.CreateWith("existing access token");

// or

var authorization = TraktAuthorization.CreateWith("existing access token", "existing refresh token");

// or,
// if you also have the DateTime, when the authorization was created
// and the value, after which the authorization expires

var createdAt = DateTime.Now.AddDays(-30); // 30 days ago
var expiresInSeconds = 3600 * 24 * 90 // 90 days (default value), has to be in seconds

var authorization = TraktAuthorization.CreateWith(createdAt, expiresInSeconds, "existing access token");
var authorization = TraktAuthorization.CreateWith(createdAt, expiresInSeconds, "existing access token", "existing refresh token");

// or

var authorization = TraktAuthorization.CreateWith(expiresInSeconds, "existing access token");
var authorization = TraktAuthorization.CreateWith(expiresInSeconds, "existing access token", "existing refresh token");

// or

var authorization = TraktAuthorization.CreateWith(createdAt, "existing access token");
var authorization = TraktAuthorization.CreateWith(createdAt, "existing access token", "existing refresh token");
```

And then just pass it to your **`TraktClient`** instance:

```csharp
client.Authorization = authorization;
```

***

### OAuth Authentication

The workflow for authenticating users with the [traditional OAuth method](http://docs.trakt.apiary.io/#reference/authentication-oauth) is the following:

1. Create an authorization URL: `string authorizationUrl = client.OAuth.CreateAuthorizationUrl();`
2. Your users need to visit the **`authorizationUrl`**'s webpage.
3. Your users need to provide you a PIN code that they get from Trakt.tv.
4. Get authorization with the PIN code provided by your users:

```csharp
string code = "12345678"; // PIN code from your users
TraktAuthorization authorization = await client.OAuth.GetAuthorizationAsync(code);

// or

client.Authentication.OAuthAuthorizationCode = code;
TraktAuthorization authorization = await client.OAuth.GetAuthorizationAsync();
```

**_Note: You don't need to pass the returned `TraktAuthorization` to your `TraktClient` instance. This happens automatically inside the library._**

**_Note: A `TraktAuthenticationOAuthException` will be thrown if the code provided by your users is invalid._**

[Here](https://github.com/henrikfroehling/TraktApiSharp/blob/master/Examples/Authentication/TraktOAuthAuthenticationExample/OAuthAuthentication.cs) is an example of how to authenticate a user with OAuth Authentication.

***

### Device Authentication

The workflow for authenticating users with the [Device method](http://docs.trakt.apiary.io/#reference/authentication-devices) is the following:

1. Create a new **`TraktDevice`**: `TraktDevice device = await client.DeviceAuth.GenerateDeviceAsync();`
The returned TraktDevice is valid for about ten minutes and contains a device code and a verification URL.
2. Your users need to visit the **`device.VerificationUrl`**'s web page and to enter the **`device.UserCode`** on that web page.
3. Simultaneously you need to poll for the new authorization. This process will stop as soon as your users have authenticated your application. But the process will not take any longer than 10 minutes. If your users have not authenticated your application after the given time period, you need to start over the whole process as of step (1).

```csharp
TraktAuthorization authorization = await client.DeviceAuth.PollForAuthorizationAsync();
```

**_Note: You don't need to pass the returned `TraktAuthorization` to your `TraktClient` instance. This happens automatically inside the library._**

**_Note: A `TraktAuthenticationDeviceException` will be thrown, if `PollForAuthorizationAsync()` fails._**

[Here](https://github.com/henrikfroehling/TraktApiSharp/blob/master/Examples/Authentication/TraktDeviceAuthenticationExample/DeviceAuthentication.cs) is an example of how to authenticate a user with Device Authentication.

***

### Refresh Authentication

The Trakt authorization information will be valid for about 90 days for each one of your users. You need to refresh the authorization before the current one expires. Your **`TraktAuthorization`** needs to have a valid refresh token set. You can check this with its property **`IsRefreshPossible`**.
The **`TraktAuthorization`** class has the property **`IsExpired`**, that tells you if it is expired.
To check, if an authorization was revoked by the user, you can call the following method:

```csharp
bool expiredOrRevoked = await client.Authentication.CheckIfAuthorizationIsExpiredOrWasRevokedAsync();

// or

TraktAuthorization yourAuthorization = TraktAuthorization.CreateWith("access token");
bool expiredOrRevoked = await client.Authentication.CheckIfAuthorizationIsExpiredOrWasRevokedAsync(yourAuthorization);
```

Alternatively, you can directly check an access token:

```csharp
string myAccessToken = "access token";
bool revoked = await client.Authentication.CheckIfAccessTokenWasRevokedOrIsNotValidAsync(myAccessToken);
```

To actually refresh the current authorization, simply call the following method:

```csharp
TraktAuthorization newAuthorization = await client.DeviceAuth.RefreshAuthorizationAsync();
```

**_Note: You don't need to pass the returned `TraktAuthorization` to your `TraktClient` instance. This happens automatically inside the library._**

***

### Revoke Authentication

Revoking the current authorization is also very simple:

```csharp
await client.DeviceAuth.RevokeAuthorizationAsync();
```

**_Note: After a successful call to `RevokeAuthorizationAsync()`, `TraktClient.Authorization` will return a default and invalid `TraktAuthorization` instance._**