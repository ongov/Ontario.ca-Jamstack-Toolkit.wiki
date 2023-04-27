## Default `<head>` tags
The toolkit includes various sensible defaults for web application `<head>` tags in the following template files:
- `src/_includes/core/_head_defaults_meta_charset.njk`
- `src/_includes/core/_head_defaults_meta_viewport.njk`
- `src/_includes/core/_head_defaults_language.njk`
- `src/_includes/core/_head_defaults_favicons.njk`
- `src/_includes/core/_head_defaults_meta_social.njk `
 
If you have a specific use case to override these, you can turn off a particular template in `src/_data/app/app-globals.js` using a configuration block like this:
 
```javascript
const excludeDefaultHeadTagTemplates = {​​​
	charsetMeta: false,
	viewportMeta: false,
	language: false,
	favicons: false,
	socialMeta: false,
}​​​;
```

You should then define your own equivalents for your application's usage in `src/_includes/app/_head_custom.njk`.

## Customizing social media meta tags
All social media defaults in `src/_includes/core/_head_defaults_meta_social.njk` can be overridden at a per-page level using front matter, as below:

```html
og_title: "Custom page title"
og_description: "Custom page description"
og_type: "Custom type"
og_site_name: "Custom site name"
og_url: "Custom URL"
og_image: "Custom image"
```
 
The default social media tags currently use the [Open Graph protocol](https://ogp.me/). Consult that standard for details.
 
Two defaults specific to [Twitter](https://twitter.com/) can be overridden as well in page front matter:

```html
twitter_creator: "Custom Twitter creator"
twitter_card: "Custom Twitter card type"
```

## Adding custom <head> tags

You can insert any needed custom tags for the `<head>` element of the site layout in `src/_includes/core/_head_custom.njk`.