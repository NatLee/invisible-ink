<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.png">
    <img src="docs/images/hero-light.png" alt="Invisible Ink: you type 'secret' and copy 'secret'. They look identical, but the copy has a zero width space (U+200B) between every letter, so a machine reads 11 characters instead of 6 and the two strings are not equal.">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/invisible-ink/actions/workflows/ci.yml"><img src="https://github.com/NatLee/invisible-ink/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://natlee.github.io/invisible-ink/"><img src="https://img.shields.io/badge/demo-GitHub%20Pages-8250df" alt="Live demo on GitHub Pages"></a>
  <img src="https://img.shields.io/badge/Next.js-16-black" alt="Next.js 16">
  <img src="https://img.shields.io/badge/React-19-149eca" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-5-3178c6" alt="TypeScript 5">
</p>

Invisible Ink (隱形字元注入器) rewrites a piece of text so that it still **looks the same to people but
is a different string to machines**. It can slip zero-width characters between the letters, swap Latin
letters for Cyrillic or Greek lookalikes, or shuffle the words around. Use it to see how your own search,
filters, forms or scrapers cope with hidden characters, to teach how Unicode tricks work, or to make naive
copy-and-paste bots stumble.

**Try it at [natlee.github.io/invisible-ink](https://natlee.github.io/invisible-ink/).** It is a static
page: everything runs in your browser and nothing you type is sent anywhere.

## The three tools

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/tools-dark.png">
  <img src="docs/images/tools-light.png" alt="Zero-width: 'ink' becomes i, U+200B, n, U+200B, k, so 3 characters become 5. Homoglyph: 'coffee' becomes Cyrillic с and о, Latin ff, Cyrillic е and е, same length but different letters. Shuffle: 'one two three' becomes 'three one two', spaces stay in place.">
</picture>

- **Zero-width** (零寬注入) slips characters that take up no space between the letters.
- **Homoglyph** (同形字替換) swaps Latin letters for Cyrillic or Greek lookalikes.
- **Shuffle** (片段打亂) reorders words, sentences or fixed blocks.

A Debug view shows what is hidden, and [undoing it](docs/tools.md#undoing-it) takes one line of JavaScript.

## Use it kindly

It hides text from simple checks, not from people, and it can hurt accessibility: screen readers may spell
out text with lookalike letters. Please use it on your own text and systems. Don't use it to impersonate
people, build lookalike links, or sneak content past spam filters and moderation you are supposed to follow.
[All the limitations](docs/tools.md#limitations-and-fair-use) are in the docs.

## Run it yourself

The [live page](https://natlee.github.io/invisible-ink/) needs no install. To run it from source:

```bash
git clone https://github.com/NatLee/invisible-ink.git
cd invisible-ink
npm ci
npm run dev        # http://localhost:3000/invisible-ink/
```

You need [Node.js](https://nodejs.org/) 22.

## Documentation

| Page | What's in it |
|---|---|
| [The tools](docs/tools.md) | Every mode and option, undoing it, limitations and fair use |
| [Development](docs/development.md) | Running, testing and deploying it |

## License

[MIT](LICENSE) © 2026 Nat Lee
