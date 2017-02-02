Guidelines for migrating each component:

* Delete the local `module.js` file and all usages of `MODULE`.
* Delete usage of local `Component` class.
  * Use `React.PureComponent` or a SFC when no custom life cycles are required.
  * Else use `React.Component`.
* Prefix all components with `Toolkit` and remove default export.
* Add a new default export that wraps the component with a `style()` call.
  * Map all style class names to to the Sass class names.
  * Updated component class name usage.
  * Use `classes` to join them.
* Add `classNames` prop type.
* Use anonymous/fat arrow functions for event handlers (methods with `@bind`).
* Use destructuring with props.
* Rename Sass file to `style.scss`.
* Remove usage of `states` (like in prop types and classes).
* Remove `@` decorators and replace with standard JS.
* Write tests with Jest.
  * Located in "/tests".
  * Run with `yarn run jest`.
* Write stories using Storybook.
  * Located in "/stories".
  * Run with `yarn run storybook`, then go to http://localhost:9001.
* Add types using Flowtype.
  * Add a `types.js` file for each component.
  * Run with `yarn run flow`.