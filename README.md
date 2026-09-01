# Category copy for the storefront

The long-form SEO copy that goes at the top and bottom of the category pages. One file per
category: paste the file's contents into the store admin and the theme styles it.

## How to publish a file

1. Open the category (or web page) in the BigCommerce admin.
2. Paste the **entire file** into a Page Builder **HTML** widget in the region you want it in.
3. Save and view the page. The copy picks up the theme's fonts, colours, spacing, and the FAQ
   turns into an accordion on its own.

> Pasting into the category **description** field instead of an HTML widget works too, but that
> field runs a rich-text editor that can strip tags it does not recognise (`<details>`,
> `<summary>`, `<section>`). If the FAQ comes out as plain stacked text, that is what happened:
> use an HTML widget instead.

## The rules for editing these files

**Never add a `<style>` block, a `<script>` block, or a `style="..."` attribute.** All of the
styling and the accordion behaviour live in the theme, so every page stays consistent and a
design change is made once instead of thirty times. Markup pasted with its own CSS will
eventually disagree with the site.

Use only the classes below. They are a contract with the theme: a class that is not on this
list has no styling behind it, and renaming one silently unstyles every page already published
with it.

### Body copy

```html
<section class="rich-content">
  <p class="rich-content__lead">Opening paragraph, one per page.</p>

  <section class="rich-content__section">
    <h2 class="rich-content__heading">Section heading</h2>
    <p>Body paragraph.</p>
    <ul class="rich-content__list">
      <li>Bullet</li>
    </ul>
  </section>
</section>
```

### FAQ

```html
<section class="faq-accordion">
  <h2 class="faq-accordion__title">Frequently Asked Questions</h2>

  <details class="faq-accordion__item">
    <summary class="faq-accordion__question">
      <h3 class="faq-accordion__question-text">The question?</h3>
    </summary>
    <div class="faq-accordion__panel">
      <div class="faq-accordion__answer">
        <p>The answer.</p>
      </div>
    </div>
  </details>
</section>
```

Add or remove `<details class="faq-accordion__item">` blocks to change the number of questions.
Nothing else needs to change: the theme finds them.

### Headings

The page already prints the category name as its `<h1>`, so these files start at `<h2>` and the
FAQ questions are `<h3>`. Never use an `<h1>` here, and never skip a level: two `<h1>`s on a page
and a jump from `<h2>` to `<h4>` are both SEO defects.

### Links

Plain `<a href="https://orez.ae/...">link text</a>`. The theme colours them in the brand gold
and underlines them. Do not wrap link text in `<em>` or `<strong>` for emphasis, and keep the
space before a link outside the tag, not inside it.

## Where the theme side lives

In the `orez-uae` theme repo:

- `assets/scss/custom/codinative/_rich-content.scss` - body copy styling
- `assets/scss/custom/codinative/_faq-accordion.scss` - FAQ styling
- `assets/js/theme/custom/codinative/faq-accordion.js` - the accordion open/close animation

The FAQ works without JavaScript: `<details>` and `<summary>` are native browser elements that
open, close, and respond to the keyboard on their own. The theme script only adds the smooth
slide.
