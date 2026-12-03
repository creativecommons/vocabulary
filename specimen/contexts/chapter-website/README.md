# Chapter Website Templates

These static HTML templates are meant to be a model starting point for anyone seeking to build their own Chapter website. These files can be used to make a static `.html` website hosted on a service, or something more dynamic like a WordPress theme.


## Setup

1. Download the vocabulary repository
2. Move the `/specimen/contexts/chapter-website` contents to your project's root
3. Move the `/src` folder to your project's root and rename it `vocabulary`
4. Adjust any urls to `JS`, `SVG`, or `CSS` within the `chapter-style.css`, `default-page.html`, or `home-index.html` files as needed so that they load the correct files.
5. Begin building your templates from the `default-page.html` or the `home-index.html` file as a model.
6. If you need to add any additional css changes they should be added to the bottom of the `chapter-style.css` file.

## Further Customization

Since these templates include the full [Vocabulary]() library, any component available within Vocabulary itself should be possible to setup within your project. Please refer to the [Vocabulary docs]() for more information about what components exist, and what contexts they are expected to load within.

## Updating your project

### CSS Updates

CSS changes to Vocabulary will occur within the `/src/css/vocabulary.css` file, you should be able to sync this with your project's local file to get any new stylistic changes or fixes that have been added to newer versions of Vocabulary

## JS Updates

JS changes to Vocabulary will occur within the `/src/js/vocabulary.js` file, you should be able to sync this with your project's local file to get any new script changes or fixes that have been added to newer versions of Vocabulary

## HTML Updates

HTML updates occur contextually within various specimens and are documented within the Vocabulary docs. Changes will be need to be made manually where relevant within your project within affected areas, regions, or components.