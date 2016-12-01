The TraktApiSharp library allows you to use the sandbox environment of the Trakt API, which is disabled by default:

```csharp
client.Configuration.UseSandboxEnvironment = true;
```

Some API requests support optional OAuth authorization. The library calls these requests without OAuth authorization.
But you can enforce the library to call these requests with OAuth authorization with the following setting:

```csharp
client.Configuration.ForceAuthorization = true;
```
