---
title: WebGL Template
nav_order: 100
nav_group: mirrasdk-en
permalink: /en/unity/mirrasdk/webgl-template
---

# WebGL Template

The MirraGames WebGL template shows a loading screen with a progress bar, keeps the page from scrolling and reports load errors on the page instead of in a browser dialog. Select it in `Player Settings > Resolution and Presentation > WebGL Template`. Its options are template tags in the same section; an empty tag keeps the default.

### Installing the Template

The template lives in the [MirraGamesTemplate](https://github.com/MirraSDK/MirraGamesTemplate) repository; the SDK package does not bundle it. Download the latest release and copy its contents into a folder of your project such as `Assets/WebGLTemplates/MirraGamesTemplate`, then select that folder in the WebGL Template setting. To update the template, replace the contents of the folder with a newer release.

Builds for YouTube Playables use a separate template from the [YouTubePlayablesTemplate](https://github.com/MirraSDK/YouTubePlayablesTemplate) repository. It is installed the same way.

### Template Tags

1. `CRAZYGAMES_SDK`: `true` loads the CrazyGames SDK as the first script of the page, which CrazyGames requires. Only the value `true` turns it on; an empty value or `false` leaves the script out. Set it only for CrazyGames builds (see [CrazyGames](crazygames)).
2. `DESKTOP_MAX_ASPECT_RATIO`: the widest aspect ratio of the game on desktop, for example `2`. A wider window shows bars on the sides; a narrower one uses the whole window. `DESKTOP_ASPECT_RATIO` instead locks the game to exactly one ratio and wins when both are set.
3. `PAGE_TITLE`: the page title. Unity removes some characters, such as `:`, from the product name, so use this tag when the title contains them. When it is empty, the product name is used.
4. `MOBILE_PORTRAIT_ASPECT_RATIO` and `MOBILE_LANDSCAPE_ASPECT_RATIO`: an exact aspect ratio on phones in each orientation.
5. `LANDSCAPE_ONLY` and `PORTRAIT_ONLY`: `true` shows a rotate hint on phones held the other way. Leave them empty on platforms that show their own hint.
6. `DEVICE_PIXEL_RATIO`: a fixed render scale, for example `1` to lower the resolution on high density screens. Empty or `0` uses the ratio of the browser.

### Page Behavior

1. Space, the arrow keys, PageUp, PageDown, Home and End do not scroll the page or the platform page around the game frame. Text typed into the game, spaces included, still reaches it.
2. The page does not bounce or reload when it is pulled down on touch screens.
3. If the game fails to load, a short message appears on the page and the details go to the browser console. The template never opens `alert` dialogs.
