Um die Entwickler bei der Einhaltung der Contributing Guidelines direkt bei der Entwicklung zu unterstützen, wurden mehrere Git-Hooks in Kombination mit Branch-Rulesets eingesetzt:

- **post-checkout**: Beim Anlegen eines Branches mit einer fehlerhaften Bezeichnung, zeigt dieser Git-Hook in der Entwicklungsumgebung eine Fehlermeldung an. Jedoch kann dadurch nicht direkt das Anlegen des Branches verhindert werden, weshalb zusätzlich für jedes Repository ein Branch-Ruleset angelegt wurde, welches das Hochladen jedes Branches mit einer falschen Bezeichnung verhindert.
- **commit-msg**: Dieser Git-Hook prüft die Commit-Nachricht bei jedem Commit auf die Einhaltung der Conventional Commits Spezifikation und verhindert den Commit bei Verstößen
- **pre-commit**: Durch diesen Git-Hook wird sichergestellt, dass der Quellcode einer einheitlichen Formatierung unterliegt.

Git-Hooks müssen zunächst vom Entwickler in dessen Entwicklungsumgebung aktiviert werden. Sie werden zentral im Repository woped-git-hooks verwaltet und über Submodules in den einzelnen WoPeD-Repositories eingebunden. Bei der technischen Umsetzung musste zwischen WoPeD-Repositories, die Java, Python und TypeScript im Einsatz haben, unterschieden werden. Demnach wurden für jede Projektart verschiedene Tools eingesetzt:

|                           | Python           | Java                 | Angular (TypeScript) |
|---------------------------|------------------|----------------------|----------------|
| Verwaltung der Git-Hooks  | [pre-commit](https://pre-commit.com/) | [pre-commit](https://pre-commit.com/) | [husky](https://github.com/typicode/husky) |
| post-checkout             | eigenes Skript                        | eigenes Skript       | eigenes Skript |
| commit-msg                | [gitlint](https://github.com/jorisroovers/gitlint) | [gitlint](https://github.com/jorisroovers/gitlint) | [commitlint](https://github.com/conventional-changelog/commitlint) |
| pre-commit                | [ruff](https://github.com/astral-sh/ruff) | [google-java-format](https://github.com/google/google-java-format) | [prettier](https://github.com/prettier/prettier) |