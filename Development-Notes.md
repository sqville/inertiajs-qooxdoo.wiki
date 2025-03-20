# General Notes

## Inertiajs
* Only require Inertia's core package.
* Must modify the local commonjs package (node_modules/@inertiajs/core/dist/index.js) to properly require axios.

## Qooxdoo
* Application.js file contains a member function called "createInertia" that "removes" the component aspect of Inertia for qooxdoo by wrapping Inertia.router.init function with "inertia.router.initqx". This wrapper function includes empty resolveComponent and swapComponent values.
> Note: Not sure if excluding the component feature in this manner introduces any unintended issues.
* All UI components needing to interact with the backend are passed, by reference, two key objects:
  * irouter - an initialized Inertia.router object.
  * qxmsg - a qx.event.Messaging object, configured in qxapp/views/TabView.js for each page. This object contains instructs on what to do onSuccess of an irouter.get|post|put|delete call.
 