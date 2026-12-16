# Consignes pour Claude

Projet Basic de Thomas, suivi par l'agent Jarvis. Méthode, rôles et règles de merge : vault `ThomasHuyet/One-Piece`, notes `Agents/Methode_commune.md` et `Agents/Jarvis/Jarvis.md`. Fiche, décisions et idées du projet : `Agents/Jarvis/Projets/Basic/`.

- Thomas est product owner et ne code pas : PR expliquées pour un non-développeur, section « Ce qui change pour toi » en tête.
- Pas de code sans spec validée ; une PR par fonctionnalité ; écarts à la spec listés dans la PR.
- Français partout (docs, commits, UI, commentaires) ; identifiants de code en anglais.
- Après un merge, mettre à jour la fiche du projet dans le vault (PR sur One-Piece).
- Données de santé : jamais de donnée réelle (export de montre, mesure, capture) dans le repo, les tests ou les issues ; données fictives uniquement, dans `tests/fixtures/`. Stockage local chiffré tant qu'il n'y a pas de backend validé.
- Toute PR qui touche au stockage, au chiffrement, à l'authentification ou à l'import de données de santé est mergée par Thomas.
- Pas de conseil médical dans l'app.
- Commandes : à ajouter avec le squelette de l'app.
