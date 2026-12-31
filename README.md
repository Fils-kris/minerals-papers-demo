# Minerals Papers

**Site d'une juriste en droit minier**

[**Essayer la maquette**](https://fils-kris.github.io/minerals-papers-demo/) · [Portfolio](https://portfolio-kris-memiaghe.onrender.com)

![Minerals Papers](screenshots/min.webp)

| Article | Mobile |
| --- | --- |
| ![Article](screenshots/min-2.webp) | <img src="screenshots/min-mobile.webp" alt="Mobile" width="220"> |

## Le besoin

Réunir au même endroit des publications spécialisées, gratuites ou payantes, et les demandes de rendez-vous.

## Fonctionnalités

- Espace lecteur, commentaires et lettre d'information
- Prise de contact
- Back-office pour les articles, les médias et les paiements

## Architecture du projet complet

```mermaid
flowchart LR
  N[Next.js] --> A[API NestJS]
  A --> P[(PostgreSQL via Prisma)]
  A --> X[Wave / Orange Money / Stripe]
```

**Technologies :** Next.js, NestJS, Prisma, PostgreSQL, JWT, Wave, Orange Money, Stripe.

## Ce que contient ce dépôt

Une maquette interactive, déjà compilée : publications et recherche, article payant, commentaires, consultation et espace lecteur. Les articles, les avis et les personnes sont fictifs. Aucun paiement ni message n'est envoyé.

Pour se connecter : n'importe quel e-mail et mot de passe. Si un code est demandé : 123456.

Le code source et le serveur ne sont pas publiés ici. Ce dépôt ne contient ni base de données, ni clé, ni donnée d'utilisateur.

## Lancer en local

Avec Node.js installé :

```bash
git clone https://github.com/Fils-kris/minerals-papers-demo.git
cd minerals-papers-demo
npx serve .
```

## Droits

Contenu présenté à titre de démonstration. Tous droits réservés à ses auteurs.
