## Setting the header style

You can set your application to use either the Ontario.ca main website header or the Ontario application header used for applications and subsites outside of the main website using the `useApplicationHeader` boolean option in `src/_data/app/app-globals.js`

For full details on the two header styles available in the Ontario Design System, consult these two pages:

- [Ontario.ca header](https://designsystem.ontario.ca/components/detail/ontario-header.html) - _mandatory for all pages that are part of the main ontario.ca website_
- [Application header](https://designsystem.ontario.ca/components/detail/application-header.html) - _for applications and subsites outside of the main ontario.ca website_

To set the `useApplicationHeader` option differently for specific pages from the global config, you can specify it in the YAML front matter of the page:

> `useApplicationHeader: true`

### Links in the application subheader

Link text and URLs for the application menu can be configured using the locale file `/src/_data/app/app-locale-strings.js`, under the `applicationHeader.navMenu` key.

## Setting the footer style

Two footer styles are supported:

- `default`, the standard Ontario.ca footer.
- `expanded`, a footer including the standard content that can also be customized with additional content using the template in `src/_includes/app/_footer_expanded.njk`. The additional content included is an example only.

The footer style is set in `src/_data/app/app-globals.js`.

For full details and guidelines on footer styles in the Ontario Design System, consult the [documentation on Ontario.ca footers](https://designsystem.ontario.ca/components/detail/footers.html).

To set the footer style differently for specific pages from the global config, you can specify it in the YAML front matter of the page:

> `footerType: expanded`