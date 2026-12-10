# Divergent docs

The source of [docs.usedivergent.com](https://docs.usedivergent.com), built with [Mintlify](https://mintlify.com).

## Edit

Pages are MDX files. `docs.json` holds the navigation and the theme. Open a pull request; the docs checks (`mint validate` and `mint broken-links`) run on it.

Two pages are generated from the Divergent app on each release and pushed here. Do not edit them by hand:

- `tools-reference.mdx`: the MCP server's tools.
- `plan-limits.mdx`: the plan limits.

## Preview

```bash
npm i -g mint
mint dev
```
