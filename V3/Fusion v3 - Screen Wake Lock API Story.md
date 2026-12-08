# Story: Screen Wake Lock API for Fusion v3

**Priority: High**

## User story

As an app developer using Fusion v3, I want a platform-level Screen Wake Lock API, so apps can keep the screen awake during activities that need continuous visibility.

## Acceptance criteria

1. The Screen Wake Lock API is available to Fusion v3 apps through the platform API surface, rather than as a market-monitoring-specific feature.
2. Fusion uses the API during active market monitoring to prevent the screen from dimming due to inactivity.
3. The wake lock is released when market monitoring ends or the user leaves the activity that requires it; it is not held indefinitely.
4. If the browser or device releases the wake lock when the page is hidden, the platform reacquires it when the page becomes visible again, if market monitoring is still active.
5. If the capability is unsupported or the request is denied, the app continues to function without a wake lock.
