External ref: [hyperscript.org](https://hyperscript.org)

### Loading image src from pageData

pageData is a window var loaded from the Page struct as json. The following will
set the image src on load:

```html
<div _="on load set #featuredImage.src to window.pageData.featured_image">
  <img id="featuredImage" alt="Featured Image">
</div>
``` 