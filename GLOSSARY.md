# Glossaire — mcp-fs-gate

Ces termes sont utilisés tels quels dans le code, les commits et la documentation.

| Terme | Définition | Dans le code |
|---|---|---|
| **Racine autorisée** | Dossier du disque déclaré dans la config, auquel l'IA peut accéder. Chacune porte un nom court. | `Root` |
| **Nom de racine** | Identifiant d'une Racine (ex. `projets`). L'IA désigne un fichier par `nom_racine/chemin/relatif`. | `RootName` |
| **Chemin virtuel** | Chemin vu par l'IA : `projets/src/main.rs`. Jamais un chemin Windows absolu. | `VirtualPath` |
| **Bac à sable** | Module qui transforme un Chemin virtuel en accès sûr à l'intérieur d'une Racine. C'est la seule porte vers le disque. | `Sandbox` |
| **Motif interdit** | Motif (glob) de fichiers refusés même dans une Racine (`.env`, `*.pem`, `.git/**`). Comparaison insensible à la casse. | `DenyPattern` |
| **Outil** | Opération MCP exposée à l'IA (`list_dir`, `read_file`, `write_file`, `create_dir`, `delete`). | `Tool` |
| **Mode lecture seule** | Mode, réglable par Racine, où seuls les Outils de lecture sont acceptés. | `read_only` |
| **Corbeille** | Corbeille Windows. `delete` y envoie les éléments au lieu de les effacer définitivement. | `trash` |
| **Journal d'audit** | Trace horodatée de chaque appel d'Outil (outil, chemin, résultat). Ne contient jamais le contenu des fichiers ni le token. | `audit` |
| **Token** | Secret partagé avec le client, envoyé en `Authorization: Bearer`. | `AuthToken` |
| **Tunnel** | URL HTTPS publique ngrok qui redirige vers le serveur local. | — |