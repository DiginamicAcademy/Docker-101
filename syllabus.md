# Syllabus — Docker 101

## 1. Fiche signalétique

| Rubrique | Valeur |
|---|---|
| Intitulé | Docker 101 |
| Durée | 0,5 jour, soit 3 h 30 |
| Version du cours | v1.1.1 |
| Dépôt du cours | <https://github.com/DiginamicAcademy/Docker-101> |
| Titres RNCP visés | TP Concepteur développeur d'applications (RNCP37873, niveau 6) ; TP Développeur web et web mobile (RNCP37674, niveau 5) ; Expert en informatique et systèmes d'information (RNCP40573, niveau 7) |
| Blocs optionnels déclarés | Aucun |

## 2. Public visé

Le module s'adresse aux apprenants inscrits à l'un des trois titres professionnels déclarés ci-dessus. Il constitue une introduction commune aux trois parcours : aucun bloc optionnel n'est déclaré comme visé en particulier, et aucune connaissance préalable de Docker n'est nécessaire.

## 3. Prérequis

- Être à l'aise avec un terminal (bash, zsh ou PowerShell).
- Disposer d'une machine 64 bits avec au moins 8 Go de RAM et la virtualisation matérielle activée dans le BIOS/UEFI.
- Disposer des droits administrateur, au moins pour la première installation (activation de WSL 2 sous Windows, `sudo` sous Linux).
- Disposer d'une connexion Internet pour télécharger l'installeur et les images.

## 4. Objectifs pédagogiques et contribution au bloc

À la fin de ce module, l'apprenant sait :

1. Expliquer ce qu'est un conteneur, ce qui le distingue d'une machine virtuelle, et le vocabulaire de base (image, conteneur, registre, Dockerfile, volume, réseau).
2. Installer Docker sur Windows, macOS ou Linux, et vérifier que l'installation fonctionne.
3. Lancer, inspecter, arrêter et supprimer des conteneurs.
4. Écrire un `Dockerfile`, construire une image et la lancer.
5. Conserver des données avec un volume et faire communiquer des conteneurs sur un réseau.
6. Décrire une application multi-conteneurs dans un fichier `compose.yaml` et la piloter avec `docker compose`.

Les compétences ci-dessous sont celles que le cours travaille effectivement ; elles sont reprises de `RNCP.yaml`.

| Titre | Bloc | Compétence(s) travaillée(s) |
|---|---|---|
| RNCP37873 | bc01 — Développer une application sécurisée | Installer et configurer son environnement de travail en fonction du projet |
| RNCP37873 | bc03 — Préparer le déploiement d'une application sécurisée | Préparer et documenter le déploiement d'une application<br>Contribuer à la mise en production dans une démarche DevOps |
| RNCP37674 | bc01 — Développer la partie front-end d'une application web ou web mobile sécurisée | Installer et configurer son environnement de travail en fonction du projet web ou web mobile |
| RNCP37674 | bc02 — Développer la partie back-end d'une application web ou web mobile sécurisée | Documenter le déploiement d'une application dynamique web ou web mobile |
| RNCP40573 | bc06 — (Option) Concevoir et déployer des infrastructures DevOps automatisées | Orchestrer des environnements conteneurisés… (bloc optionnel non déclaré) |

## 5. Programme minuté

La demi-journée suit l'ordre des six chapitres du support. Chaque séquence réutilise les acquis de la précédente.

| Durée | Séquence | Contenu et activité |
|---|---|---|
| 10 min | Accueil et objectifs | Présentation du parcours et des objectifs ; lancement du téléchargement de l'installeur Docker. |
| 25 min | Chapitre 01 — Pourquoi Docker ? | Conteneur et machine virtuelle, namespaces et cgroups, vocabulaire, architecture CLI → `dockerd` → containerd → runc ; questions de vérification. |
| 30 min | Chapitre 02 — Installer Docker | Choix entre Docker Desktop et Docker Engine, installation guidée (WSL 2, macOS, `apt` sous Linux), quatre commandes de vérification et dépannage courant. |
| 10 min | Pause | |
| 35 min | Chapitre 03 — Premiers conteneurs | `docker run`, nommage et tags, publication de ports, `ps`, `logs`, `exec`, `inspect`, cycle de vie et nettoyage ; exercice du conteneur `exo` et correction. |
| 40 min | Chapitre 04 — Construire une image | Écriture du `Dockerfile`, `docker build`, couches et cache, `.dockerignore`, bonnes pratiques ; exercice `mon-site:1.0` puis `1.1` et `docker build --check`. |
| 25 min | Chapitre 05 — Volumes et réseaux | Volume nommé, montage de dossier et `tmpfs`, persistance d'une base PostgreSQL 18, réseau `appnet` et résolution DNS, adminer ; vérification des acquis. |
| 25 min | Chapitre 06 — Docker Compose | `compose.yaml` à trois services, `.env`, `depends_on` et `healthcheck`, commandes `up`, `ps`, `logs`, `down` ; exercice de persistance après `down` et `down -v`. |
| 10 min | Synthèse | Aide-mémoire, retour sur les objectifs et questions. |
| **3 h 30** | **Total** | |

## 6. Méthodes pédagogiques

- Alternance d'apports courts, de démonstrations et de pratique individuelle sur la machine de l'apprenant.
- Progression par couches : chaque chapitre réutilise les artefacts du précédent (conteneur `exo`, image `mon-site`, volume `pgdata`, réseau `appnet`, projet Compose).
- Exercices guidés avec correction détaillée aux chapitres 03, 04 et 06 ; questions de vérification des acquis aux chapitres 01 et 05.
- Support écrit (sommaire, six chapitres et aide-mémoire) et diaporama au format Marp ; le dossier `demo/` fournit les fichiers de référence.

## 7. Moyens

- Un poste par apprenant, avec les droits administrateur pour l'installation, au moins 8 Go de RAM et la virtualisation activée.
- Docker Desktop (Windows, macOS) ou Docker Engine (Linux), installé pendant la séance.
- Une connexion Internet pour télécharger l'installeur et les images (`hello-world`, `nginx`, `ubuntu`, `postgres`, `adminer`).
- Un terminal bash, zsh ou PowerShell.
- Les supports du cours : `Readme.md`, chapitres 01 à 06, `A-Aide-memoire.md` et `slides.md`.
- Les fichiers d'exemple : `demo/Dockerfile`, `demo/site/index.html`, `demo/compose.yaml`, `demo/.env.example` et `demo/.dockerignore`.

## 8. Modalités d'évaluation

L'évaluation est formative et intégrée au déroulement de la séance :

- vérification de l'installation au chapitre 02 : les quatre commandes `docker version`, `docker info`, `docker compose version` et `docker run --rm hello-world` doivent répondre sans erreur ;
- questions de vérification des acquis, avec réponses, aux chapitres 01 et 05 ;
- exercices pratiques avec correction aux chapitres 03, 04 et 06 : cycle de vie d'un conteneur nginx, construction de deux versions d'image, pilotage de l'application Compose et vérification de la persistance des données.

Aucun document d'évaluation certificative n'est associé à cette version du cours.

## 9. Accessibilité

- Les supports sont des fichiers Markdown consultables hors ligne ; le diaporama est fourni au format Marp.
- Les commandes sont présentées dans des blocs de texte copiables, et les schémas Mermaid sont accompagnés d'explications textuelles.
- Les manipulations se font sur la machine de l'apprenant ; les procédures d'installation couvrent Windows, macOS et Linux.

## 10. Ressources

- Dépôt du cours : <https://github.com/DiginamicAcademy/Docker-101>
- Documentation officielle : [docs.docker.com](https://docs.docker.com/)
- Référence de la CLI : [docs.docker.com/reference/cli/docker](https://docs.docker.com/reference/cli/docker/)
- Référence du Dockerfile : [docs.docker.com/reference/dockerfile](https://docs.docker.com/reference/dockerfile/)
- Spécification Compose : [docs.docker.com/reference/compose-file](https://docs.docker.com/reference/compose-file/)
- Bonnes pratiques de construction : [docs.docker.com/build/building/best-practices](https://docs.docker.com/build/building/best-practices/)
- Versions de référence du support, vérifiées le 5 octobre 2026 : Docker Engine 29.8.x, Docker Desktop 4.93.x, Docker Compose v5.5.x, images `nginx` 1.30, `postgres` 18, `adminer` 5 et `ubuntu` 26.04.

## 11. Mise à jour

Documents générés le 3 décembre 2026 à partir de la version v1.1.1 du cours Docker 101 (dépôt <https://github.com/DiginamicAcademy/Docker-101>). Les compétences RNCP citées proviennent des fiches France Compétences référencées dans `RNCP.yaml` ; en cas d'évolution, la fiche France Compétences fait foi.
