---
title: Устройство
nav_order: 100
nav_group: mirrasdk-ru
permalink: /ru/unity/mirrasdk/device
---

# Устройство

## Информация об устройстве

Проверить мобильное ли устройство:

```csharp
bool isMobile = MirraSDK.Device.IsMobile;
```

В вебе `IsMobile` равно `true`, если основной указатель неточный, как на сенсорных экранах. На CrazyGames оно берется из типа устройства, который сообщает CrazyGames: телефоны и планшеты считаются мобильными, компьютеры нет, в том числе с сенсорным экраном (см. [CrazyGames](crazygames)).

Получить тип операционной системы:

```csharp
SystemType systemType = MirraSDK.Device.SystemType;
```

## Настройка курсора

Показать или спрятать курсор:

```csharp
// показать курсор
MirraSDK.Device.CursorVisible = true;

// спрятать курсор
MirraSDK.Device.CursorVisible = false;
```

Заблокировать или разблокировать курсор:

```csharp
// заблокировать курсор
MirraSDK.Device.CursorLock = CursorLockMode.Locked;

// разблокировать курсор
MirraSDK.Device.CursorLock = CursorLockMode.None;
```

## Браузер устройства

Открыть страницу в браузере:

```csharp
MirraSDK.Device.OpenURL("https://example.com");
```
