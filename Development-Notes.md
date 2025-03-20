# General Notes

## Inertiajs
* Only require Inertia's core package
* Need to modify the local commonjs package (node_modules/@inertiajs/core/dist/index.js) to properly require axios

## Qooxdoo
* Application.js file contains a member called "createInertia" that "removes" the component aspect of Inertia for qooxdoo by wrapping Inertia.router.init function with "inertia.router.initqx". This wrapper includes empty resolveComponent and swapComponent values.
> Note: Not sure if excluding the component feature in this manner introduces any unintended issues.
* All UI components needing to interact with the backend are passed, by reference:
  * Inertia.router (called irouter)
  * qxmsg - a qx.event.Messaging object, configured in qxapp/views/TabView.js. This directs the UI based on the given URL
 