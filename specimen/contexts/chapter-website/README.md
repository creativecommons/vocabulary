# Chapter Website Templates

These static HTML templates are meant to be a model starting point for anyone seeking to build their own Chapter website. These files can be used to make a static `.html` website hosted on a service, or something more dynamic like a WordPress theme.

A preview of the templates can be viewed live [within the Vocabulary Docs](https://vocabulary-docs.netlify.app/specimen/contexts/chapter-website/).


## Setup

1. Download the `vocabulary` repository in full
2. Move the `/specimen/contexts/chapter-website` contents to your project's root
3. Move the `/src` folder to your project's root and rename it `vocabulary`
4. Adjust any urls to `JS`, `SVG`, or `CSS` within the `chapter-style.css`, `default-page.html`, or `home-index.html` files as needed so that they load the correct files.
5. Begin building your templates from the `default-page.html` or the `home-index.html` file as a model.
6. If you need to add any additional css changes they should be added to the bottom of the `chapter-style.css` file. **Note:** DO NOT edit the core Vocabulary files or your project may not function correctly, and may no longer be able to adequately be updated from future Vocabulary updates.

## Further Customization

Since these templates include the full [Vocabulary](https://github.com/creativecommons/vocabulary) library, any component available within Vocabulary itself should be possible to setup within your project. Please refer to the [Vocabulary docs](https://vocabulary-docs.netlify.app/) for more information about what components exist, and what contexts they are expected to load within.

## Optional components

There are several areas included which can be removed and should not require further stylistic adjustment. If your project does not requre them their associated markup can be deleted from your HTML and things should continue to load and render normally.

- `Translation Menu` within the `Global Header` of all templates
- `Primary Navigation submenus` within the `Global Header` of all templates
- `Posts` Area within the `home-index.html` template
- top `figure` element within the page `header` of the `default-page.html` template
- `Sidebar Area` within the `default-page.html` template

To understand more, please refer to the [Vocabulary docs](https://vocabulary-docs.netlify.app/).

## Updating your project

### CSS Updates

CSS changes to Vocabulary will occur within the `/src/css/vocabulary.css` and `/src/css/library-vars.css` files, you should be able to sync these with your project's local files to get any new stylistic changes or fixes that have been added to newer versions of Vocabulary

## JS Updates

JS changes to Vocabulary will occur within the `/src/js/vocabulary.js` file, you should be able to sync this with your project's local file to get any new script changes or fixes that have been added to newer versions of Vocabulary

## HTML Updates

HTML updates occur contextually within various specimens and are documented within the Vocabulary docs. Changes will need to be made manually where relevant in your project within affected areas, regions, or components.

## Asset Updates

Vocabulary also includes several core assets, mostly fonts and svgs, you should be able to sync these files with your project's local files to get any new asset changes or fixes that have been added to newer versions of Vocabulary.