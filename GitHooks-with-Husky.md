### ⚙️ Configuration

For setting a project with **Husky** tool, you need to consider the next dev-dependencies:

- `@commitlint/{cli,config-conventional}`. Commit linter dependency
- `husky`. Husky dependency

Then, you launch **Husky** installer with `npx husky` and you select you linter to hook:

- With [Devmoji](https://github.com/folke/devmoji) type `npx husky add .husky/prepare-commit-msg 'npx devmoji -e --lint'`
- With [CommitLint](https://commitlint.js.org/#/) type `npx husky add .husky/prepare-commit-msg 'npx --no-install commitlint --edit \"$1\"'`