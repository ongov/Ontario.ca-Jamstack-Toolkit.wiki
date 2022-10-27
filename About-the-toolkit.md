This toolkit provides a straightforward and flexible starting point for building Jamstack applications meeting the requirements for integration with [Ontario.ca](https://ontario.ca). It focuses on providing a quick means to start building a statically-served web front end that can be enriched by back-end APIs.

## Who uses the toolkit?

The [Ontario Digital Service](https://www.ontario.ca/page/ontario-digital-service) actively uses the toolkit for our own application development for Ontario.ca. Deployed applications built with the toolkit include:

- [The 2021 Public Sector Salary Disclosure](https://www.ontario.ca/public-sector-salary-disclosure/2021/all-sectors-and-seconded-employees/)

## Technical foundations of the toolkit

The toolkit is designed to integrate well with more complex client-side frameworks a delivery team may want to use, such as [Angular](https://angular.io/) or [React](https://reactjs.org/). We have therefore emphasized lightweight foundations and tried to avoid too many assumptions or framework dependencies. Specifically:

- We use the [Eleventy](https://www.11ty.dev/) static site generator for handling composition and build, and the [Nunjucks](https://www.11ty.dev/docs/languages/nunjucks/) templating language for building page templates, layouts and reusable components
- We use the work of the [Ontario Design System](https://designsystem.ontario.ca/) to allow the quick construction of applications that match the [Ontario.ca](http://ontario.ca/) guidelines for look and feel, behaviour, and overall user experience
- We use plain JavaScript or the lightweight [Alpine.js](https://alpinejs.dev/) framework for any JavaScript usage