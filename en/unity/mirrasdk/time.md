---
title: Time
nav_order: 100
nav_group: mirrasdk-en
permalink: /en/unity/mirrasdk/time
---

# Time

It is mandatory to replace all calls to Time.timeScale with MirraSDK.Time.Scale. This is necessary to avoid conflicts caused by multiple systems using Time.timeScale simultaneously, because MirraSDK controls Time.timeScale to enable/disable the game's pause functionality.

Instead of using Time.timeScale, you should use:

```csharp
// get the time scale
float timeScale = MirraSDK.Time.Scale;

// set the time scale value
MirraSDK.Time.Scale = 1.0f;
```

Get the current time as a DateTime:

```csharp
DateTime currentDate = MirraSDK.Time.CurrentDate;
```

Get the current holiday:

```csharp
HolidayType holiday = MirraSDK.Time.CurrentHoliday;
```

## Automatic Pause on the Web

On the web MirraSDK pauses the game, through `MirraSDK.Time.Scale` and the audio, while:

1. The tab is hidden.
2. An interstitial or rewarded ad is shown.
3. The game has lost focus, for example after a click outside the game frame. If the browser does not report the focus coming back, the next click, tap or key press in the game ends this pause. On CrazyGames a loss of focus does not pause the game at all.
