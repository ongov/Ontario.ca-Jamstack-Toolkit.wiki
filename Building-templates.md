# Working with Templates

The Jamstack Toolkit is built on top of the [Eleventy static site generator](https://www.11ty.dev/); you can refer to [Eleventy's documentation on template usage in general](https://www.11ty.dev/docs/templates/) for many questions about working with templates.

This documentation specifically focuses on features or customizations in the Jamstack Toolkit related to building and managing templates.

## Template Globals

A number of useful template globals are defined for convenience in `src/_includes/core/layout.njk`, under the `templateGlobals` namespace. Notably for common use cases:
* `templateGlobals.assetsRoot` is a relative reference to the deployed location of the `src/assets` folder
* `templateGlobals.designSystemRoot` is a relative reference to the deployed location of the [Ontario Design System](https://designsystem.ontario.ca/) assets