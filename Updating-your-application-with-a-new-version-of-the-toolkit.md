You can use the `jam-on.mjs` command line tool to pull in certain changes from the Ontario.ca Jamstack Application Toolkit repo, using this command:
`node jam-on.mjs update [desired tag or branch]`

This script will update:

- any `core` files or folders in `src` or `.jam-on` - see **Modifying Code, Components, and Styles** for more details
- the `src/assets/vendor` directory that contains the Ontario Design System files and other third-party dependencies
- the `jam-on.mjs` command line tool itself

You should [refer to the Jamstack Application Toolkit repo](https://git.ontariogovernment.ca/service-integration/application-development-toolkit/jamstack-application-toolkit) for available release tags.