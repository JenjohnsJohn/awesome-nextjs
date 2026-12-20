# awesome-nextjs

Curated Next.js packages, selection notes and a practical evaluation exercise.

**Developer preview · MIT**

## Selection guide

| Dependency | Use case | Installation starting point |
|---|---|---|
| [next-intl](https://www.npmjs.com/package/next-intl) | Localize routes and messages | `npm install next-intl` |
| [next-auth](https://www.npmjs.com/package/next-auth) | Integrate identity providers | `npm install next-auth` |
| [@next/mdx](https://www.npmjs.com/package/@next/mdx) | Compile documentation pages | `npm install @next/mdx` |
| [next-themes](https://www.npmjs.com/package/next-themes) | Persist color mode | `npm install next-themes` |
| [zod](https://www.npmjs.com/package/zod) | Check server input | `npm install zod` |
| [@playwright/test](https://www.npmjs.com/package/@playwright/test) | Exercise deployed routes | `npm install @playwright/test` |

## Evaluation exercise

Render a translated page with JavaScript disabled. Check locale selection before hydration and ensure a second locale has separate cached content.

The [machine-readable list](packages.json) is a shortlist. Check the upstream release, license, platform support and setup steps before adopting. Replace version markers with a compatible release. The offline check validates structure only.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
