# About the toolkit

The [Ontario.ca Jamstack Toolkit](https://github.com/ongov/Ontario.ca-Jamstack-Application-Toolkit) is a free and open source, pre-configured static site generator that enables OPS teams to build web applications for Ontario.ca.

The toolkit provides a quick way to start building a statically-served web frontend that can be enriched by backend APIs.

## Technical foundations of the toolkit

The toolkit is lightweight and avoids making too many assumptions about the frontend libraries or frameworks you might want to use. Specifically, it uses:

- the [Eleventy](https://www.11ty.dev/) static site generator for handling composition and build
- the [Nunjucks](https://www.11ty.dev/docs/languages/nunjucks/) templating language for building page templates, layouts and reusable components
- the [Ontario Design System](https://designsystem.ontario.ca/) to enable building applications that match the Ontario.ca guidelines for look and feel, behaviour, and overall user experience

plain JavaScript or the lightweight [Alpine.js](https://alpinejs.dev/) framework for any JavaScript usage

Eleventy is a major foundation of the toolkit. We recommend [Eleventy's documentation](https://www.11ty.dev/docs/) as a starting point for learning about how it (and static site generators in general)  precompiles user interfaces.

The Ontario.ca Jamstack Toolkit follows Eleventy's default behaviour wherever possible. It can also integrate with more complex client-side frameworks and libraries like [Angular](https://angular.io/) or [React](https://reactjs.org/).

## Who can use the toolkit?

Any developer with an understanding of modern browser-side technologies (HTML, CSS and JavaScript) can learn to use the Jamstack toolkit. It is also helpful to have experience using [Node.js](https://nodejs.org/en/) and [npm](https://www.npmjs.com/).

## Who uses the toolkit?

The [Ontario Digital Service](https://www.ontario.ca/page/ontario-digital-service) (ODS) uses the toolkit for developing Ontario.ca applications, including:
- [Public Sector Salary Disclosure](https://www.ontario.ca/public-sector-salary-disclosure/2021/all-sectors-and-seconded-employees/)
- [COVID-19 booster dose eligibility checker](https://www.ontario.ca/vaccine-eligibility/)
- [Check medication coverage](https://www.ontario.ca/check-medication-coverage/)
- [Motor fuel prices](https://www.ontario.ca/motor-fuel-prices/)

The ODS also supports other delivery teams in the Ontario government in using the toolkit for developing Ontario.ca applications, including:
- [Calendar of international trade program and events](https://www.ontario.ca/international-trade-events-calendar/)