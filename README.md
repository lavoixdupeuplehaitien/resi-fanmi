# Resi Fanmi

> **Chaque gourde envoyée, tu vois où elle est allée.**

## Le problème

La diaspora haïtienne envoie chaque mois de l'argent à sa famille en Haïti, mais ne voit pas où cet argent va réellement : loyer, école, santé, nourriture… Les reçus se perdent, les explications restent floues, et la confiance s'use.

## La promesse

Resi Fanmi (« reçus de la famille ») permet de suivre, reçu par reçu, à quoi a servi chaque envoi.
**Chaque gourde envoyée, tu vois où elle est allée.**

## Démo

À venir.

## Stack

- [Vite](https://vite.dev/) + [React](https://react.dev/)
- [vite-plugin-pwa](https://vite-pwa-org.netlify.app/) : application installable, utilisable hors ligne
- `skills/` : futurs Skills Claude (`SKILL.md`)
- `evals/` : tests et évaluations des skills

```bash
npm install
npm run dev      # développement
npm run build    # build de production (génère le service worker)
npm run preview  # tester le build, PWA comprise
```

## Notions du livre appliquées

*Building Claude Skills*, Pietro Montaldo. Voir la progression dans [ROADMAP.md](ROADMAP.md).

<!-- Rien pour l'instant : chaque notion sera ajoutée ici quand elle sera appliquée dans le projet. -->

## ⚠️ Données personnelles (RGPD)

Les reçus (photos, montants, noms, adresses, numéros de téléphone, commerçants) sont des **données personnelles** au sens du RGPD. Ils ne doivent jamais être commités dans ce dépôt, ni partagés sans le consentement des personnes concernées. Les secrets et clés restent dans `.env` (ignoré par Git) ; voir `.env.example`.

## ⚠️ Aucun argent ne transite par l'application

Resi Fanmi **ne détient et ne transfère jamais d'argent**. Ce n'est ni une banque, ni un service de transfert, ni un portefeuille. L'application sert uniquement à documenter et visualiser l'usage d'argent envoyé par d'autres moyens.
