
## Async events
The AsyncEvents utility extends the browser's native synchronous DOM event loop. 
Standard DOM `dispatchEvent` invocations are purely synchronous and return immediately. 
`AsyncEvents` provides a pattern for DOM nodes to dispatch custom events and cleanly `await` asynchronous execution routines,
state shifts, or data modifications executed by downstream listeners.

### Usage and lifecycle

developers can use `asyncOn` to subscribe to asynchronous events. 
Any Promise returned by the handler function is automatically intercepted and tracked by the event lifecycle.

```javascript

AsyncEvents.asyncOn(element, 'my-async-event', async (evt) => {
    const data = await fetch('/api/data').then(res => res.json());
    return data; 
});

```

or if the mixin is registered:

```javascript

element.asyncOn('my-async-event', async (evt) => {
    const data = await fetch('/api/data').then(res => res.json());
    return data; 
});


```

### Execution modes

When dispatching an event via `AsyncEvents.fireAsync`, you configure how the event handlers should be managed:


| Mode                 | Allowed Listeners | 0 Listeners Behavior | 1 Listener Behavior | >1 Listeners Behavior   | Resolution Value
| :---                 | :---              | :---                 | :---                | :---                    | :--- 
|`broadcast` (Default) | 0 or more         | Resolves             | Resolves            | Resolves (concurrently) | `Promise<any[]>` (Array of all listener results) 
|`pipeline`            | 0 or 1            | Resolves             | Resolves            | Throws an Error         | `Promise<any | undefined>` (Single result or undefined)
|`delegate`            | exactly 1         | Throws an Error      | Resolves            | Throws an Error         | `Promise<any>` (The sole listener result)

### Usage Examples: Broadcast Mode (Multicast Notification)
Let multiple decoupled listeners react asynchronously to a centralized action (e.g., saving data).

```javascript
// Listener A
AsyncEvents.asyncOn(document.body, 'app-save', async (evt) => {
    return await saveFormContent();
});
```

```javascript
// Listener B
AsyncEvents.asyncOn(document.body, 'app-save', async (evt) => {
    return await updateActivityLog();
});
```

```javascript
// Dispatcher
const event = new CustomEvent('app-save', { bubbles: true });
const savesCompleted = await AsyncEvents.fireAsync(this, event, { mode: 'broadcast' }); 
// Resolves to: [ResultFromForm, ResultFromActivityLog]
```

### Usage Examples: Pipeline Mode (Optional Middleware Interception)
Data-transformation hooks or validation overrides where you want at most one controller to manage or enrich a payload.

```javascript
// Optional Config Middleware Listener
AsyncEvents.asyncOn(document.body, 'config-resolve', async (evt) => {
    const extraConfig = await fetchSettings();
    return { ...evt.detail, ...extraConfig };
});
```

```javascript
// Dispatcher
const event = new CustomEvent('config-resolve', { bubbles: true, detail: baseConfig });
const modifiedConfig = await AsyncEvents.fireAsync(this, event, { mode: 'pipeline' });

// Falls back to the original base configuration if 0 listeners hooked in
const runningConfig = modifiedConfig ?? baseConfig;
```


### Usage Examples: Delegate Mode (Inversion of Control)

Explicit component command handling where the dispatching element requires exactly one broker or parent controller to satisfy its structural request.

```javascript
// Dispatcher
const event = new CustomEvent('request-modal-id', { bubbles: true });

try {
    // Guarantees exactly one orchestrator answers this event call.
    // Throws an error if 0 elements handle it, or if multiple handlers clash.
    const uniqueId = await AsyncEvents.fireAsync(this, event, { mode: 'delegate' });
    this.openModal(uniqueId);
} catch (error) {
    console.error("Critical: Component command is completely unhandled!", error);
}
```


## Components lifecycle

TODO

## Slots

TODO
