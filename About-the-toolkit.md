This toolkit provides a straightforward and flexible starting point for building Jamstack applications meeting the requirements for integration with [Ontario.ca](https://ontario.ca). It focuses on providing a quick means to start building a statically-served web front end that can be enriched by back-end APIs.

## Technical foundations of the toolkit

The toolkit is designed to integrate well with more complex client-side frameworks a delivery team may want to use, such as [Angular](https://angular.io/) or [React](https://reactjs.org/). We have therefore emphasized lightweight foundations and tried to avoid too many assumptions or framework dependencies. Specifically:

- We use the [Eleventy](https://www.11ty.dev/) static site generator for handling composition and build, and the [Nunjucks](https://www.11ty.dev/docs/languages/nunjucks/) templating language for building page templates, layouts and reusable components
- We use the work of the [Ontario Design System](https://designsystem.ontario.ca/) to allow the quick construction of applications that match the [Ontario.ca](http://ontario.ca/) guidelines for look and feel, behaviour, and overall user experience
- We use plain JavaScript or the lightweight [Alpine.js](https://alpinejs.dev/) framework for any JavaScript usage

Because Eleventy is a major foundation of the toolkit, we recommend [Eleventy's documentation](https://www.11ty.dev/docs/) as a starting point for understanding its conventions, and more generally how static site generators are used to precompile user interfaces. The Ontario.ca Jamstack Application Toolkit follows Eleventy's default behaviour wherever possible.

## Who is the toolkit for?

An understanding of modern browser-side technologies (HTML, CSS and Javascript) is a starting point for working with the Jamstack toolkit. It is also helpful to have experience in JavaScript development using [Node.js](https://nodejs.org/en/) and [NPM](https://www.npmjs.com/).

## Who uses the toolkit?

The [Ontario Digital Service](https://www.ontario.ca/page/ontario-digital-service) actively uses the toolkit for our own application development for Ontario.ca. Deployed applications built with the toolkit include:

- [The 2021 Public Sector Salary Disclosure](https://www.ontario.ca/public-sector-salary-disclosure/2021/all-sectors-and-seconded-employees/)