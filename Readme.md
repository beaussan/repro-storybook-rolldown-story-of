Reproduction for the following bugs:

- Storybook side https://github.com/storybookjs/storybook/issues/31879
- That is caused by https://github.com/rolldown/rolldown/issues/206


Reproduction steps:
- Have a mdx story that use `<Canvas>` linked to a story
- Build storybook, and serve the output
- The result is a failure to render the story


To use the repo:
- `pnpm install`
- `pnpm repro` -> will clean caches, build storybook, and serve it


Current overrides:

```
"resolutions": {
  "rolldown": "https://pkg.pr.new/rolldown@6335",
  "vite": "npm:rolldown-vite@7.1.12"
}
```

With regular vite 7, it works.