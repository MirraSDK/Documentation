---
title: Время
nav_order: 100
nav_group: mirrasdk-ru
permalink: /ru/unity/mirrasdk/time
---

# Время

Обязательно следует заменить все вызовы Time.timeScale на MirraSDK.Time.Scale. Делать это нужно для того, чтобы избежать конфликтных ситуаций использования Time.timeScale всеми подряд, потому что MirraSDK контролирует Time.timeScale для включения / отключения паузы в игре.

Вместо использования Time.timeScale необходимо использовать:

```csharp
// получить скорость времени
float timeScale = MirraSDK.Time.Scale;

// изменить значение скорости времени
MirraSDK.Time.Scale = 1.0f;
```

Получить текущее время в виде DateTime:

```csharp
DateTime currentDate = MirraSDK.Time.CurrentDate;
```

Получить текущий праздник:

```csharp
HolidayType holiday = MirraSDK.Time.CurrentHoliday;
```

## Автоматическая пауза в вебе

В вебе MirraSDK ставит игру на паузу через `MirraSDK.Time.Scale` и звук, пока:

1. Вкладка скрыта.
2. Показывается межстраничная реклама или реклама за вознаграждение.
3. Игра потеряла фокус, например после клика за пределами окна игры. Если браузер не сообщает о возврате фокуса, эту паузу снимает следующий клик, касание или нажатие клавиши в игре. На CrazyGames потеря фокуса вообще не ставит игру на паузу.
