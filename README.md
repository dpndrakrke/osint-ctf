# 🕵️ OSINT CTF — "Internal Post"

A small **OSINT / web** capture-the-flag challenge I built.

The scenario: a company (NeoCorp Security) accidentally published a confidential internal post during system testing, then "removed" it. But removed isn't always gone — some data still lingers in caches and page source.

## The story

> *A confidential post was temporarily published during system testing. It has since been flagged for removal. Some data may still persist in external caches.*

Players land on a page that looks like the post was taken down. The job is to look closer — at the page itself and at what a careless cleanup leaves behind — to recover what was posted.

## Run it

It's a static page, so just open it in a browser:

```bash
# from the repo folder
python -m http.server 8000
# then visit http://localhost:8000
```

Or open `index.html` directly.

## Skills it practises

- Reading page source and hidden content
- Thinking about caches and leftover data
- Basic OSINT mindset: "removed" ≠ "gone"

## ⚠️ Note

This is a **learning challenge**. Everything in it (NeoCorp, the accounts, the data) is fictional and made for practice.

## License

[MIT](LICENSE)
