## `core` and `app`

The toolkit divides resources into `core` and `app` directories and files.

Avoid modifiying `core` files and directories to make it easier to bring future improvements from new versions of the toolkit into your application.

`app` files and directories are starting points for customizations your own product will need, especially when intersecting with `core` components
- `src/_includes/app/_head_custom.njk` allows the insertion of additional tags into the `<head>` portion of your templates
- `src/_includes/app/_main_content.njk` allows you to customize layout and otherwise in the main content area between the standard Ontario Design System header and footer components

## `core` template organization

The `core` markup template files in `src/_includes/core` have been named and organized following the [Atomic design](https://bradfrost.com/blog/post/atomic-web-design/) methodology to provide easier readability and maintainability.

At a high level:

- Atoms are UI elements that can’t be broken down any further and serve as the elemental building blocks of an interface.
- Molecules are collections of atoms that form relatively simple UI components.
- Organisms are relatively complex components that form discrete sections of an interface.
- Templates place components within a layout and demonstrate the design’s underlying content structure.

We have found this methodology helpful in organizing our various levels of markup templates, and would encourage downstream projects to consider it, especially as their markup templates grow in size and complexity. You can refer to the [Atomic design website](https://bradfrost.com/blog/post/atomic-web-design/) to learn about the methodology in detail.