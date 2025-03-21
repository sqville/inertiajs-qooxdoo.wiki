# General Notes

## Inertiajs
* Only require Inertia's core package.
* Must modify the local commonjs package (node_modules/@inertiajs/core/dist/index.js) to properly require axios.
* You must add @inertiaHead and @inertia compiler hints to the template page.

## Qooxdoo
* Application.js file contains a member function called "createInertia" that "removes" the component aspect of Inertia for qooxdoo by wrapping Inertia.router.init function with "inertia.router.initqx". This wrapper function includes an empty resolveComponent object and a resolved swapComponent promise. 
> Note: Not sure of any unintended consequences with this approach.
* All UI components needing to interact with the backend are passed, by reference, the following two key objects:
  * irouter - an initialized Inertia.router object.
  * qxmsg - a qx.event.Messaging object, configured in qxapp/views/TabView.js for each page. This object contains instructs on what to do onSuccess of an irouter.get|post|put|delete call.
* qxapp.components.form.MFormDataChange - Mixin that patches qx.ui.form.Form to enable an **original** form-data-change feature using a new Resetter (qxapp.components.form.Resetter). The new Resetter has a function called "origchange" that returns true if any of the form's data has been modified. If true then the form's submit button is enabled.
 