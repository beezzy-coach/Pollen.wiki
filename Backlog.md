# Backlog initial — Pollen

> Chaque ticket existe aussi en **issue GitHub** et sur le **kanban** du projet (onglet *Projects* du dépôt).
> Dans le code, `grep -rn "POL-0XX" .` montre les endroits où intervenir.

| Niveau | Pour qui | Tickets |
|---|---|---|
| 🟢 Débutant | Premiers pas : une seule couche, peu de fichiers | POL-001, POL-002, POL-003, POL-004, POL-005, POL-006, POL-009, POL-017, POL-018, POL-019, POL-020, POL-021, POL-022, POL-023, POL-024, POL-025 |
| 🟡 Intermédiaire | Une fonctionnalité complète, souvent sur plusieurs couches | POL-007, POL-008, POL-010, POL-011, POL-012, POL-013, POL-014, POL-015, POL-016, POL-026, POL-027, POL-028, POL-029, POL-030, POL-031, POL-032, POL-033, POL-035, POL-036, POL-037, POL-039, POL-046 |
| 🔴 Avancé | Performance, sécurité, intégrations, DevOps | POL-034, POL-038, POL-040, POL-041, POL-042, POL-043, POL-044, POL-045, POL-047, POL-048, POL-049, POL-050 |

**Ordre conseillé :** POL-003 → POL-004 → POL-039, POL-010 → POL-015 → POL-016, POL-011 → POL-013 → POL-012. Le reste peut se faire en parallèle.

### Dépendances principales

```
POL-010 (auth API) ──▶ POL-026 (auth front) ──▶ POL-048 (mobile)
      ├──▶ POL-012 (alertes e-mail) ──▶ POL-037 (préférences), POL-047 (grande échelle)
      ├──▶ POL-015 (journal API) ──▶ POL-016 (écran), POL-028 (corrélation) ──▶ POL-045 (IA)
      │                     └──▶ POL-035 (export), POL-042 (chiffrement)
      └──▶ POL-036 (suppression)
POL-011 (Open-Meteo) ──▶ POL-013 (mise à jour auto) ──▶ POL-041 (quotas)
POL-033 (PWA) ──▶ POL-034 (push)
POL-040 (CI) ──▶ POL-038 (client OpenAPI), POL-043 (cloud), POL-050 (sécurité)
```

> Ajoutez ici toute nouvelle story (même format), puis créez l'issue correspondante.

---

## 🟢 Débutant

### [POL-001] Créer une page 404 personnalisée

**Compétences :** `frontend`

**User Story**
> En tant que **visiteur**, je veux voir une page claire quand je me trompe d'adresse, afin de retrouver facilement mon chemin.

**Critères d'acceptation**
- [ ] Étant donné une URL inexistante (ex. `/abc`), quand je l'ouvre, alors une page « Cette page s'est envolée 🌬️ » s'affiche.
- [ ] La page propose un lien vers l'accueil et vers « Mon risque ».
- [ ] L'en-tête et le pied de page restent visibles.

**Fichiers concernés :** `frontend/src/app/pages/not-found.page.ts` (à créer), `frontend/src/app/app.routes.ts`
**💡 Indices :** route `path: '**'` en dernier.

---

### [POL-002] Recherche de commune sans requête à chaque frappe

**Compétences :** `frontend`

**User Story**
> En tant que **visiteur**, je veux que la recherche de commune reste fluide, afin de trouver ma ville sans que la page saccade.

**Critères d'acceptation**
- [ ] La requête part 300 ms après la dernière frappe (debounce).
- [ ] Une nouvelle frappe annule la requête précédente (`switchMap`).
- [ ] Pas de requête sous 2 caractères.

**Fichiers concernés :** `frontend/src/app/pages/home.page.ts`
**💡 Indices :** un `Subject<string>` + `debounceTime` + `switchMap`.

---

### [POL-003] L'ozone aggrave le risque

**Compétences :** `backend`

**User Story**
> En tant que **personne allergique**, je veux que les jours de pic d'ozone soient signalés, afin de savoir que mes symptômes risquent d'être plus forts.

**Critères d'acceptation**
- [ ] Si l'ozone maximal du jour ≥ 120 µg/m³ et le niveau > 0 : +1 (règle R-03), borné à 5.
- [ ] La raison « Pic d'ozone : vos voies respiratoires sont plus sensibles. » est ajoutée.
- [ ] Le test `ozonePeakAddsOneLevel` n'est plus `@Disabled` et passe.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/domain/RiskCalculator.java`

---

### [POL-004] La pluie atténue le risque

**Compétences :** `backend`

**User Story**
> En tant que **personne allergique**, je veux que les jours de pluie soient pris en compte, afin de ne pas m'inquiéter pour rien.

**Critères d'acceptation**
- [ ] Si le cumul de pluie ≥ 5 mm et le niveau > 0 : −1 (règle R-04), jamais sous 0.
- [ ] La raison « Pluie annoncée : les pollens sont rabattus au sol. » est ajoutée.
- [ ] Le test `rainRemovesOneLevelButNeverBelowZero` n'est plus `@Disabled` et passe.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/domain/RiskCalculator.java`

---

### [POL-005] Rendre l'interface responsive

**Compétences :** `frontend` `ux/ui`

**User Story**
> En tant que **personne allergique sur son téléphone**, je veux consulter mon risque sur mon téléphone le matin, afin de décider de prendre mon traitement.

**Critères d'acceptation**
- [ ] Sous 640 px : menu replié, tableau des pollens transformé en cartes par jour.
- [ ] Aucun défilement horizontal à 360 px.
- [ ] Les boutons font au moins 44 × 44 px.

**Fichiers concernés :** `frontend/src/styles.css`, `frontend/src/app/app.component.ts`, `frontend/src/app/pages/commune.page.ts`

---

### [POL-006] Légende de l'échelle de risque

**Compétences :** `frontend` `ux/ui`

**User Story**
> En tant que **visiteur**, je veux comprendre ce que veut dire chaque niveau, afin de lire le tableau sans deviner.

**Critères d'acceptation**
- [ ] Composant `app-risk-legend` : les 6 niveaux, leur couleur et une phrase d'explication.
- [ ] Affiché sous le tableau des pollens et sur le tableau de bord.
- [ ] Couleurs issues de `LEVEL_COLORS` (aucune duplication).

**Fichiers concernés :** `frontend/src/app/components/risk-legend.component.ts` (à créer)

---

### [POL-009] Conseils pratiques selon le niveau

**Compétences :** `frontend` `analyse fonctionnelle`

**User Story**
> En tant que **personne allergique**, je veux des conseils concrets adaptés à mon niveau du jour, afin de limiter mon exposition.

**Critères d'acceptation**
- [ ] Pour chaque niveau, 2 à 4 conseils (aérer tôt le matin, éviter le sport en extérieur l'après-midi, lessive à l'intérieur…).
- [ ] Les conseils sont relus et sourcés (RNSA, ministère de la Santé) dans le Cahier des charges.
- [ ] Aucun conseil médical (pas de médicament) : règle R-10.

**Fichiers concernés :** `frontend/src/app/pages/dashboard.page.ts`, `frontend/src/app/core/advice.ts` (à créer)

---

### [POL-017] « Aujourd'hui », « Demain » plutôt que des dates

**Compétences :** `frontend`

**User Story**
> En tant que **personne allergique**, je veux lire « Demain » plutôt que « vendredi 21 avril », afin de comprendre plus vite.

**Critères d'acceptation**
- [ ] Pipe `relativeDay` : « Aujourd'hui », « Demain », puis « vendredi 21 avril ».
- [ ] Tests unitaires du pipe (dont changement de mois).
- [ ] Utilisé sur le tableau de bord et la page commune.

**Fichiers concernés :** `frontend/src/app/core/relative-day.pipe.ts` (à créer)

---

### [POL-018] Page « Sources des données »

**Compétences :** `frontend` `documentation`

**User Story**
> En tant que **visiteur**, je veux savoir d'où viennent les données, afin de leur faire confiance.

**Critères d'acceptation**
- [ ] Page `/sources` : Copernicus CAMS via Open-Meteo, licence CC BY 4.0, fréquence de mise à jour, limites des modèles.
- [ ] Attribution obligatoire présente sur chaque page affichant des pollens (règle R-07).
- [ ] Lien dans le pied de page.

**Fichiers concernés :** `frontend/src/app/pages/sources.page.ts` (à créer)

---

### [POL-019] Afficher la version de l'application

**Compétences :** `backend` `devops`

**User Story**
> En tant que **équipe**, je veux connaître la version déployée, afin de diagnostiquer un problème signalé.

**Critères d'acceptation**
- [ ] `GET /actuator/info` renvoie la version du `pom.xml` et le commit Git.
- [ ] Le pied de page affiche « Pollen v0.1.0 ».

**Fichiers concernés :** `backend/pom.xml` (plugin git-commit-id), `frontend/src/app/app.component.ts`

---

### [POL-020] Régler mon seuil d'alerte

**Compétences :** `backend`

**User Story**
> En tant que **personne allergique**, je veux choisir à partir de quel niveau je veux être prévenue, afin de ne pas recevoir trop d'alertes.

**Critères d'acceptation**
- [ ] `PUT /api/me/alert-threshold` avec `{"threshold": 3}` ; 400 hors de 1 à 5.
- [ ] Test MockMvc des deux cas.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/web/MeController.java`

---

### [POL-021] Animer le kanban et la définition de « terminé »

**Compétences :** `gestion de projet`

**User Story**
> En tant que **équipe**, je veux des règles de fonctionnement claires, afin de travailler ensemble sans friction.

**Critères d'acceptation**
- [ ] Définitions de « prêt » et de « terminé » rédigées dans le wiki.
- [ ] Revue du backlog : priorités, dépendances et colonne Backlog à jour.
- [ ] Premier point hebdo publié dans Discussions.

**Fichiers concernés :** wiki, kanban

---

### [POL-022] Cahier de recette

**Compétences :** `tests & qualité` `analyse fonctionnelle`

**User Story**
> En tant que **équipe**, je veux une liste de vérifications manuelles avant chaque version, afin de ne rien casser pour les utilisateurs.

**Critères d'acceptation**
- [ ] Page wiki « Recette » : 15 scénarios minimum (recherche, tableau de bord, allergies, API injoignable, mobile…).
- [ ] Chaque scénario : étapes, résultat attendu, navigateur testé.

**Fichiers concernés :** wiki, page Recette (à créer)

---

### [POL-023] Tester les seuils de chaque pollen

**Compétences :** `tests & qualité` `backend`

**User Story**
> En tant que **équipe**, je veux des tests paramétrés sur les seuils, afin qu'une modification des seuils ne passe jamais inaperçue.

**Critères d'acceptation**
- [ ] Test `@ParameterizedTest` couvrant chaque pollen, chaque seuil et la valeur juste en dessous.
- [ ] `RiskLevel.of` testé hors bornes (−3, 9).

**Fichiers concernés :** `backend/src/test/java/fr/pollen/domain/`

---

### [POL-024] Démarrer sans Docker en une commande

**Compétences :** `devops`

**User Story**
> En tant que **contributeur**, je veux lancer l'API sans installer Maven, afin de démarrer en 5 minutes.

**Critères d'acceptation**
- [ ] Maven Wrapper (`./mvnw`) ajouté au dossier `backend`.
- [ ] README : section « Sans Docker » mise à jour (Windows et macOS/Linux).

**Fichiers concernés :** `backend/mvnw` (à créer), `README.md`
**💡 Indices :** `mvn wrapper:wrapper` génère les fichiers.

---

### [POL-025] Fiche de chaque pollen

**Compétences :** `frontend` `documentation`

**User Story**
> En tant que **personne allergique**, je veux connaître la période et les plantes de chaque pollen, afin d'anticiper ma saison.

**Critères d'acceptation**
- [ ] Page `/pollens/:taxon` : plantes concernées, période en France, potentiel allergisant, photo libre de droits.
- [ ] Lien depuis chaque nom de pollen dans l'application.

**Fichiers concernés :** `frontend/src/app/pages/taxon.page.ts` (à créer)

---

## 🟡 Intermédiaire

### [POL-007] Changer de commune

**Compétences :** `backend` `frontend`

**User Story**
> En tant que **personne allergique**, je veux choisir ma commune depuis mon profil, afin de recevoir le risque de l'endroit où je vis.

**Critères d'acceptation**
- [ ] `PUT /api/me/commune` avec `{"insee": "38185"}` ; 404 si la commune est inconnue.
- [ ] Sur la page Mes allergies : champ de recherche de commune (réutilisez celui de l'accueil).
- [ ] Le tableau de bord se met à jour avec la nouvelle commune.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/web/MeController.java`, `frontend/src/app/pages/profile.page.ts`

---

### [POL-008] Rechercher une commune sans tenir compte des accents

**Compétences :** `backend` `base de données`

**User Story**
> En tant que **visiteur**, je veux trouver « Saint-Étienne » en tapant « saint etienne », afin de ne pas chercher le bon accent.

**Critères d'acceptation**
- [ ] Migration Flyway activant l'extension `unaccent` et une colonne (ou un index) de nom normalisé.
- [ ] Tirets, apostrophes et accents ignorés ; tri : les noms qui commencent par la saisie d'abord.
- [ ] Le test `searchIgnoresAccents` n'est plus `@Disabled` et passe.

**Fichiers concernés :** `backend/src/main/resources/db/migration/`, `CommuneRepository.java`

---

### [POL-010] API : inscription et connexion (JWT)

**Compétences :** `backend` `cybersécurité`

**User Story**
> En tant que **personne allergique**, je veux créer mon compte et me connecter, afin que mes allergies me soient propres.

**Critères d'acceptation**
- [ ] `POST /api/auth/register` et `POST /api/auth/login` (mot de passe haché bcrypt, 12 caractères minimum).
- [ ] Spring Security : toutes les routes `/api/me/**` exigent un JWT valide ; `/api/communes/**` reste public.
- [ ] `CurrentUserService` lit l'utilisateur depuis le jeton (le TODO est retiré).
- [ ] Tests : inscription, connexion, accès refusé sans jeton.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/security/` (à créer), `CurrentUserService.java`

---

### [POL-011] Récupérer les vrais pollens (Open-Meteo)

**Compétences :** `backend` `api & intégration`

**User Story**
> En tant que **personne allergique**, je veux des données réelles pour ma commune, afin que les alertes correspondent à ce que je vis.

**Critères d'acceptation**
- [ ] `OpenMeteoPollenClient.fetch` appelle l'API Air Quality (pollens + ozone) et l'API Forecast (pluie, vent).
- [ ] Agrégation : moyenne journalière des pollens, maximum journalier de l'ozone, cumul de pluie.
- [ ] Résultats enregistrés (upsert) dans `pollen_observation` et `weather_observation`.
- [ ] Tests avec un serveur HTTP simulé (`MockRestServiceServer`) et des réponses JSON enregistrées.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/integration/OpenMeteoPollenClient.java`
**💡 Indices :** lisez la page « Sources des données » du wiki : attribution et limites d'appels (R-07).

---

### [POL-012] Alertes par e-mail

**Compétences :** `backend`
**Dépend de :** POL-010

**User Story**
> En tant que **personne allergique**, je veux recevoir un e-mail la veille quand mon risque dépasse mon seuil, afin de prendre mes précautions.

**Critères d'acceptation**
- [ ] Chaque jour à 18 h, calcul du risque du lendemain pour chaque personne ayant une commune.
- [ ] E-mail envoyé si le niveau ≥ seuil, avec le niveau, le pollen principal et les raisons.
- [ ] Envoi testé avec un serveur SMTP de test (GreenMail ou Mailpit dans Docker).

**Fichiers concernés :** `backend/src/main/java/fr/pollen/alerts/` (à créer)

---

### [POL-013] Mise à jour automatique des données

**Compétences :** `backend` `devops`
**Dépend de :** POL-011

**User Story**
> En tant que **personne allergique**, je veux des prévisions toujours à jour, afin de ne pas me fier à des données d'hier.

**Critères d'acceptation**
- [ ] Tâche planifiée (`@Scheduled`) : import Open-Meteo pour toutes les communes suivies, toutes les 6 h.
- [ ] Une erreur sur une commune n'arrête pas les autres ; résumé dans les journaux.
- [ ] Les observations de plus de 2 ans sont purgées.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/integration/`

---

### [POL-014] Importer toutes les communes de France

**Compétences :** `api & intégration` `base de données`

**User Story**
> En tant que **visiteur**, je veux trouver ma commune, même petite, afin d'utiliser Pollen où que j'habite.

**Critères d'acceptation**
- [ ] Commande d'import depuis l'API Géo (`geo.api.gouv.fr/communes`) : code INSEE, nom, codes postaux, centre.
- [ ] Import idempotent (relancer ne crée pas de doublons) ; ~35 000 communes en moins d'une minute.
- [ ] Les communes de démonstration restent valides.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/integration/GeoApiImporter.java` (à créer)

---

### [POL-015] API du journal des symptômes

**Compétences :** `backend` `base de données` `cybersécurité`
**Dépend de :** POL-010

**User Story**
> En tant que **personne allergique**, je veux noter mes symptômes du jour, afin de voir le lien avec les pollens.

**Critères d'acceptation**
- [ ] Table `symptom_entry` (jour, nez, yeux, souffle notés de 0 à 3, commentaire facultatif) ; une entrée par jour.
- [ ] `GET/PUT /api/me/journal/{date}` et `GET /api/me/journal?from=&to=`.
- [ ] Consentement explicite enregistré avant la première saisie (règle R-08) ; sans consentement : 403.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/journal/` (à créer), migration Flyway
**💡 Indices :** lisez les règles R-08 et R-09 avant de commencer.

---

### [POL-016] Écran du journal des symptômes

**Compétences :** `frontend` `ux/ui`
**Dépend de :** POL-015

**User Story**
> En tant que **personne allergique**, je veux saisir mes symptômes en moins de 15 secondes, afin de le faire vraiment chaque jour.

**Critères d'acceptation**
- [ ] Trois curseurs (nez, yeux, souffle) de 0 à 3 avec émojis, enregistrement automatique.
- [ ] Historique des 14 derniers jours sous forme de frise colorée.
- [ ] Écran de consentement au premier usage.

**Fichiers concernés :** `frontend/src/app/pages/journal.page.ts`

---

### [POL-026] Écrans d'inscription et de connexion

**Compétences :** `frontend` `cybersécurité`
**Dépend de :** POL-010

**User Story**
> En tant que **personne allergique**, je veux créer mon compte depuis l'application, afin de garder mes réglages.

**Critères d'acceptation**
- [ ] Pages `/inscription` et `/connexion`, jeton gardé en mémoire + rafraîchissement (pas de `localStorage` pour le jeton).
- [ ] Intercepteur HTTP ajoutant le jeton ; redirection vers `/connexion` sur 401.
- [ ] Routes protégées par un guard.

**Fichiers concernés :** `frontend/src/app/core/auth/` (à créer)

---

### [POL-027] Évolution sur 30 jours

**Compétences :** `frontend` `backend` `data`

**User Story**
> En tant que **personne allergique**, je veux voir l'évolution des pollens sur le dernier mois, afin de reconnaître le début de ma saison.

**Critères d'acceptation**
- [ ] `GET /api/communes/{insee}/pollens/history?days=30`.
- [ ] Graphique en courbes par pollen (mes pollens mis en avant).
- [ ] Graphique accessible : tableau de données alternatif.

**Fichiers concernés :** `CommuneController.java`, `frontend/src/app/components/history-chart.component.ts` (à créer)

---

### [POL-028] Mes symptômes face aux pollens

**Compétences :** `data` `frontend`
**Dépend de :** POL-015

**User Story**
> En tant que **personne allergique**, je veux voir si mes symptômes suivent un pollen en particulier, afin d'en parler à mon allergologue.

**Critères d'acceptation**
- [ ] Graphique superposant mon score de symptômes et la concentration de chaque pollen sur 60 jours.
- [ ] Coefficient de corrélation affiché avec une explication prudente (corrélation ≠ cause).
- [ ] Calcul côté serveur dans un service pur, testé.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/journal/`, `frontend/src/app/pages/journal.page.ts`

---

### [POL-029] Tests d'intégration avec une vraie base

**Compétences :** `tests & qualité` `base de données`

**User Story**
> En tant que **équipe**, je veux tester les requêtes et les migrations sur PostgreSQL, afin de détecter les erreurs SQL avant la production.

**Critères d'acceptation**
- [ ] Testcontainers PostgreSQL ; migrations Flyway appliquées sur une base vierge.
- [ ] Tests des repositories et d'un parcours complet (`@SpringBootTest`) : profil → allergies → risque.

**Fichiers concernés :** `backend/src/test/java/fr/pollen/`

---

### [POL-030] Tests du front

**Compétences :** `tests & qualité` `frontend`

**User Story**
> En tant que **équipe**, je veux des tests automatiques sur les composants, afin de modifier l'interface sans crainte.

**Critères d'acceptation**
- [ ] Outil de test installé (Jest ou Vitest) avec `npm test`.
- [ ] Tests de `RiskBadgeComponent`, `ApiService` (bascule sur les données factices) et de la page Mes allergies.

**Fichiers concernés :** `frontend/`

---

### [POL-031] Accessibilité (RGAA)

**Compétences :** `ux/ui` `frontend`

**User Story**
> En tant que **personne malvoyante**, je veux utiliser Pollen au clavier et avec un lecteur d'écran, afin d'accéder à la même information.

**Critères d'acceptation**
- [ ] Audit Lighthouse accessibilité ≥ 95 sur toutes les pages.
- [ ] Le niveau n'est jamais porté par la couleur seule.
- [ ] Titres hiérarchisés, focus visible, formulaires étiquetés.

**Fichiers concernés :** `frontend/src/`

---

### [POL-032] Carte des niveaux par commune

**Compétences :** `géomatique` `frontend`

**User Story**
> En tant que **visiteur**, je veux voir sur une carte le niveau du jour autour de chez moi, afin de préparer un déplacement.

**Critères d'acceptation**
- [ ] Carte Leaflet / OpenStreetMap avec un point coloré par commune suivie.
- [ ] Sélecteur de pollen.
- [ ] Clic sur une commune → page de la commune.

**Fichiers concernés :** `frontend/src/app/pages/map.page.ts` (à créer)

---

### [POL-033] Application installable (PWA)

**Compétences :** `mobile` `frontend`

**User Story**
> En tant que **personne allergique**, je veux installer Pollen sur l'écran d'accueil de mon téléphone, afin d'y accéder en un geste.

**Critères d'acceptation**
- [ ] Manifest, icônes, service worker Angular.
- [ ] Le dernier risque consulté reste visible hors connexion, avec sa date.

**Fichiers concernés :** `frontend/`
**💡 Indices :** `ng add @angular/pwa`.

---

### [POL-035] Télécharger mes données (RGPD)

**Compétences :** `backend` `cybersécurité`
**Dépend de :** POL-015

**User Story**
> En tant que **personne allergique**, je veux récupérer toutes mes données, afin d'exercer mon droit à la portabilité.

**Critères d'acceptation**
- [ ] `GET /api/me/export` : fichier JSON avec profil, allergies, journal, consentements.
- [ ] Bouton dans le profil.

**Fichiers concernés :** `MeController.java`

---

### [POL-036] Supprimer mon compte

**Compétences :** `backend` `cybersécurité`
**Dépend de :** POL-010

**User Story**
> En tant que **personne allergique**, je veux supprimer mon compte et toutes mes données, afin d'exercer mon droit à l'effacement.

**Critères d'acceptation**
- [ ] `DELETE /api/me` après confirmation du mot de passe : suppression immédiate et définitive (cascade).
- [ ] E-mail de confirmation.
- [ ] Test vérifiant qu'aucune ligne liée ne subsiste.

**Fichiers concernés :** `MeController.java`

---

### [POL-037] Préférences d'alerte et désabonnement

**Compétences :** `backend` `frontend`
**Dépend de :** POL-012

**User Story**
> En tant que **personne allergique**, je veux choisir l'heure de mes alertes et me désabonner en un clic, afin de garder le contrôle.

**Critères d'acceptation**
- [ ] Heure d'envoi au choix (veille 18 h ou matin 7 h).
- [ ] Lien de désabonnement signé dans chaque e-mail, sans connexion.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/alerts/`

---

### [POL-039] Le vent disperse les pollens

**Compétences :** `backend` `data` `analyse fonctionnelle`
**Dépend de :** POL-004

**User Story**
> En tant que **personne allergique**, je veux que le vent soit pris en compte, afin que mon risque reflète une journée sèche et venteuse.

**Critères d'acceptation**
- [ ] Étude documentée (wiki) de l'effet du vent sur l'exposition, avec sources.
- [ ] Nouvelle règle R-11 ajoutée au cahier des charges si l'étude la justifie, implémentée et testée.

**Fichiers concernés :** `RiskCalculator.java`, wiki

---

### [POL-046] Analyse d'impact sur la protection des données

**Compétences :** `analyse fonctionnelle` `cybersécurité` `documentation`

**User Story**
> En tant que **responsable du projet**, je veux une analyse d'impact (AIPD) du journal des symptômes, afin de traiter des données de santé en conformité avec le RGPD.

**Critères d'acceptation**
- [ ] AIPD rédigée avec le modèle de la CNIL (outil PIA) : finalités, données, risques, mesures.
- [ ] Registre des traitements et mentions d'information rédigés.
- [ ] Points bloquants remontés en tickets.

**Fichiers concernés :** wiki, page RGPD (à créer)

---

## 🔴 Avancé

### [POL-034] Notifications push

**Compétences :** `mobile` `backend`
**Dépend de :** POL-033

**User Story**
> En tant que **personne allergique**, je veux recevoir une notification sur mon téléphone plutôt qu'un e-mail, afin de la voir à temps.

**Critères d'acceptation**
- [ ] Web Push (clés VAPID) : abonnement depuis la PWA, envoi depuis le backend.
- [ ] Choix du canal (e-mail, push, les deux).

**Fichiers concernés :** `backend/src/main/java/fr/pollen/alerts/`, `frontend/`

---

### [POL-038] Client TypeScript généré depuis l'OpenAPI

**Compétences :** `frontend` `devops`
**Dépend de :** POL-040

**User Story**
> En tant que **équipe**, je veux que les types du front soient toujours ceux de l'API, afin de supprimer les erreurs de format.

**Critères d'acceptation**
- [ ] Génération du client depuis `/v3/api-docs` (openapi-generator ou équivalent) dans un script npm.
- [ ] `core/models.ts` remplacé par les types générés.
- [ ] La CI échoue si le client généré n'est pas à jour.

**Fichiers concernés :** `frontend/src/app/core/`

---

### [POL-040] Intégration continue GitHub Actions

**Compétences :** `devops` `tests & qualité`

**User Story**
> En tant que **équipe**, je veux que chaque Pull Request soit compilée et testée, afin de ne jamais casser `main`.

**Critères d'acceptation**
- [ ] Workflow `ci.yml` : `mvn verify` (Java 21) et `ng build` (Node 20), en parallèle, avec cache.
- [ ] Statut requis pour fusionner (règle de protection de `main`, à demander aux mainteneurs).

**Fichiers concernés :** `.github/workflows/ci.yml` (à créer)

---

### [POL-041] Cache et quotas des appels Open-Meteo

**Compétences :** `architecture` `backend`
**Dépend de :** POL-013

**User Story**
> En tant que **équipe**, je veux ne jamais dépasser les limites de l'API gratuite, afin que le service ne soit pas coupé.

**Critères d'acceptation**
- [ ] Regroupement des communes proches (même maille de 0,1°) en un seul appel.
- [ ] Compteur d'appels journalier et arrêt propre avant la limite (règle R-07).
- [ ] Métriques exposées.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/integration/`

---

### [POL-042] Chiffrer les données de santé

**Compétences :** `cybersécurité` `base de données`
**Dépend de :** POL-015

**User Story**
> En tant que **personne allergique**, je veux que mon journal soit chiffré, afin qu'une fuite de la base ne révèle pas ma santé.

**Critères d'acceptation**
- [ ] Chiffrement applicatif (AES-GCM) des champs du journal, clé hors de la base (variable d'environnement ou coffre).
- [ ] Rotation de clé documentée et testée.
- [ ] Les recherches n'ont jamais besoin du contenu en clair.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/journal/`

---

### [POL-043] Déploiement dans le cloud

**Compétences :** `cloud` `devops`
**Dépend de :** POL-040

**User Story**
> En tant que **équipe**, je veux une version en ligne mise à jour à chaque fusion, afin de faire tester de vraies personnes.

**Critères d'acceptation**
- [ ] Images Docker publiées sur GitHub Container Registry.
- [ ] Déploiement sur un hébergeur (au choix de l'équipe, en Europe), base managée, HTTPS.
- [ ] Secrets dans le gestionnaire de l'hébergeur, jamais dans le dépôt.

**Fichiers concernés :** `.github/workflows/deploy.yml` (à créer)

---

### [POL-044] Observabilité

**Compétences :** `devops` `cloud`

**User Story**
> En tant que **équipe**, je veux suivre la santé du service, afin de réagir avant les utilisateurs.

**Critères d'acceptation**
- [ ] Micrometer + endpoint Prometheus ; métriques métier (alertes envoyées, imports réussis / échoués).
- [ ] Tableau de bord Grafana fourni en JSON dans le dépôt.
- [ ] Journaux structurés (JSON) en production.

**Fichiers concernés :** `backend/`

---

### [POL-045] Prévision personnalisée explicable

**Compétences :** `ia` `data`
**Dépend de :** POL-028

**User Story**
> En tant que **personne allergique**, je veux que Pollen apprenne de mon journal quels pollens me gênent vraiment, afin d'avoir des alertes plus justes.

**Critères d'acceptation**
- [ ] Modèle simple et explicable (régression logistique) entraîné uniquement sur les données de la personne, avec son accord (R-09).
- [ ] La suggestion « Vous semblez réagir surtout aux graminées » est proposée, jamais appliquée sans validation.
- [ ] Évaluation documentée ; aucune donnée envoyée à un service externe.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/journal/`

---

### [POL-047] Envoi des alertes à grande échelle

**Compétences :** `architecture` `backend`
**Dépend de :** POL-012

**User Story**
> En tant que **équipe**, je veux envoyer 100 000 alertes en quelques minutes, afin de tenir la croissance.

**Critères d'acceptation**
- [ ] Calcul du risque par lots et par commune (une fois par commune et par combinaison d'allergies).
- [ ] File d'envoi avec reprise sur erreur et limitation du débit SMTP.
- [ ] Test de charge documenté.

**Fichiers concernés :** `backend/src/main/java/fr/pollen/alerts/`

---

### [POL-048] Application mobile

**Compétences :** `mobile`
**Dépend de :** POL-026

**User Story**
> En tant que **personne allergique**, je veux une vraie application Android et iOS, afin d'avoir un widget du risque du jour.

**Critères d'acceptation**
- [ ] Application Capacitor réutilisant le front Angular.
- [ ] Widget « risque du jour » sur Android au minimum.
- [ ] Publication en test interne (TestFlight / Play Console interne).

**Fichiers concernés :** `mobile/` (à créer)

---

### [POL-049] Valider les seuils face aux comptes réels

**Compétences :** `data` `analyse fonctionnelle`

**User Story**
> En tant que **équipe**, je veux vérifier que nos seuils correspondent aux comptes polliniques réels, afin d'être fiables.

**Critères d'acceptation**
- [ ] Comparaison des prévisions CAMS avec des comptes polliniques publiés (RNSA ou réseaux régionaux) sur une saison.
- [ ] Rapport dans le wiki : écarts par pollen, proposition de nouveaux seuils pour R-01.

**Fichiers concernés :** `analysis/` (à créer), wiki

---

### [POL-050] Durcir la sécurité de l'API

**Compétences :** `cybersécurité`
**Dépend de :** POL-040

**User Story**
> En tant que **équipe**, je veux une API résistante aux attaques courantes, afin de protéger les comptes.

**Critères d'acceptation**
- [ ] En-têtes de sécurité, limitation du nombre de tentatives de connexion, journalisation des échecs.
- [ ] Scan OWASP ZAP en CI sans alerte haute.
- [ ] Dépendances vérifiées (Dependabot ou OWASP Dependency-Check).

**Fichiers concernés :** `backend/src/main/java/fr/pollen/security/`, `.github/workflows/`

---
