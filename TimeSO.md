# class TimeSO extends [[TimeSOBase]]

## Public Events

`System.Action<bool>` [`PausedChangedEvent`](#PausedChangedEvent)


`System.Action` [`TimeZeroedEvent`](#TimeZeroedEvent)


`System.Action` [`FixedTimeZeroedEvent`](#FixedTimeZeroedEvent)

## Public Properties

`bool` [`Paused`](#Paused)

## Inherited Public Properties

`float` [`Time`](TimeSOBase#Time)

`float` [`FixedTime`](TimeSOBase#FixedTime)

`float` [`DeltaTime`](TimeSOBase#DeltaTime)

`float` [`FixedDeltaTime`](TimeSOBase#FixedDeltaTime)

## Public Methods

`void` [`Pause()`](#Pause)

`void` [`Resume()`](#Resume)

`void` [`Zero()`](#Zero)

`void` [`ZeroTime()`](#ZeroTime)

`void` [`ZeroFixedTime()`](#ZeroFixedTime)

# API

## Events

### PausedChangedEvent

`public System.Action<bool> PausedChangedEvent`

Invoked whenever the `Paused` property is changed.

### TimeZeroedEvent

`public System.Action TimeZeroedEvent`

Invoked when the `ZeroTime` function is called.

### FixedTimeZeroedEvent

`public System.Action FixedTimeZeroedEvent`

Invoked when the `ZeroFixedTime` function is called.

## Properties

### Paused

`bool Paused`

If the time is paused.

Causes [`Time`](TimeSOBase#Time) and [`FixedTime`](TimeSOBase#FixedTime) to be constant, and [`DeltaTime`](TimeSOBase#DeltaTime) and [`FixedDeltaTime`](TimeSOBase#FixedDeltaTime) to be 0.

Internally, causes [`Pause`](#Pause) or [`Resume`](#Resume) to be called when set.

## Methods

### Pause

`public void Pause()`

Sets [`Paused`](#Paused) to true and invokes [`PausedChangedEvent(true)`](#PausedChangedEvent)

Internally, sets variables `float _lastPauseUnityTime` and `float _lastPauseUnityFixedTime`, which are then returned by the getters of `Time` and `FixedTime`.

### Resume

`public void Resume()`

Sets [`Paused`](#Paused) to false and invokes [`PausedChangedEvent(false)`](#PausedChangedEvent)

Internally, adds the delta between `Time.time` and `_lastPauseUnityTime` and between `Time.fixedTime` and `_lastPauseUnityFixedTime` to `float _totalPauseDuration` and `float _totalPauseFixedDuration`, respectively. The latter two values are then subtracted from `Time.time` and `Time.fixedTime` in the getters of `Time` and `FixedTime`.

### Zero

`public void Zero()`

Calls [`ZeroTime`](#ZeroTime) and [`ZeroFixedTime`](#ZeroFixedTime)

### ZeroTime

`public void ZeroTime()`

Updates internal variables so that [`Time`](TimeSOBase#Time) will start at 0 following the call. Also invokes [`TimeZeroedEvent`](#TimeZeroedEvent)

Interally, sets `float _totalPauseDuration` to `Time.time`

### ZeroFixedTime

Updates internal variables so that [`FixedTime`](TimeSOBase#FixedTime) will start at 0 following the call. Also invokes [`FixedTimeZeroedEvent`](#FixedTimeZeroedEvent)

Interally, sets `float _totalPauseFixedDuration` to `Time.fixedTime`