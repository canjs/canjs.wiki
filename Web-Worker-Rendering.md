These are notes on the implementation of Web Worker Rendering.

# Lifecycle

## Page Load

User application is loaded in a Web Worker.  can-min loads in the Browser window to handle event delegation and diffing/patching the real DOM.

* (worker) Initial render to virtual DOM. postMessage result.
* (worker) Sends message on which DOM events need to be listened to.
* (browser) Receive initial result.  Diff/patch existing DOM.
* (browser) Receives DOM event list, sets up listeners.

## Data change

When data changes it will trigger can/view/live to update the Virtual DOM. We can wrap `live.listen` to hook into all DOM changes.

* (worker) Send changed vdom element with its path like "0.2.0.1".
  * Or possibly an id assigned to each Node.
* (browser) Receive vdom element, find real DOM counterpart diff/patch.

## DOM Events

When a DOM event occurs (like a user clicks a button) we must send the event to the worker side so user code can act.

* (browser) Has listener for each event the application is interested in. Captures and calls preventDefault().  Sends event object to the worker side.
  * Includes path/id to the target element.
* (worker) Triggers event on the vdom element with a wrapped preventDefault.
* (worker) If preventDefault is not called sends message back to browser side.
* (browser) Receives event again and re-triggers on the target element.