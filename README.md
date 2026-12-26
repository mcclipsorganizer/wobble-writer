# Wobble writer

A quiet writing app with liquid glass toolbars and bouncy buttons.

**Open it: https://mcclipsorganizer.github.io/wobble-writer/**

- Headings, lists, checklists, quotes, tables, links, colors and highlights
- Every Google Fonts family, with search
- Drawn backgrounds, any color, or your own picture
- Several documents, saved automatically in your browser
- Folders and pins for your documents
- Version history, kept on your device as you write
- A word count that fills with liquid, with an optional goal
- A slider for how bendy the glass is
- Find and replace, word count, and export to a web page, Markdown or plain text

Your documents stay in the browser you write them in. Fonts come from Google
Fonts, and one small library (DOMPurify) comes from jsDelivr, so the page needs
the internet to load.

There is no build step. Serve this folder with any web server to run it locally:

```sh
python3 -m http.server 8791
```

## Releasing an update

Raise the number in `<meta name="wobble-version">` in `index.html` with every
change you push. Open copies look for a higher number every hour, on coming back
to the page and on reconnecting, then show an Update button. If `fonts.js`
changes, raise its `?v=` too.

This was made with AI.
