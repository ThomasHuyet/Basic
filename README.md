# Basic

Train, Eat, Sleep… Repeat, and be monitored and challenged about it.

Suivi des routines de santé et de mode de vie de Thomas : alimentation, sommeil, programme sportif. D'abord pour Thomas, puis ses amis, puis le public si c'est validé. Cible : PC Windows et Android, usage surtout sur téléphone.

Basic est distinct d'[Optimizer](https://github.com/ThomasHuyet/Optimizer), qui porte sur la complétion d'objectifs, et de [Daily](https://github.com/ThomasHuyet/Daily), dédié aux jeux et aux newsletters du quotidien.

## État

Cadrage de la V1 en cours : la direction du projet est encore à choisir. Pas encore de code, la spec doit d'abord être validée.

Fiche, décisions et idées du projet : vault [One-Piece](https://github.com/ThomasHuyet/One-Piece), dossier `Agents/Jarvis/Projets/Basic/`.

## Principes

- **Données de santé sensibles.** Stockées sur l'appareil et chiffrées tant qu'il n'y a pas de backend validé. Jamais de donnée réelle dans ce repo : les tests utilisent des données fictives.
- **Pas de conseil médical.** L'app suit et motive, elle ne diagnostique pas.
- **Gratuit et local d'abord**, backend dès qu'une version est validée à l'usage.

## Stack prévue

Base [Optimizer](https://github.com/ThomasHuyet/Optimizer) (React, TypeScript, Vite PWA, Tailwind, Zod, Dexie, Vitest), adaptée une fois la direction de la V1 choisie.
