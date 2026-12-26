<div align="center">

# Royal Access

**A free WordPress accessibility plugin: a toolbar for visitors and an audit of your posts and pages.**

[WordPress.org](https://wordpress.org/plugins/royal-access/) · [Website](https://royalplugins.com/royal-access/) · [Docs](https://royalplugins.com/support/royal-access/)

</div>

---

Small text, low contrast and images without descriptions make a site hard to use for many visitors, and the problems are easy to miss when you can read the page yourself. Royal Access gives visitors controls to adjust how your site looks, and shows you which posts and pages need fixing.

## Contents

- [At a glance](#at-a-glance)
- [Let visitors adjust the page](#let-visitors-adjust-the-page)
- [Make the toolbar fit your site](#make-the-toolbar-fit-your-site)
- [Fix common theme problems](#fix-common-theme-problems)
- [Find accessibility problems in your content](#find-accessibility-problems-in-your-content)
- [Check your colors before you publish](#check-your-colors-before-you-publish)
- [Publish an accessibility statement](#publish-an-accessibility-statement)
- [Works with](#works-with)
- [For developers](#for-developers)
- [Getting started](#getting-started)
- [Privacy and data](#privacy-and-data)
- [Questions](#questions)
- [Get Royal Access](#get-royal-access)
- [About this repository](#about-this-repository)

## At a glance

| Area | What you get |
|---|---|
| Visitor toolbar | 14 controls for text, color, focus and motion |
| Theme fixes | Skip link, focus outlines, pinch-to-zoom and clearer "Read more" links |
| Content audit | Checks across your published posts and pages, with advice on each |
| Contrast checker | AA and AAA results for any two colors |
| Statement generator | A draft accessibility statement to review and publish |
| Dashboard | A checklist of what is set up and what is left |

## Let visitors adjust the page

People read in different ways, and one design can't suit everyone. A floating button opens a panel where visitors change the page for themselves.

| Control | What it does |
|---|---|
| Font Size | Scales text from 80% to 175% |
| High Contrast | White text and yellow links on black |
| Dark Mode | Light text on a dark background |
| Dyslexia Font | Switches text to OpenDyslexic |
| Line Height | Adds space between lines |
| Letter Spacing | Adds space between letters |
| Word Spacing | Adds space between words |
| Highlight Links | Makes every link stand out |
| Big Cursor | Enlarges the mouse pointer |
| Stop Animations | Stops CSS animations and transitions |
| Hide Images | Dims images to cut distraction |
| Monochrome | Removes color from the page |
| Reading Guide | A bar that follows the mouse or finger |
| Highlight Focus | Marks the item selected by keyboard |

**Reset All** returns the page to normal. Choices are remembered on the visitor's next page and next visit.

## Make the toolbar fit your site

A toolbar shouldn't cover your chat button or clash with your design.

- **Controls:** switch any of the 14 on or off. All are on by default.
- **Position:** left or right side of the screen. The default is right.
- **Button size:** small, medium or large.
- **Colors:** set the background, text and accent colors.
- **Who sees it:** hide it on mobile, or for logged-in administrators.
- **Statement link:** add a link to your accessibility statement inside the panel.

### Works from the keyboard

Opening the panel moves focus into it, the Tab key stays inside, and Escape closes it.

## Fix common theme problems

Many themes leave out small things that keyboard and screen reader users depend on. Royal Access adds four fixes, each with its own switch. All are on by default.

| Fix | What changes |
|---|---|
| Skip link | Keyboard users can jump past the menu to the main content. This is for classic themes, as block themes already have one |
| Focus outlines | The selected link, button or field gets a visible outline |
| Pinch-to-zoom | Visitors can zoom on phones where the theme blocks it |
| "Read more" links | Screen readers hear the post title along with "Read more" |

## Find accessibility problems in your content

Even with a good theme, problems creep in as people add posts. The audit checks each published post and page with its blocks, patterns and shortcodes rendered, so it sees what visitors see.

| Area | What it looks for |
|---|---|
| Images | Missing alt text |
| Images | Empty alt text on images not marked as decorative |
| Featured images | No alt text in the Media Library |
| Headings | More than one H1 |
| Headings | Skipped levels, such as H2 straight to H4 |
| Links | No text for a screen reader to announce |
| Links | Vague text, such as "click here" or "learn more" |
| Links | A raw web address used as the link text |
| Page language | Missing, or different from your WordPress language |

Each problem comes with a "How to fix" note and a link to the post. Large sites are checked in batches of 100, so the audit doesn't have to finish in one request.

## Check your colors before you publish

Pale gray text can look fine to a designer and be unreadable to a visitor. Enter a text color and a background color to see the contrast ratio, and whether it passes AA and AAA for normal and large text.

## Publish an accessibility statement

Some organizations are expected to publish a statement, and a blank page is a hard place to start. Enter your site name and contact email, choose a standard and copy the draft.

- **Standards:** WCAG 2.2 AA, WCAG 2.1 AA or the European Accessibility Act.
- **What it covers:** your commitment, the standard you aim for, the tools switched on, how to send feedback and the date.
- **Linking:** pick your statement page in Settings and the toolbar links to it.

The draft is a template. Review it and edit it so that it describes your site truthfully.

## Works with

| Category | Supported |
|---|---|
| Themes | Block themes and classic themes |
| Caching | Page caching, as visitor choices are applied in the browser |
| Content | Blocks, patterns and shortcodes in posts and pages |
| Devices | Mouse, touch and keyboard |

## For developers

| Filter | Use it to |
|---|---|
| `raccess_audit_post_types` | Add custom post types to the audit, which covers posts and pages by default |
| `raccess_audit_max_rows` | Change how many results are listed per check. The default is 200 |

To audit a custom post type as well:

```php
add_filter( 'raccess_audit_post_types', function ( $types ) {
    $types[] = 'portfolio';
    return $types;
} );
```

## Getting started

1. In WordPress, go to **Plugins > Add New**, search for Royal Access, then install and activate it. The toolbar appears straight away.
2. Open **Royal Access > Settings** to choose the controls, position and colors.
3. Run **Royal Access > Accessibility Audit** and work through the results.
4. Create your statement, publish it as a page and select that page in Settings.
5. Go back to **Royal Access > Dashboard** to see what is left on the checklist.

## Privacy and data

- Visitor choices are saved in their own browser and never sent to your server.
- The toolbar sets no cookies.
- The dyslexia font is part of the plugin. It loads from your own site, and only when a visitor turns it on.
- No outside service is contacted. The audit makes one request, to your own front page, to check its language.
- Uninstalling removes the plugin's settings and audit results. On a multisite network, that covers every site.

## Questions

**Will this make my site WCAG or ADA compliant?**
No. No plugin can promise that. Royal Access helps with common issues, but compliance needs a manual review by a qualified person.

**Does the audit change my content?**
No. It only reports what it finds, and you decide what to edit.

**Will it slow my site down?**
The toolbar's styles and script come to about 8 KB when compressed.

**Can I use the audit without the toolbar?**
Yes. Turn the toolbar off in Settings and the audit and theme fixes still work.

**Can it write alt text for me?**
No. It shows you which images need alt text, and you write the description.

**Does the audit catch everything?**
No. It covers the checks listed above. Things like video captions, form labels and reading order need a person to test them.

## Get Royal Access

Royal Access is free, with no account and no paid tier. **[Download it from WordPress.org](https://wordpress.org/plugins/royal-access/)**

**Requirements:** WordPress 5.8 or later, PHP 7.4 or later.

## About this repository

This repository holds Royal Access source code under the GPLv2 or later license. For the current release, install from [WordPress.org](https://wordpress.org/plugins/royal-access/).

---

More from Royal Plugins: [Royal MCP](https://github.com/royalplugins/royal-mcp) · [SiteVault](https://github.com/royalplugins/sitevault-lite) · [Royal Links](https://github.com/royalplugins/royal-links) · [Royal SMTP](https://github.com/royalplugins/royal-smtp) · [All plugins](https://royalplugins.com/plugins/)
