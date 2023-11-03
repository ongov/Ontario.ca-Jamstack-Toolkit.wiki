You can set your application to use one of these header styles:

- the [Ontario.ca header](https://designsystem.ontario.ca/components/detail/ontario-header.html) (mandatory for all applications and sites that are deployed to Ontario.ca)
- the [application header](https://designsystem.ontario.ca/components/detail/application-header.html) (for applications and sites outside of the main Ontario.ca website)
- the [ServiceOntario header](https://designsystem.ontario.ca/components/detail/service-ontario-header.html) (for ServiceOntario applications and sites)

The default configuration for new applications built with the Jamstack toolkit is to use the Ontario.ca header.

## Setting the application or ServiceOntario headers

If you want to use the application header or ServiceOntario header for your Jamstack site, you must first configure the `useApplicationHeader` property in `app-globals.js` to be true, then set the `applicationHeaderType` value to either `default` or `serviceOntario`.

```javascript
// src/_data/app/app-globals.js

module.exports = () => {
  ...

  const useApplicationHeader = true;
  const applicationHeaderType = 'default';

  ...
  
  return {
    ...
    useApplicationHeader,
    applicationHeaderType,
    ...
  };
}
```

If you have modified `app-globals.js` or are upgrading from a pre-2.3.0 version of the toolkit, make sure that both `useApplicationHeader` and `applicationHeaderType` are returned by `app-globals.js`.

### Using multiple headers in your application

If you need a page on your site to have a different header from the one that's set in `app-globals.js`, you can specify the header you want that page to use in its front matter.

```
---
...
useApplicationHeader: true (set to use the default application header)
useServiceOntarioApplicationHeader: true (set along with useApplicationHeader to use the ServiceOntario header)
---
```

## Configuring the application header

Both the generic and ServiceOntario application headers present both the application's name and a set of links to the user. These can be configured using the using the `applicationHeaderkey` in `app-locale-strings.json`.

```javascript
// src/_data/app/app-locale-strings.json

{
  "header": {
    ...
    "applicationHeader": {
      "applicationName": {
        "en": "Application name",
        "fr": "Nom de l'application"
      },
      "applicationUrl": {
        "en": "/example-pages/jamstack-toolkit-app-header",
        "fr": "/pages-dexemple/boite-a-outils-jamstack-app-header"
      }
    },
    "navMenu": {
      "link1": {
        "url": {
          "en": "https://ontario.ca/page/arts-and-culture",
          "fr": "https://ontario.ca/fr/page/affaires-et-economie"
        },
        "text": {
          "en": "Arts and culture",
          "fr": "Affaires et économie"
        }
      },
      "link2": {
        "url": {
          "en": "https://ontario.ca/page/business-and-economy",
          "fr": "https://ontario.ca/fr/page/arts-et-culture"
        },
        "text": {
          "en": "Business and economy",
          "fr": "Arts et culture"
        }
      }
    }
  }
}
```

The core locale file at `/src/_data/core/core-locale-strings.json` contains a default set of localized title and links that can be copied to the app locale file and replaced. Do not modify the application subheader localization directly in the core file.