---
title: Platform
nav_order: 100
nav_group: mirrasdk-en
permalink: /en/unity/mirrasdk/platform
---

# Platform

Get the platform type on which the game is running:

```csharp
PlatformType platform = MirraSDK.Platform.Current;
```

Get the environment type in which the game is running:

```csharp
DeploymentType deployment = MirraSDK.Platform.Deployment;
```

Get the unique game identifier on the platform:

```csharp
string appId = MirraSDK.Platform.AppId;
```

Share the game:

```csharp
MirraSDK.Platform.ShareGame("message text");
```

Rate the game:

```csharp
MirraSDK.Platform.RateGame();
```

## Testing a Platform Locally

On the web the platform is detected from the page address. A build served from your own computer can run with the code path of another platform by adding `mirraPlatform` to the address:

```
http://localhost:8080/?mirraPlatform=CrazyGames
```

The parameter works only when the page host is exactly `localhost`, `127.0.0.1` or `[::1]`, or ends in `.localhost`. On any other host, platforms included, it is ignored, so the same build can be uploaded unchanged. A platform forced in the MirraWeb configuration (`Force Platform Type`) wins over the parameter.

`MirraSDK.Platform.Current` returns the platform the SDK runs with: the detected one, the one from `mirraPlatform`, or the forced one.
