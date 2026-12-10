# Cahier des charges fonctionnel — Pollen

## 1. Contexte

En France, environ **un adulte sur trois** est allergique aux pollens, et la saison s'allonge avec le réchauffement climatique (ambroisie qui gagne vers le nord, graminées plus précoces). Les bulletins existants sont utiles mais **généraux** : ils donnent un risque par département, sans savoir à quoi *vous* êtes allergique ni à quel point.

Pollen propose une alerte **personnelle** : je déclare mes pollens et ma sensibilité, Pollen calcule mon risque pour aujourd'hui et les trois jours suivants, explique pourquoi, et me prévient la veille.

### Objectifs

- Calculer chaque jour un **risque personnel de 0 à 5**, avec ses raisons (R-05).
- **Alerter** la veille quand le risque dépasse le seuil choisi.
- Aider à **comprendre ses allergies** grâce à un journal des symptômes, en traitant ces données de santé avec un soin particulier (R-08, R-09).
- Ne jamais se substituer à un avis médical (R-10).

## 2. Personas

| Persona | Profil | Besoin principal |
|---|---|---|
| **Inès, 29 ans, Lyon** | Allergique aux graminées (forte) et au bouleau, fait du vélo | Savoir la veille si elle doit prendre son traitement et éviter la sortie vélo |
| **Marc, 52 ans, Valence** | Allergique à l'ambroisie, découvert tard | Comprendre quand commence sa saison et ce qui la déclenche |
| **Léna, 9 ans (via ses parents)** | Asthme allergique | Que ses parents soient prévenus des jours à risque |
| **Dr Martin, allergologue** | Reçoit des patients avec leur journal | Un historique lisible symptômes / pollens à présenter en consultation |
| **Contributeur** | Développeur, du débutant au confirmé | Un ticket clair, un environnement qui démarre en une commande, une revue bienveillante |

## 3. Périmètre

### Inclus dans le MVP

- Recherche de commune et affichage des pollens (public, sans compte).
- Compte, allergies et sensibilité, commune de résidence.
- Risque personnel du jour et des 3 jours suivants, avec explications.
- Alertes par e-mail la veille.
- Journal des symptômes (avec consentement explicite).

### Hors MVP (évolutions)

- Application mobile native, notifications push (POL-034, POL-048).
- Prévision personnalisée apprise sur le journal (POL-045).
- Partage du journal avec un médecin.
- **Jamais** : publicité, revente ou partage de données, conseils sur les médicaments.

## 4. Exigences fonctionnelles

Les identifiants `F-xx` sont référencés dans le [Backlog](Backlog).

### 4.1 Pollens publics

| Id | Exigence |
|---|---|
| F-01 | Rechercher une commune par son nom (accents et tirets ignorés). |
| F-02 | Voir, pour une commune, le niveau de chaque pollen aujourd'hui et les 3 jours suivants. |
| F-03 | Les sources et leur attribution sont visibles sur chaque page affichant des pollens (R-07). |

### 4.2 Compte et risque personnel

| Id | Exigence |
|---|---|
| F-10 | Créer un compte, se connecter, se déconnecter, supprimer son compte. |
| F-11 | Déclarer ses allergies (pollen + sensibilité faible / moyenne / forte) et sa commune. |
| F-12 | Voir son risque du jour (niveau, pollen principal, raisons) et des 3 jours suivants. |
| F-13 | Choisir son seuil d'alerte (1 à 5) et l'heure d'envoi. |

### 4.3 Journal

| Id | Exigence |
|---|---|
| F-20 | Noter chaque jour ses symptômes (nez, yeux, souffle : 0 à 3) en moins de 15 secondes. |
| F-21 | Voir ses symptômes face aux pollens sur 60 jours. |
| F-22 | Exporter et supprimer ses données à tout moment. |

## 5. Règles métier

| Id | Règle |
|---|---|
| **R-01** | Niveau d'un pollen selon sa concentration journalière (grains/m³), seuils de début des niveaux 1 à 5 : Aulne 1 / 10 / 30 / 60 / 150 ; Bouleau 1 / 10 / 40 / 80 / 200 ; Graminées 1 / 10 / 30 / 50 / 100 ; Armoise 1 / 5 / 10 / 20 / 40 ; Olivier 1 / 10 / 50 / 100 / 200 ; Ambroisie 1 / 5 / 10 / 20 / 40. Seuils indicatifs, à valider par l'étude POL-049. |
| **R-02** | Sensibilité : faible −1, moyenne 0, forte +1, appliqué seulement si le niveau du pollen est supérieur à 0. Le risque personnel est le **pire** des pollens de la personne. |
| **R-03** | Ozone : si le maximum du jour ≥ 120 µg/m³ et le risque > 0, +1. |
| **R-04** | Pluie : si le cumul du jour ≥ 5 mm et le risque > 0, −1. |
| **R-05** | Explicabilité : chaque niveau est accompagné des raisons qui l'expliquent, dans l'ordre du calcul. Le résultat est toujours borné entre 0 et 5. |
| **R-06** | Couleurs des niveaux : 0 `#E5E7EB`, 1 `#4ADE80`, 2 `#A3E635`, 3 `#FACC15`, 4 `#FB923C`, 5 `#EF4444`. Le niveau est toujours écrit en plus de la couleur. |
| **R-07** | Données Open-Meteo / CAMS : attribution « Copernicus Atmosphere Monitoring Service » sur chaque page de pollens ; au plus un appel par heure et par maille de 0,1° ; respect des limites de l'offre gratuite. |
| **R-08** | Le journal des symptômes est une **donnée de santé** (RGPD, article 9) : consentement explicite avant la première saisie, finalité unique (aider la personne), jamais dans les journaux applicatifs ni dans un outil tiers. |
| **R-09** | Toute donnée personnelle n'est accessible qu'à son propriétaire : chaque requête filtre sur la personne connectée. Aucun traitement d'IA sur le journal sans accord explicite et séparé. |
| **R-10** | Pollen n'est pas un dispositif médical : aucune recommandation de médicament ; mention « Pollen donne une information, pas un avis médical » visible sur chaque page. |

## 6. Exigences non fonctionnelles

- **Sécurité** : mots de passe hachés (bcrypt), HTTPS, en-têtes de sécurité, limitation des tentatives de connexion.
- **Accessibilité** : RGAA, information jamais portée par la couleur seule.
- **Hébergement** : en Europe (données de santé : hébergeur certifié HDS avant toute mise en production réelle du journal).
- **Sobriété** : pas de bibliothèque front lourde sans justification ; page d'accueil < 500 Ko.

## 7. Glossaire

| Terme | Définition |
|---|---|
| **Pollen allergisant** | Pollen capable de déclencher une réaction (rhinite, conjonctivite, asthme). |
| **Grains/m³** | Nombre de grains de pollen par mètre cube d'air, en moyenne sur la journée. |
| **CAMS** | Copernicus Atmosphere Monitoring Service : service européen de prévision de la qualité de l'air et des pollens. |
| **RNSA** | Réseau national de surveillance aérobiologique : compte les pollens en France. |
| **Sensibilité** | Intensité de la réaction de la personne à un pollen, déclarée par elle-même. |
| **AIPD** | Analyse d'impact relative à la protection des données (RGPD). |
