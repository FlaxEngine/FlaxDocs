# Gameplay Timers

`Timer` schedules a callback after a delay, with optional repeating execution. It is useful for gameplay events such as delayed effects, cooldowns, and periodic actions.

## Create, run, and destroy

`Create` method registers a timer and returns a handle (as small as `uint32`). The first callback runs when the delay expires. A negative loop interval (the default, `-1`) makes it a one-shot timer; after invoking the callback, the service removes it automatically. For a repeating timer, the service resets its countdown to the loop interval after each callback. An interval of `0` invokes the callback on every timer update.

Destroy repeating timers when they are no longer needed. Destroying stops future callbacks and removes the timer; a one-shot timer is already removed after it runs. A timer handle is a value, so destroying one copy does not reset other copies—avoid using those copies afterward. Pause and resume with `Timer.Pause(timer)` / `Timer.Pause(timer, true)`.

## Example

# [C#](#tab/code-csharp)
```cs
private Timer _timer; // Handle to a timer (uint)

private void StartCooldown()
{
    // One shot afetr 2 seconds
    _timer = Timer.Create(ActivateAbility, 2.0f);
}

private void StartRepeatingAction()
{
    // Repeats every 0.5 seconds (starts after 1s)
    _timer = Timer.Create(ApplyEffect, 1.0f, 0.5f);
}

private void StopAction()
{
    Timer.Destroy(_timer);
}
```
# [C++](#tab/code-cpp)
```cpp
#include "Engine/Scripting/Timer.h"

Timer _timer; // Handle to a timer (uint32)

void StartCooldown()
{
    // One shot after 2 seconds
    _timer = Timer::Create([this]()
    {
        ActivateAbility();
    }, 2.0f);
}

void StartRepeatingAction()
{
    // Repeats every 0.5 seconds (starts after 1s)
    _timer = Timer::Create([this]()
    {
        ApplyEffect();
    }, 1.0f, 0.5f);
}

void StopAction()
{
    // Cancels the timer
    Timer::Destroy(_timer);
}
```
***
