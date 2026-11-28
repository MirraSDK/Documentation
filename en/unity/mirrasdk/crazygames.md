---
title: CrazyGames
nav_order: 200
nav_group: mirrasdk-en
permalink: /en/unity/mirrasdk/crazygames
---

# CrazyGames

MirraSDK runs a game on CrazyGames through the usual MirraSDK API with the `MirraWeb` configuration. Game code does not call the CrazyGames SDK directly. This page lists what MirraSDK 5.2.7 does differently on CrazyGames.

### Loading the CrazyGames SDK

CrazyGames requires its SDK to load before any other script of the page. With the MirraGames WebGL template, set the template tag `CRAZYGAMES_SDK` to `true` (see [WebGL Template](webgl-template)). The page then loads `crazygames-sdk-v3.js` as the first script, and MirraSDK reuses it instead of adding it a second time. Without the tag, MirraSDK adds the script itself at startup.

MirraSDK waits up to 10 seconds for the script and for `init()` of the CrazyGames SDK. If the script is blocked or fails, or `init()` does not finish in time, the game starts on the fallback modules:

1. Saves go to the browser `localStorage` instead of the CrazyGames data store.
2. Interstitial and rewarded ads report unavailable.
3. No CrazyGames game events are sent (`gameplayStart`, `gameplayStop`, `loadingStop`, `happytime`).
4. The language is English, payments are unavailable, and `IsMobile` follows the pointer type of the browser.
5. `MirraSDK.Platform.Current` still returns `CrazyGames`.

A CrazyGames SDK that finishes or fails after these 10 seconds is logged as a warning and is not used for the rest of the session.

The SDK tag is a regular blocking script, as CrazyGames requires. If its request is accepted but never answered, the browser cannot continue loading the page and the game does not start. This happens only when the CrazyGames SDK host itself does not respond.

### Language and Device

`MirraSDK.Language.Current` comes from the locale that CrazyGames reports (`user.systemInfo.locale`), never from the browser language. Without a locale, or when the CrazyGames SDK is not available, it is English. Locales `be`, `kk` and `uz` return `Russian`, the same as on other platforms (see [Localization](language)).

`MirraSDK.Device.IsMobile` comes from the device type that CrazyGames reports (`user.systemInfo.device.type`): `mobile` and `tablet` are mobile, `desktop` is not, also on a laptop with a touch screen. Without a device type the pointer rule of other platforms applies.

### In-Game Purchases

CrazyGames does not offer payments through MirraSDK. `MirraSDK.Payments.IsPaymentsAvailable` returns `false` there, also when the CrazyGames SDK is blocked. Hide purchase buttons and offer the items in another way when it is `false`.

### Audio

MirraSDK follows the CrazyGames mute setting (`game.settings.muteAudio`). While it is on, `AudioListener.volume` stays `0`, and values set through `MirraSDK.Audio.Volume` are kept and applied when the setting goes off. Use `MirraSDK.Audio.Volume` instead of `AudioListener.volume`, as on every platform (see [Audio Settings](audio)).

### Pause

A click outside the game frame does not pause the game on CrazyGames. Unity reports such a click as a loss of focus; MirraSDK ignores it there. Hiding the tab, ads and other platform events still pause the game. See [Time](time) for the pause rules on other web platforms.

### Ads

1. Banners are not available. `MirraSDK.Ads.IsBannerAvailable` is `false`, and banner calls do nothing.
2. When the CrazyGames SDK reports an ad blocker, interstitial and rewarded ads report unavailable for the rest of the session. Check `MirraSDK.Ads.IsRewardedAvailable` before showing a rewarded ad button.
3. Achievements and leaderboards are not available. Their calls do nothing, and `GetScore` returns `0`.

### Saving Progress

Progress is stored in the CrazyGames data store. If reading it fails, MirraSDK tries again after 1 second. If the second read fails too, saving is disabled for the session, so an empty save never overwrites the stored progress. The log shows `data read failed again, saving is disabled for this session`.

### Testing Locally

A local build can run with the CrazyGames code path by opening it with `?mirraPlatform=CrazyGames` (see [Platform](platform)). The CrazyGames SDK runs in its local demo mode there: demo ads and default system info.
