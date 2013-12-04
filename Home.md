_Documentation is in-progress_

## Overview

Two principal services are provided: `$keepalive` and `$idle`. Each has a provider that can be used to configure options. They both communicate to the angular application through events on the root scope.

### $keepalive Service
`$keepalive` is used to periodically broadcast the `$keepalive` event on the root scope. You can listen on this event and respond however you like. Usually, you'd make an HTTP request to some endpoint to keep the user's session alive. As such, it can be configured to make an `$http` request for you.

[[Read the documentation for `$keepalive` and `$keepaliveProvider`|$keepalive and $keepaliveProvider]]

### $idle Service
`$idle` is used to watch for user events to bubble up to `document.body`. Once you start watching for idleness, a timeout will start. If that timeout expires, it will broadcast the `$idleStart` event on the root scope enter the warning phase. During the warning phase, the `$idleWarning` event will be broadcast every second, counting down to zero. When the countdown hits zero, the `$idleTimeout` event is broadcast, indicating the user's session has expired. If at any time the user triggers a watched event, it will reset the idle and warning timeouts and states and broadcast the `$idleEnd` event on the root scope. If the user keeps clicking, scrolling, etc. within the idle duration, they can ostensibly stay logged in forever.

[[Read the documentation for `$idle` and `$idleProvider`|$idle and $idleProvider]]

These services may be used independently.