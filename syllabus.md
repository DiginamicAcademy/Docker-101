# Syllabus du module Docker 101

## 1. Fiche signalétique

| Rubrique | Valeur |
|---|---|
| Intitulé | Docker 101 |
| Durée | 0,5 jour, soit 3 h 30 |
| Mode de déroulement | Mixte : la formation peut se dérouler en présentiel, en distanciel ou en mode mixte |
| Encadrement | Par un formateur ou une formatrice |
| Version du cours | v1.1.3 |
| Dépôt du cours | <https://github.com/DiginamicAcademy/Docker-101> |
| Titre RNCP visé | TP - Concepteur développeur d'applications (RNCP37873), niveau 6, délivré par le Ministère du Travail et des Solidarités |
| Titre RNCP visé | TP - Développeur web et web mobile (RNCP37674), niveau 5, délivré par le Ministère du Travail et des Solidarités |
| Titre RNCP visé | Expert en informatique et systèmes d'information (RNCP40573), niveau 7, délivré par 3W ACADEMY |
| Blocs optionnels déclarés | Aucun |

## 2. Public visé

Le module s'adresse aux apprenants inscrits à l'un des trois titres professionnels visés : TP - Concepteur développeur d'applications (RNCP37873), TP - Développeur web et web mobile (RNCP37674) et Expert en informatique et systèmes d'information (RNCP40573). Aucun bloc optionnel n'est déclaré comme visé en particulier : le module constitue un socle commun d'initiation à Docker pour ces trois parcours.

## 3. Prérequis

- Être à l'aise avec un terminal (bash, zsh ou PowerShell).
- Disposer d'une machine 64 bits avec au moins 8 Go de RAM et la virtualisation matérielle activée dans le BIOS/UEFI.
- Disposer des droits administrateur, au moins pour la première installation (activation de WSL 2 sous Windows, `sudo` sous Linux).
- Disposer d'une connexion Internet pour télécharger l'installeur et les images.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin de ce module, l'apprenant sait :

1. Expliquer ce qu'est un conteneur, ce qui le distingue d'une machine virtuelle, et le vocabulaire de base (image, conteneur, registre, Dockerfile, volume, réseau).
2. Installer Docker sur Windows, macOS ou Linux, et vérifier que l'installation fonctionne.
3. Lancer, inspecter, arrêter et supprimer des conteneurs.
4. Écrire un `Dockerfile`, construire une image et la lancer.
5. Conserver des données avec un volume et faire communiquer des conteneurs sur un réseau.
6. Décrire une application multi-conteneurs dans un fichier `compose.yaml` et la piloter avec `docker compose`.

### Contribution au bloc

Le module travaille les compétences suivantes, et seulement celles-ci :

| Titre | Bloc | Compétence(s) travaillée(s) |
|---|---|---|
| RNCP37873 | RNCP37873BC01, Développer une application sécurisée | Installer et configurer son environnement de travail en fonction du projet |
| RNCP37873 | RNCP37873BC03, Préparer le déploiement d'une application sécurisée | Préparer et documenter le déploiement d'une application ; Contribuer à la mise en production dans une démarche DevOps |
| RNCP37674 | RNCP37674BC01, Développer la partie front-end d'une application web ou web mobile sécurisée | Installer et configurer son environnement de travail en fonction du projet web ou web mobile |
| RNCP37674 | RNCP37674BC02, Développer la partie back-end d'une application web ou web mobile sécurisée | Documenter le déploiement d'une application dynamique web ou web mobile |
| RNCP40573 | RNCP40573BC06, (Option) Concevoir et déployer des infrastructures DevOps automatisées | Orchestrer des environnements conteneurisés |

Le bloc RNCP40573BC06 est optionnel et n'est pas visé en particulier par le module ; le cours en travaille néanmoins la compétence d'orchestration des environnements conteneurisés.

## 5. Programme minuté

La demi-journée suit l'ordre des six chapitres. Chaque séquence réutilise les acquis de la précédente. Les horaires s'inscrivent dans la matinée de 9h00 à 12h30 ; la pause déjeuner s'étend de 12h30 à 13h30.

### Demi-journée du matin (9h00 - 12h30)

| Horaire | Séquence | Contenu et activité |
|---|---|---|
| 9h00 - 9h10 | Accueil et objectifs | Présentation du parcours et des objectifs ; lancement du téléchargement de l'installeur Docker. |
| 9h10 - 9h35 | Chapitre 01, Pourquoi Docker ? | Conteneur et machine virtuelle, namespaces et cgroups, vocabulaire, architecture de la CLI vers `dockerd`, containerd et runc ; questions de vérification. |
| 9h35 - 10h05 | Chapitre 02, Installer Docker | Choix entre Docker Desktop et Docker Engine, installation guidée (WSL 2, macOS, dépôt `apt` sous Linux), quatre commandes de vérification et dépannage courant. |
| 10h05 - 10h15 | Pause | |
| 10h15 - 10h50 | Chapitre 03, Premiers conteneurs | `docker run`, nommage et tags, publication de ports, `ps`, `logs`, `exec`, `inspect`, cycle de vie et nettoyage ; exercice du conteneur `exo` et correction. |
| 10h50 - 11h30 | Chapitre 04, Construire une image | Écriture du `Dockerfile`, `docker build`, couches et cache, `.dockerignore`, bonnes pratiques ; exercice `mon-site:1.0` puis `1.1` et `docker build --check`. |
| 11h30 - 11h55 | Chapitre 05, Volumes et réseaux | Volume nommé, montage de dossier et `tmpfs`, persistance d'une base PostgreSQL 18, réseau `appnet` et résolution DNS, adminer ; vérification des acquis. |
| 11h55 - 12h20 | Chapitre 06, Docker Compose | `compose.yaml` à trois services, `.env`, `depends_on` et `healthcheck`, commandes `up`, `ps`, `logs`, `down` ; exercice de persistance après `down` et `down -v`. |
| 12h20 - 12h30 | Synthèse | Aide-mémoire, retour sur les objectifs et questions. |
| **Total** | **3 h 30 de formation** | De 9h00 à 12h30. |
| 12h30 - 13h30 | Pause déjeuner | |

## 6. Méthodes pédagogiques

- La formation est animée par un formateur ou une formatrice, qui peut intervenir en présentiel ou à distance.
- Le module peut se dérouler en présentiel, en distanciel ou en mode mixte.
- Alternance d'apports courts, de démonstrations et de pratique individuelle sur la machine de l'apprenant.
- Progression par couches : chaque chapitre réutilise les artefacts du précédent (conteneur `exo`, image `mon-site`, volume `pgdata`, réseau `appnet`, projet Compose).
- Exercices guidés avec correction détaillée aux chapitres 03, 04 et 06 ; questions de vérification des acquis aux chapitres 01 et 05.
- Support écrit (six chapitres et aide-mémoire) et diaporama ; le dossier d'exemples `demo/` fournit les fichiers de référence.

## 7. Moyens

- Un poste par apprenant, avec les droits administrateur pour l'installation, au moins 8 Go de RAM et la virtualisation matérielle activée.
- Docker Desktop (Windows, macOS) ou Docker Engine (Linux), installé pendant la séance.
- Une connexion Internet pour télécharger l'installeur et les images (`hello-world`, `nginx`, `ubuntu`, `postgres`, `adminer`).
- Un terminal bash, zsh ou PowerShell.
- Les supports du cours : les six chapitres, l'aide-mémoire, le diaporama et les fichiers d'exemple du dossier `demo/`.
- Le mode de déroulement peut être présentiel, distanciel ou mixte ; dans tous les cas, chaque apprenant dispose de sa propre machine et d'une connexion Internet.
- La formation est encadrée par un formateur ou une formatrice.

## 8. Modalités d'évaluation

L'évaluation est formative et intégrée au déroulement de la séance :

- vérification de l'installation au chapitre 02 : les quatre commandes `docker version`, `docker info`, `docker compose version` et `docker run --rm hello-world` doivent répondre sans erreur ;
- questions de vérification des acquis, avec réponses, aux chapitres 01 et 05 ;
- exercices pratiques avec correction aux chapitres 03, 04 et 06 : cycle de vie d'un conteneur nginx, construction de deux versions d'image, pilotage de l'application Compose et vérification de la persistance des données.

Aucune évaluation certificative n'est associée à ce module.

## 9. Accessibilité

- Les supports sont des fichiers Markdown consultables hors ligne ; le diaporama est fourni au format Marp.
- Les commandes sont présentées dans des blocs de texte copiables, et les schémas Mermaid sont accompagnés d'explications textuelles.
- Les manipulations se font sur la machine de l'apprenant ; les procédures d'installation couvrent Windows, macOS et Linux.
- Le mode de déroulement peut être présentiel, distanciel ou mixte, ce qui permet d'adapter la participation selon les contraintes de déplacement.

## 10. Ressources

Les ressources ci-dessous sont les chapitres du support, l'aide-mémoire, le diaporama et les fichiers d'exemple. Chaque résumé est suivi de sa portée pédagogique, en référence aux objectifs du § 4.

**Chapitre 01, Pourquoi Docker ?**
Résumé : le problème de la portabilité d'une application, la distinction entre conteneur et machine virtuelle, le vocabulaire de base et l'architecture du moteur. Portée pédagogique : il porte l'objectif 1 et fournit les notions nécessaires aux objectifs 3 à 6.

**Chapitre 02, Installer Docker**
Résumé : le choix entre Docker Desktop et Docker Engine, les procédures d'installation sous Windows, macOS et Linux, la vérification de l'installation et le dépannage courant. Portée pédagogique : il porte l'objectif 2 et conditionne la mise en pratique des objectifs 3 à 6.

**Chapitre 03, Premiers conteneurs**
Résumé : la lecture d'un nom d'image, le lancement en avant-plan, en arrière-plan et en interactif, la publication de ports, les journaux, l'entrée dans un conteneur, le cycle de vie et le nettoyage, avec un exercice sur nginx. Portée pédagogique : il porte l'objectif 3.

**Chapitre 04, Construire une image**
Résumé : l'écriture d'un `Dockerfile`, la construction et l'étiquetage d'une image, les couches et le cache, le fichier `.dockerignore`, les bonnes pratiques et la publication sur un registre, avec l'exercice `mon-site`. Portée pédagogique : il porte l'objectif 4 et prépare l'objectif 6.

**Chapitre 05, Volumes et réseaux**
Résumé : le volume nommé, le montage de dossier et `tmpfs`, la persistance d'une base PostgreSQL, le réseau dédié avec résolution DNS et adminer. Portée pédagogique : il porte l'objectif 5 et prépare l'objectif 6.

**Chapitre 06, Docker Compose**
Résumé : le fichier `compose.yaml` à trois services, les variables d'environnement, `depends_on` et `healthcheck`, les commandes `up`, `ps`, `logs` et `down`, avec un exercice de persistance. Portée pédagogique : il porte l'objectif 6 en réutilisant les objectifs 4 et 5.

**Aide-mémoire**
Résumé : les commandes du cours regroupées par usage, avec des liens de référence. Portée pédagogique : il soutient la révision et l'autonomie pour les objectifs 3 à 6.

**Diaporama**
Résumé : un support de projection qui reprend les notions et les commandes des six chapitres. Portée pédagogique : il appuie l'ensemble des objectifs 1 à 6.

**Fichiers d'exemple du dossier `demo/`**
Résumé : le `Dockerfile`, la page HTML, le fichier `compose.yaml`, le fichier `.env.example` et le fichier `.dockerignore` correspondant aux chapitres 04 à 06. Portée pédagogique : ils soutiennent les objectifs 4 à 6 et permettent de rattraper une étape ou de vérifier une correction.

Les exercices guidés des chapitres 03, 04 et 06 tiennent lieu de travaux pratiques.

Documentation officielle : <https://docs.docker.com/> ; référence de la CLI : <https://docs.docker.com/reference/cli/docker/> ; référence du Dockerfile : <https://docs.docker.com/reference/dockerfile/> ; spécification Compose : <https://docs.docker.com/reference/compose-file/>.

Les versions de référence du support, vérifiées le 5 octobre 2026, sont Docker Engine 29.8.x, Docker Desktop 4.93.x, Docker Compose v5.5.x, et les images `nginx` 1.30, `postgres` 18, `adminer` 5 et `ubuntu` 26.04.

## 11. Mise à jour

- Dernière mise à jour du syllabus : 7 décembre 2026.
- Version du cours : v1.1.3.
- Référentiel RNCP consulté le 7 décembre 2026 : fiches France Compétences [RNCP37873](https://www.francecompetences.fr/recherche/rncp/37873/), [RNCP37674](https://www.francecompetences.fr/recherche/rncp/37674/) et [RNCP40573](https://www.francecompetences.fr/recherche/rncp/40573/).
