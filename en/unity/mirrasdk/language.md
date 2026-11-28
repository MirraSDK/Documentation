---
title: Localization
nav_order: 100
nav_group: mirrasdk-en
permalink: /en/unity/mirrasdk/language
---

# Localization

It is mandatory to bind the game's localization to the language returned by the property below in order to pass moderation on most web platforms.

Get the current platform language:

```csharp
LanguageType languageType = MirraSDK.Language.Current;
```

Where a web platform does not report a language, the browser language decides. Belarusian, Kazakh and Uzbek (`be`, `kk`, `uz`) return `Russian`; Ukrainian returns `Ukrainian`. Any other unsupported language returns `English`.

On CrazyGames the language comes from the locale CrazyGames reports, never from the browser, and is `English` when there is none (see [CrazyGames](crazygames)).
