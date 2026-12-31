# Contributing

Thanks for your interest in contributing!

- **Adding a new shortcut:** see [`docs/HOW-TO-CREATE-NEW-SHORTCUT.md`](docs/HOW-TO-CREATE-NEW-SHORTCUT.md).
- **Running tests:** see [`docs/TESTING.md`](docs/TESTING.md).
- **Reporting bugs:** open an issue at [GitHub Issues](https://github.com/robinsalehjan/vscode-xcode-shortcuts/issues).

## Pull request verification

Summarize the change and report what you checked, the result and any gaps.
For shortcut or shortcut documentation changes, run `npm run test:structural`.
It works without installing dependencies.

For keybinding changes, also check the following items.

- [ ] Verify the command, editor context and `mac`, `win` and `linux` mappings. Keep `key` equal to `mac`.
- [ ] Update `docs/SHORTCUTS.md` to match `package.json`.
- [ ] Add a dated `CHANGELOG.md` entry (`DD.MM.YYYY`).
- [ ] Run `npm test` when the integration dependencies and a display are available. Otherwise, explain the limitation and check the integration results in CI.

On headless Linux with Xvfb installed, run `xvfb-run -a npm run test:integration`
after installing dependencies. Both suites run on Ubuntu and macOS for PRs to
`main`. A redacted recording is optional if it helps explain the behavior.

### Markdown feedback

On PRs that change Markdown, the advisory check scans all tracked Markdown
files so it can catch incoming links to renamed pages and headings. It checks
local paths and anchors without requesting external links. Review the file
and line numbers in the check log. Findings do not block merging or publishing.
