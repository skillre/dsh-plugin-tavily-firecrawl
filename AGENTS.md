# AGENTS.md — dsh-plugin-tavily-firecrawl

## Identity

- GitHub: `skillre/dsh-plugin-tavily-firecrawl`
- npm: `@skillre/dsh-plugin-tavily-firecrawl`
- Row ID: `skillre-tavily-firecrawl`
- Generated against DSH `0.2.2-rc.5` on `2026-12-03`

## How this plugin is built

Use the **official `dsh-doc` skill and live `cordis_inspect_*` tools** for every
DSH API fact — Service signatures, Event modes, Slot names, tool registration,
theme tokens, manifest fields. This file does not restate them and neither does
the fleet.

Never take an API from another plugin, from memory, or from an older README.

## Release

Push to `main`. That is the whole workflow:

1. `release.yml` bumps the patch version and commits it back.
2. CI runs `npm run check` and packs the tarball.
3. Publication waits for **one** approval on the `npm-publish` environment.
4. The tag and GitHub release are created automatically.

Breaking changes need a human to raise the major version before pushing;
automation only moves the patch digit.

## Rules that actually matter

- No `file:` / `link:` / `workspace:` dependency specs, ever. They hide API drift
  between the plugin's own `node_modules` and the host's.
- Never test-install into the user's own DSH profile. Use a throwaway
  `DSH_HOME` and clean it up.
- Keep `package.json#files` honest: it must cover `lib/`, `cordis.patch.yml`,
  `locale/*.json` and `icon.svg`, or the package will not load after install.
- Do not edit the DSH installation or shipped presets.

## Local checks

```sh
npm install
npm run check      # typecheck + test + pack:check
```

## Plugin-specific rules

- Raw Git is a supported source **here** because the repository commits its built artifacts (`lib/`, including the browser half), so a git-hosted install executes no build scripts; `npm run artifacts:check` proves that committed build matches the source. A `prepare` build is *not* an escape hatch on pnpm: its presence forces the `allowBuilds` gate. A `file:` dependency in a manifest is not a user-entered local installation address.
