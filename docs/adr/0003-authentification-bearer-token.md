# ADR 0003 — Authentification par Bearer token

- Statut : Accepté
- Date : 2026-12-21

## Contexte

Le client est ia.francestudent.org. Il propose trois modes : connexion OAuth, « Token ou clé d'accès » (en-tête `Authorization: Bearer <secret>`) ou aucune authentification. Le serveur est joignable publiquement via ngrok.

## Décision

- Mode retenu : **Bearer token**. Le mode « Sans authentification » est interdit.
- Le token fait au moins 32 octets aléatoires (encodés en base64url) et il est généré par la commande `mcp-fs-gate gen-token`.
- Le token n'est JAMAIS écrit dans `config.toml` (risque de commit). Il est lu depuis la variable d'environnement `MCP_FS_GATE_TOKEN`.
- La comparaison se fait en temps constant (crate `subtle`).
- Toute requête sans token valide reçoit `401` avant tout traitement MCP.
- L'en-tête `Origin` est validé (protection contre le DNS rebinding, recommandée par la spécification MCP).
- En défense en profondeur, on peut ajouter une protection côté ngrok (restriction d'IP ou traffic policy).

## Conséquences

Avantages :

- Simple et compatible avec le client.

Inconvénients :

- Token statique : il faut le changer en cas de fuite (procédure dans le README).
- OAuth 2.1 pourra être ajouté plus tard dans un nouvel ADR, si nécessaire.