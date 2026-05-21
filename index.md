# Project Index

## Directories

- **[docs/](./docs/)** - User-facing documentation source files
- **[custom-modules/](./custom-modules/)** - Local custom BMAD modules and module creation notes
- **[evals/](./evals/)** - Evaluation assets for BMM skills
- **[src/](./src/)** - BMad skills, modules, and scripts
- **[test/](./test/)** - Tooling and validation test suites
- **[tools/](./tools/)** - Installer, validators, and maintenance scripts
- **[website/](./website/)** - Astro documentation website implementation

## Source Areas

- **[src/core-skills/](./src/core-skills/)** - Core BMad utility skills
- **[src/bmm-skills/](./src/bmm-skills/)** - BMad Method workflow skills
- **[src/scripts/](./src/scripts/)** - Python configuration helpers

## Tooling Areas

- **[tools/installer/](./tools/installer/)** - BMad CLI installer implementation
- **[tools/docs/](./tools/docs/)** - Documentation maintenance guidance
- **[tools/validate-skills.js](./tools/validate-skills.js)** - Skill structure and quality validator
- **[tools/validate-file-refs.js](./tools/validate-file-refs.js)** - Strict file reference validator
- **[tools/validate-doc-links.js](./tools/validate-doc-links.js)** - Documentation link validator
- **[tools/build-docs.mjs](./tools/build-docs.mjs)** - Documentation build entry point

## Key Files

- **[README.md](./README.md)** - Project overview and quick start
- **[CONTRIBUTING.md](./CONTRIBUTING.md)** - Contribution guidelines
- **[CHANGELOG.md](./CHANGELOG.md)** - Release history
- **[AGENTS.md](./AGENTS.md)** - Repository agent instructions
- **[package.json](./package.json)** - npm scripts and dependencies
- **[bmad-modules.yaml](./bmad-modules.yaml)** - Official module registry
- **[LICENSE](./LICENSE)** - MIT license text
- **[SECURITY.md](./SECURITY.md)** - Security policy
- **[TRADEMARK.md](./TRADEMARK.md)** - Trademark policy

## Common Commands

- `npm ci` - Install exact dependencies
- `npm run quality` - Run full quality gate
- `npm run validate:skills` - Validate skill definitions
- `npm run validate:refs` - Validate file references
- `npm run docs:build` - Build documentation website

## Excluded

- **[node_modules/](./node_modules/)** - Generated dependency install output
