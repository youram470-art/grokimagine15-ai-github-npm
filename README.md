# @youram470-art/grokimagine15-ai

GitHub Packages npm package for [grokimagine15.ai](https://grokimagine15.ai).

This package exposes lightweight metadata for Grok Imagine 1.5: homepage, package name, source repository, and site focus. It is intended for automation scripts and future SDK-style helpers.

## Install

Configure GitHub Packages for the scope, then install:

```bash
npm install @youram470-art/grokimagine15-ai --registry=https://npm.pkg.github.com
```

## Usage

```js
const { getSiteInfo, metadata } = require('@youram470-art/grokimagine15-ai');
console.log(metadata.homepage);
console.log(getSiteInfo());
```

## Links

- Website: https://grokimagine15.ai
- Source: https://github.com/youram470-art/grokimagine15-ai-github-npm

## License

MIT
