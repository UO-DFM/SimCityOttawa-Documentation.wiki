The TimeManager keeps track of the current real-time date and in-game date.

It exposes two public properties for other scripts to utilize
- Realtime: DateNow
- Game time: InGameDate

These can be accessed by `TimeManager.Instance.DateNow`;

Exposes a method `RefreshTime()` to allow other scripts to request the TimeManager to resync with the server. This is useful if you want accurate countdowns but should only be called in certain intervals, not every frame.

Creates a cloud function `SCO_TimeSync` to fetch server time

Stores two new properties in save data
```
dateQuit
gameDateQuit
```

When logging back in, the in-game date is adjusted according to how much real time has passed since the game has been off