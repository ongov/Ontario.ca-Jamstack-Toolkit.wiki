You can use the `jam-on.mjs` command line interface tool to pull in certain changes from the Ontario.ca Jamstack Toolkit repo, using this command: `node jam-on.mjs update [desired tag or branch]`

This script will update:

- any `core` files or folders in `src` or `.jam-on`
- the `src/assets/vendor` directory that contains the Ontario Design System files and other third-party dependencies
- the `jam-on.mjs` command line tool itself

Refer to the [toolkit repository on GitHub](https://git.ontariogovernment.ca/service-integration/application-development-toolkit/jamstack-application-toolkit) for available release tags.