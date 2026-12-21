# ADR 0001 — Utiliser Rust

- Statut : Accepté
- Date : 2026-12-21

## Contexte

Le serveur donne à une IA distante l'accès en lecture et en écriture au disque d'un poste Windows, exposé sur Internet via ngrok. Un bug peut entraîner une fuite ou une destruction de données.

## Décision

Le serveur est écrit en Rust (édition 2024), avec le SDK MCP officiel `rmcp`. Le code `unsafe` est interdit (`unsafe_code = "forbid"`).

## Conséquences

Avantages :

- Sécurité mémoire garantie par le compilateur, binaire unique, sans runtime.
- Gestion d'erreurs explicite (`Result`), pas d'exception silencieuse.

Inconvénients :

- Rust ne protège PAS des erreurs de logique (validation des chemins, authentification) : elles sont couvertes par l'ADR 0002, l'ADR 0003 et les tests.
- Courbe d'apprentissage plus raide et compilation plus lente.