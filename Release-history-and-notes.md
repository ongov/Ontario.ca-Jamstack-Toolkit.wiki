## 2.1.1 (2023-05-26)

### Fixes

* Fixed a bug related to creating a new project with the `jam-on.mjs new` command that was causing premature quitting
* Removed code introduced in `2.1.0` related to macros for the [Ontario Design System](https://designsystem.ontario.ca/), as review and feedback indicated it wasn't functionally complete enough to justify release at this time

### Updating Your Project

To update a project based on the Toolkit to the latest version using the CLI, use the following command in the root of your project: `node jam-on.mjs update r2.1.1`

## 2.1.0 (2023-05-12)

### Features

* A set of [macros](https://mozilla.github.io/nunjucks/templating.html#macro) for the [Ontario Design System](https://designsystem.ontario.ca/) form components is now available. See the following new files for examples of usage:
  * `src/example-pages/forms.njk` (English language usage)
  * `src/pages-dexemple/formulaire.njk` (French language usage)
  * files in `src/_includes/core/atoms/ontario-design-system` (source files for macros)

### Fixes

* Fixed a bug related to links in the application header
* Application header: application title can now include a link

### Updating Your Project

To update a project based on the Toolkit to the latest version using the CLI, use the following command in the root of your project: `node jam-on.mjs update r2.1.0`

## 2.0.0 (2023-04-28)

### Features

* Ontario Design System upgraded to the latest release (1.2.1)
* Eleventy has been upgraded to the latest major version (^2.0.0)
* Favicons have been reimplemented using the guidelines of the Ontario Design System

### Fixes

* Fixed rendering bugs related to providing less than the full eight links for the the application header when customizing it using the application locale file

### Removed

* The `siteRoot` variable was removed from `src/_data/core/core-globals.js`, as it is unnecessary for the common deployment use case for Ontario.ca. If your downstream project makes use of this variable, you will need to replicate it in your application code.
* `src/_data/globals.js` file was removed due to not fitting the `core`/`app` separation and causing confusion. If your downstream project made use of the `globals.designSystemRoot` and `globals.assetsRoot` variables or other variables in the `global` namespace, these are now available in the `templateGlobals` namespace set in `src/_includes/core/layout.njk`, for use by template includes.

### Updating Your Project

To update a project based on the Toolkit to the latest version using the CLI, use the following command in the root of your project: `node jam-on.mjs update r2.0.0`

You will also need to do the following:
* Delete `src/_data/globals.js` if it exists in your project
* Replace any use of `globals` namespace values in your application templates with the new `templateGlobals` namespace
* Run these commands to upgrade Eleventy in your project: `npm install --save-dev @11ty/eleventy@2 config-chain`

#### Eleventy 2.0

As part of this release, we have updated to Eleventy 2.0. There are [many upstream improvements](https://www.11ty.dev/blog/eleventy-v2/), faster builds being the most notable. To upgrade Eleventy in an existing Jamstack project, use the following command in the root of your project: `npm install --save-dev @11ty/eleventy@2 config-chain`.

**Breaking changes from the release notes:**

- Bump minimum Node version to Node 14+
- Disable indented code blocks in Markdown by default
- Both `.git` and nested `node_modules` folders are ignored by default (previously we ignored `node_modules/**`, now `**/node_modules/**`)
- Dates will now be stripped from the parent directory for `page.fileSlug` when the file name is `index.*`. e.g. `YYYY-MM-DD-myslug/index.md` has a `page.fileSlug` of `myslug` when previously it was `YYYY-MM-DD-myslug`.
- Dots in global data file names should be preserved in key name for data cascade
- Removes deprecated in v1.0 (and undocumented) `renderData` feature (use Computed Data instead)
- Removes pre-processing global JSON data files with a template language
- Removes `--passthroughall` command line flag

**Major dependency bumps:**

- `liquidjs` from v9 to v10
- `luxon` from v2 to v3
- `markdown-it` from v12 to v13

**Verifying Eleventy 2.0:**

To the best of our knowledge, none of the breaking changes should affect current Jamstack Toolkit projects.  That said, the Eleventy team has helpfully [provided a tool](https://github.com/11ty/eleventy-upgrade-help) to identify issues related to this update. Using the helper tool is a multi step process:

1. From the root of your project, install the helper: `npm install @11ty/eleventy-upgrade-help@2`. Note that we do not need to save the dependency -- we'll only be using it temporarily.
2. Add the following code to the top of your `.app-eleventy.js`:

```
const UpgradeHelper = require("@11ty/eleventy-upgrade-help");
```

3. Inside the `appConfigFunc()` method, include the following call:

```
// If you have other `addPlugin` calls, it’s important that UpgradeHelper is added last.
eleventyConfig.addPlugin(UpgradeHelper);
```

4. Now build your project. Any upgrade related issues will be identified on the console.
5. If your build is clean, remove the code added in steps 2 and 3. You're done!

## 1.4.0 (2023-03-31)

### Features
- Add initial Nightwatch testing scaffold in the `release-testing` branch (core developer feature)
- Add `eslint` to the core developer toolchain (core developer feature)

### Fixes
- Run `eslint` on code and make changes to bring into conformance with new linter usage

## 1.3.1 (2023-03-06)

### Fixes:
- Fixed an error in generating the `hreflang` values when generating `<link>` tags to reference translated versions of a page

## 1.3.0 (2023-03-06)

### Features
- New features for Google Analytics tag usage:
  - By default, projects deployed under the Ontario.ca umbrella will use the existing Ontario.ca Google Analytics Tracking ID
  - Projects can also override this behaviour to use their own Tracking ID; refer to the full documentation for how to do this
- The `new` command of the `jam-on.mjs` CLI tool will now generate a default README file for a project
- The `update` command of the `jam-on.mjs` CLI tool will now check for an update to the CLI itself before proceeding
- The `core` templates have been substantially reorganized and refactored; this will not affect downstream projects

## 1.2.0 (2023-02-17)

### Features
- "Skip navigation" link added to the header template
- "Back to top link" added to the footer template
- A "generator" `meta` tag was added to the head tags templates to indicate which version of the toolkit was used to generate a given application

### Fixes
- Invalid URL in a favicon meta link corrected
- Better clean up of temporary files when an update from the `jam-on.mjs` CLI tool does not succeed

## 1.1.0 (2023-02-03)

### Features
- Added breadcrumb handling
- Added various sensible default `<head>` tags
- Added sensible default social media tags
- Updated styles and page templates to the [1.1.0 release of the Ontario Design System](https://designsystem.ontario.ca/docs/documentation/release-notes.html#a1.1.0)

### Fixes
- Search action on French-language pages now directs to French search page on Ontario.ca

## 1.0.2 (2023-01-25)
- Fixes a bug with the header search not working

## 1.0.1 (2023-01-17)
- Fixes a bug with `core` JavaScript assets not being updated as part of the update script

## 1.0.0 (2023-01-03)
- First official public release
- Default repo for update script switched to [GitHub](https://github.com/ongov/Ontario.ca-Jamstack-Toolkit)

## 0.24.0 (2023-01-03)
- Fix a bug with header menu localization

## 0.23.0 (2022-12-15)
- Update to the [1.0.0 release of the Ontario Design System](https://designsystem.ontario.ca/docs/documentation/release-notes.html#a1.0.0)

## 0.22.0 (2022-12-14)
- Add support for arrays to the `localeString` filter
- Moved the example localization strings for the application header and extended footer into the core locale file
- Ontario.ca favicon definitions are now included

## 0.21.0 (2022-12-01)
- Update `README` and `CONTRIBUTING` files
- Update design system icon definitions

## 0.20.0 (2022-11-08)
- Add synchronization of header global navigation menu from the Ontario.ca CMS

## 0.19.0 (2022-11-04)
- Update template for generated `package.json` file when starting a new project

## 0.18.0 (2022-10-21)
- Update copyright to King's Printer language and links
- Update to latest Ontario Design System

## 0.17.0 (2022-09-14)
- Update to the latest version of the Ontario Design System

## 0.16.0 (2022-08-31)
- Remove use of `_page_dates.njk` component in example pages
- Update `README`

## 0.15.1 (2022-08-22)
- Fix a bug in `jam-on.mjs` project starter script when local `.git` directory does not exist, as will be the case in releases not cloned from Git

## 0.15.0 (2022-08-10)
- Add project starter automation to `jam-on.mjs`

## 0.14.0 (2022-07-21)
- Convert update script from shell to Node-based (`jam-on.mjs`)

## 0.13.0 (2022-07-15)
- Add documentation of the file structure, reorganize the example pages, add an example app-level component

## 0.12.0 (2022-07-12)
- Update to latest version of Ontario Design System

## 0.11.0 (2022-07-05)
- Total refactoring of footer to take advantage of locale features and eliminate the need for separate English and French templates
- Refactoring config files into `core` and `app` pattern

## 0.10.0 (2022-06-22)
- Total refactoring of header to take advantage of locale features and eliminate the need for separate English and French templates

## 0.9.0 (2022-06-06)
New `_main_content.njk` file in `src/_includes/app` to allow customization of main content area outside of `core`

## 0.8.2 (2022-06-06)
- Make page content full-height even when content is short

## 0.8.1 (2022-06-06)
- Fix a bug related to some files being encoded UTF-8 with BOM instead of just UTF-8

## 0.8.0 (2022-06-01)
- Add the prettier code formatter

## 0.7.0 (2022-05-30)
- Enhance `localeStrings` to allow nesting of keys for better content organization, and to allow markdown in the `localeStrings`

## 0.6.0 (2022-05-20)
- Added `update-jamstack-toolkit.sh` script

## 0.5.0 (2022-05-19)
- Moved site root configuration into `src/_data/app/app-globals.js` from `src/_data/core/core-globals.js`

## 0.4.0 (2022-05-17)
- Add option to use the application header from the Ontario Design System instead of the main Ontario.ca website header
