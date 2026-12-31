# Running tests

Use Node.js 24.5 or later for the integration tests. CI uses Node.js 24.

```bash
npm ci                   # Reproduce the locked install used for PR and main integration tests
npm test                  # Run all tests
npm run test:structural   # Validate keybinding structure and SHORTCUTS.md sync (node:test, works without npm install)
npm run test:integration  # Load extension in VS Code and verify commands (@vscode/test-electron + mocha)
```

**Structural tests** validate that every keybinding has required fields, platform keys, no duplicates, correct cross-platform key convention (`cmd`→`ctrl`, `ctrl`→`win`/`super`), and that the `docs/SHORTCUTS.md` table stays in sync with `package.json`.

**Integration tests** launch VS Code with the extension loaded and verify that all contributed keybindings match their expected key/command/when mappings, all referenced commands exist, and safe commands execute without errors.

Both suites run on Ubuntu and macOS for PRs and pushes to `main`. Only the integration job installs dependencies. These runs use the shared Node setup with `npm ci`. Tag builds still use `npm install` and require both suites to pass before publishing.
