## Headers

### Setting the header style

You can set your application to use either the Ontario.ca main website header or the Ontario application header used for applications and subsites outside of the main website using the `useApplicationHeader` boolean option in `src/_data/app/app-globals.js`.

For full details on the two header styles available in the Ontario Design System, consult these two pages:

- [Ontario.ca header](https://designsystem.ontario.ca/components/detail/ontario-header.html) - mandatory for all pages that are part of the main Ontario.ca website
- [Application header](https://designsystem.ontario.ca/components/detail/application-header.html) - for applications and subsites outside of the main Ontario.ca website

To set the `useApplicationHeader` option differently for specific pages from the global config, you can specify it in the front matter of the page:

```javascript
useApplicationHeader: true
```

### Application title and links in the application subheader
Application title, link text and URLs for the application menu can be configured using the locale file `/src/_data/app/app-locale-strings.json`, using the `applicationHeaderkey`.
 
The `core` locale file at `/src/_data/core/core-locale-strings.json` contains a default set of localized title and links that can be copied to the app locale file and replaced. Do not modify the application subheader localization directly in the `core` file.

## Footers

### Setting the footer style

Two footer styles are supported:

- `default` - the standard Ontario.ca footer.
- `expanded` - a footer including the standard content that can also be customized with additional content using the template in `src/_includes/app/_footer_expanded.njk.` The additional content included is an example only.

The footer style is set in `src/_data/app/app-globals.js`.

For full details and guidelines on footer styles in the Ontario Design System, consult the [documentation on Ontario.ca footers](https://designsystem.ontario.ca/components/detail/footers.html).

To set the footer style differently for specific pages from the global config, you can specify it in the front matter of the page: `footerType: expanded`

### Translating content for the expanded footer

Any content for the expanded footer should be localized using the approach described in the section [Providing content in different languages](/3_user-manual/3b_working-with-the-toolkit/3b.2_providing-content-in-different-languages.md). The example expanded footer's localized strings in `/src/_data/core/core-locale-strings.json` should not be modified. Instead, create any localized strings for your specific application's expanded footer in `/src/_data/app/app-locale-strings.json`.