*For maintainers.* Asomiya ships from one repository to several places. Only the repository owner can create release tags.

| What | Where | Triggered by |
| --- | --- | --- |
| Website | asomiya.codes (GitHub Pages) | every push to `main` (workflow *Playground*) |
| Language + CLI | npm `asomiya` | `npm publish` by the owner (2FA) |
| GitHub Release | Releases | tag `vX.Y.Z` |
| VS Code extension | GitHub Release `.vsix`, Open VSX, VS Marketplace | tag `vscode-vX.Y.Z` (Open VSX needs approval of the `marketplaces` environment; the Marketplace upload is by hand) |
| MCP server | npm `asomiya-mcp`, MCP Registry, `.mcpb` release | `cd mcp && npm publish`, then tag `mcp-vX.Y.Z` |
| Archive / DOI | Zenodo | *New version* with a source zip |

## Language release checklist

1. Bump the version in `package.json` / lockfile and `src/language/config.ts`; move CHANGELOG items from *Unreleased* to the new version.
2. If the extension changed: bump `editors/vscode/package.json` and its CHANGELOG.
3. `npm run check`, then commit and push to `main`.
4. Tag `vX.Y.Z` (and `vscode-vA.B.C` if needed) and push the tags.
5. Create the GitHub Release for `vX.Y.Z`.
6. `npm publish` (needs the owner's 2FA).
7. Approve the `marketplaces` environment for Open VSX; upload the `.vsix` to the VS Marketplace.
8. Zenodo: *New version* with a `git archive` zip of the tag.

## Rules

- **Never delete or re-push a release tag**: GitHub turns the release into a draft. Make a new patch version instead.
- The extension's release is not marked *Latest*; the language release is.
- Details: [`editors/vscode/PUBLISHING.md`](https://github.com/d43ash1sh/asomiya/blob/main/editors/vscode/PUBLISHING.md) · [`mcp/PUBLISHING.md`](https://github.com/d43ash1sh/asomiya/blob/main/mcp/PUBLISHING.md)
