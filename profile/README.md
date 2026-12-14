# ForgeLab

**Le laboratoire open source de [LucidForge Africa](https://lucidforgeafrica.com), à Cotonou.**

Nous construisons des outils libres pour héberger ses services et ses données sur ses propres serveurs, même avec une machine modeste et une connexion qui coupe.

<sub>*ForgeLab is the open-source lab of LucidForge Africa (Cotonou, Benin). We build free tools to run your services and keep your data on your own servers. ForgeNet has an [English README](https://github.com/forgelab-dev/lfa-forgenet/blob/main/README.en.md), and issues and pull requests in English are welcome.*</sub>

## Nos projets

### [ForgeNet](https://github.com/forgelab-dev/lfa-forgenet) : votre cloud, sur votre serveur

[![Version](https://img.shields.io/github/v/release/forgelab-dev/lfa-forgenet?include_prereleases&label=alpha&color=orange)](https://github.com/forgelab-dev/lfa-forgenet/releases) [![Licence](https://img.shields.io/badge/licence-Apache%202.0-blue)](https://github.com/forgelab-dev/lfa-forgenet/blob/main/LICENSE)

Un tableau de bord pour installer, mettre en ligne et surveiller vos applications sur un serveur Debian ou Ubuntu.

<p>
  <a href="https://github.com/forgelab-dev/lfa-forgenet"><img src="https://raw.githubusercontent.com/forgelab-dev/lfa-forgenet/main/docs/media/demo.gif" width="760" alt="Démonstration de ForgeNet sur un serveur de test : connexion, déploiement d'une application suivi en direct, puis écran Surveillance"></a>
</p>

**Ce qui marche aujourd'hui**

- L'installation en une commande, avec des images signées.
- Le déploiement d'applications Docker Compose, suivi en direct avec leur journal.
- Un catalogue d'applications prêtes à installer, dont PostgreSQL, MySQL et Gitea.
- Un domaine par service, avec un certificat HTTPS obtenu et renouvelé tout seul.
- La surveillance du serveur et de chaque conteneur.
- Les mises à jour en un clic, avec sauvegarde et retour automatique à la version précédente en cas d'échec.
- Les comptes d'équipe, avec leurs rôles et un journal d'audit.

**Ce que nous préparons** : le déploiement depuis Git, la sauvegarde des applications, un assistant IA qui tourne sur votre serveur et une application mobile.

ForgeNet est en alpha : essayez-le sur un serveur de test, pas encore en production.

[Site](https://forgenet.lucidforgeafrica.com) · [Installation](https://github.com/forgelab-dev/lfa-forgenet#-installation) · [Discussions](https://github.com/forgelab-dev/lfa-forgenet/discussions)

### [lucid_core_flutter](https://github.com/forgelab-dev/lucid_core_flutter) : le socle de nos applications Flutter

[![pub.dev](https://img.shields.io/pub/v/lucid_core_flutter)](https://pub.dev/packages/lucid_core_flutter) [![Licence](https://img.shields.io/badge/licence-Apache%202.0-blue)](https://github.com/forgelab-dev/lucid_core_flutter/blob/master/LICENSE)

Ce qu'on finit par réécrire dans chaque application Flutter, réuni dans un seul paquet : client API avec cache et nouvelles tentatives, connexion par Firebase ou Supabase, stockage chiffré, thèmes clair et sombre, composants d'interface et textes en français.

```bash
flutter pub add lucid_core_flutter
```

## Nos principes

- **Souveraineté** : vos données restent sur vos serveurs.
- **Sobriété** : nos outils doivent tourner sur un petit serveur, pas seulement dans un centre de données.
- **Transparence** : nous disons ce qui marche et ce qui manque encore, et nos décisions techniques sont publiques.

## Contribuer

Pas besoin d'écrire du code pour aider : un bug signalé, une traduction, une page de documentation plus claire ou un retour d'usage comptent autant.

1. Choisissez une issue pour débuter, sur [ForgeNet](https://github.com/forgelab-dev/lfa-forgenet/labels/good%20first%20issue) ou sur [lucid_core_flutter](https://github.com/forgelab-dev/lucid_core_flutter/labels/good%20first%20issue), et annoncez-vous en commentaire.
2. Lisez le guide de contribution du projet : [ForgeNet](https://github.com/forgelab-dev/lfa-forgenet/blob/main/CONTRIBUTING.md), [lucid_core_flutter](https://github.com/forgelab-dev/lucid_core_flutter/blob/master/CONTRIBUTING.md).
3. Pour une grosse fonctionnalité, ouvrez d'abord une issue : on en discute avant que vous n'y passiez du temps.

Vous avez trouvé une faille de sécurité ? N'ouvrez pas d'issue publique et suivez notre [politique de sécurité](https://github.com/forgelab-dev/.github/blob/main/SECURITY.md).

## Nous soutenir

Une étoile sur un dépôt aide déjà à nous faire connaître. Vous pouvez aussi passer par [GitHub Sponsors](https://github.com/sponsors/forgelab-dev) ou [faire un don](https://don.lucidforgeafrica.com/forgenet) par Mobile Money, carte ou PayPal.

---

[lucidforgeafrica.com](https://lucidforgeafrica.com) · [contact@lucidforgeafrica.com](mailto:contact@lucidforgeafrica.com) · Cotonou, Bénin
