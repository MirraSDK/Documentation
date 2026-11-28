---
title: Площадка
nav_order: 100
nav_group: mirrasdk-ru
permalink: /ru/unity/mirrasdk/platform
---

# Площадка

Получить тип платформы, на которой запущена игра:

```csharp
PlatformType platform = MirraSDK.Platform.Current;
```

Получить тип окружения, в котором запущена игра:

```csharp
DeploymentType deployment = MirraSDK.Platform.Deployment;
```

Получить уникальный идентификатор игры на платформе:

```csharp
string appId = MirraSDK.Platform.AppId;
```

Поделиться игрой:

```csharp
MirraSDK.Platform.ShareGame("message text");
```

Оценить игру:

```csharp
MirraSDK.Platform.RateGame();
```

## Локальная проверка площадки

В вебе площадка определяется по адресу страницы. Сборку, запущенную на своем компьютере, можно запустить с кодом другой площадки, добавив к адресу `mirraPlatform`:

```
http://localhost:8080/?mirraPlatform=CrazyGames
```

Параметр работает, только если хост страницы ровно `localhost`, `127.0.0.1` или `[::1]` либо оканчивается на `.localhost`. На любом другом хосте, в том числе на площадках, он игнорируется, поэтому ту же сборку можно загружать без изменений. Площадка, заданная в конфигурации MirraWeb (`Force Platform Type`), имеет приоритет над параметром.

`MirraSDK.Platform.Current` возвращает площадку, с которой работает SDK: определенную автоматически, заданную через `mirraPlatform` или заданную в конфигурации.
