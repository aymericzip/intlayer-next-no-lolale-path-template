# Next.js 16 (no locale in the path) + Intlayer template

A Next.js 16 app in 3 languages where the language is a search parameter (`/?locale=fr`), so your routes need no `[locale]` folder.

[Setup guide](https://intlayer.org/doc/environment/nextjs) · [Intlayer on GitHub](https://github.com/aymericzip/intlayer)

## Get started

```sh
git clone https://github.com/aymericzip/intlayer-next-no-lolale-path-template.git my-app
cd my-app
npm install
npm run dev
```

Open <http://localhost:3000>.

## Make it yours

| To                       | Do this                                                                              |
| ------------------------ | ------------------------------------------------------------------------------------ |
| Change a text            | Edit [`app/page.content.ts`](./app/page.content.ts), or any other `*.content` file   |
| Add or remove a language | Edit `locales` in [`intlayer.config.ts`](./intlayer.config.ts)                       |
| Translate missing texts  | `npx intlayer fill` ([AI provider setup](https://intlayer.org/doc/concept/cli/fill)) |
| Edit texts in the page   | `npm run start:editor`, then open <http://localhost:8000>                            |

## Why Intlayer

- Each component keeps its texts in a file beside it, and TypeScript flags a missing or misspelled key.
- Missing translations are filled by the AI provider you choose, with your own key.
- Teammates can edit texts directly in the page with the free visual editor.

[Read more about Intlayer](https://intlayer.org/doc/why)

## Going further

- [Step-by-step guide](https://intlayer.org/doc/environment/nextjs)
- [Everything a content file can do](https://intlayer.org/doc/concept/content)
- [Configuration options](https://intlayer.org/doc/concept/configuration)
- [Discord](https://discord.gg/7uxamYVeCk) for questions, [GitHub issues](https://github.com/aymericzip/intlayer/issues) for bugs
