# ADR 0002 — Accès aux fichiers par capacités (cap-std)

- Statut : Accepté
- Date : 2026-12-21

## Contexte

Une vérification manuelle (`canonicalize` puis comparaison de préfixe) est fragile :

- course critique (TOCTOU) : le chemin peut changer entre la vérification et l'ouverture ;
- liens symboliques et **jonctions NTFS** qui pointent hors du dossier ;
- particularités de Windows : insensibilité à la casse, noms courts 8.3 (`PROGRA~1`), flux alternatifs (`fichier.txt:secret`), noms réservés (`CON`, `NUL`, `COM1`…), chemins UNC (`\\?\`, `\\serveur\`) et lettres de lecteur.

## Décision

- Chaque Racine autorisée est ouverte une seule fois au démarrage, comme un `cap_std::fs::Dir`.
- Tout accès passe par le module `sandbox`, qui n'accepte que des **chemins relatifs** à une Racine. Chemins absolus, préfixes de lecteur, UNC et `:` sont rejetés AVANT d'appeler cap-std (défense en profondeur).
- Aucune autre partie du code n'utilise `std::fs`.