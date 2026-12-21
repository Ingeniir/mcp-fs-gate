mcp-fs-gate — Étape 1 : fondations du dépôt

Arborescence visée à la fin de cette étape :

```text
mcp-fs-gate/
├── .github/
│   ├── workflows/
│   │   └── ci.yml
│   └── dependabot.yml
├── docs/
│   └── adr/
│       ├── 0001-langage-rust.md
│       ├── 0002-acces-fichiers-cap-std.md
│       └── 0003-authentification-bearer-token.md
├── src/
│   └── main.rs
├── .gitignore
├── Cargo.toml
├── CHANGELOG.md
├── config.example.toml
├── deny.toml
├── GLOSSARY.md
└── README.md
```