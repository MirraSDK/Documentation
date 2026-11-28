---
title: Device
nav_order: 100
nav_group: mirrasdk-en
permalink: /en/unity/mirrasdk/device
---

# Device

## Device Information

Check if the device is mobile:

```csharp
bool isMobile = MirraSDK.Device.IsMobile;
```

On the web `IsMobile` is `true` when the primary pointer is coarse, as on touch screens. On CrazyGames it comes from the device type CrazyGames reports: phones and tablets are mobile, desktops are not, also with a touch screen (see [CrazyGames](crazygames)).

Get the operating system type:

```csharp
SystemType systemType = MirraSDK.Device.SystemType;
```

## Cursor Settings

Show or hide the cursor:

```csharp
// show cursor
MirraSDK.Device.CursorVisible = true;

// hide cursor
MirraSDK.Device.CursorVisible = false;
```

Lock or unlock the cursor:

```csharp
// lock cursor
MirraSDK.Device.CursorLock = CursorLockMode.Locked;

// unlock cursor
MirraSDK.Device.CursorLock = CursorLockMode.None;
```

## Device Browser

Open a page in the browser:

```csharp
MirraSDK.Device.OpenURL("https://example.com");
```
