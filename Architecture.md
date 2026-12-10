# Architecture technique — Pollen

## 1. Vue d'ensemble

```
Angular (4200) ──/api──▶ Spring Boot (8080) ──JPA──▶ PostgreSQL (5432)
                               │
                               └──(POL-011)──▶ Open-Meteo Air Quality + Forecast
```

En développement, Angular relaie `/api` vers le backend (`proxy.conf.json`, ou `proxy.docker.json` dans Docker).

## 2. Arborescence

```
backend/src/main/java/fr/pollen/
  domain/          règles pures : Taxon (seuils R-01), Sensitivity (R-02), RiskCalculator, RiskLevel
  model/           entités JPA : Commune, AppUser, UserAllergy, PollenObservation, WeatherObservation
  repository/      Spring Data JPA
  service/         ConditionsService (assemble un jour), RiskService, CurrentUserService, DemoDataSeeder
  integration/     OpenMeteoPollenClient (POL-011)
  web/             contrôleurs REST et DTO (records)
backend/src/main/resources/db/migration/   migrations Flyway (V1 schéma, V2 communes)
frontend/src/app/
  core/            modèles, ApiService (bascule sur données factices), mock-data
  components/      RiskBadgeComponent
  pages/           home, commune, dashboard, profile, journal
```

## 3. Modèle de données

```
commune (insee_code UNIQUE, name, postal_code, latitude, longitude)
   ▲                ▲                       ▲
   │                │                       │
app_user ──< user_allergy (taxon, sensitivity)   pollen_observation (day, taxon, concentration)
(email, display_name, alert_threshold)           weather_observation (day, ozone_max, rain_mm, wind_max_kmh)
```

- `pollen_observation` : une ligne par commune, jour et pollen (`UNIQUE (commune_id, day, taxon)`).
- Les énumérations (`taxon`, `sensitivity`) sont stockées en texte (`@Enumerated(STRING)`).

## 4. API REST

| Méthode | Route | Description |
|---|---|---|
| GET | `/actuator/health` | état de l'API |
| GET | `/api/communes?q=lyo` | recherche (10 résultats, 2 caractères min.) |
| GET | `/api/communes/{insee}` | une commune |
| GET | `/api/communes/{insee}/pollens?days=4` | niveau de chaque pollen, de 1 à 4 jours |
| GET | `/api/me` | profil de la personne connectée |
| PUT | `/api/me/allergies` | remplace les allergies `[{"taxon": "GRAMINEES", "sensitivity": "FORTE"}]` |
| GET | `/api/me/risk?days=4` | risque personnel jour par jour, avec raisons |
| GET | `/api/me/journal` | journal des symptômes (POL-015) — 501 pour l'instant |

Documentation interactive : `/swagger-ui.html`. Les erreurs suivent le format *Problem Details* (RFC 9457).

Exemple `/api/me/risk?days=1` :

```json
[{"date": "2026-04-20", "level": 4, "label": "Élevé", "mainTaxon": "GRAMINEES", "mainTaxonLabel": "Graminées",
  "reasons": ["Graminées : 42 grains/m³, niveau 4 compte tenu de votre sensibilité."]}]
```

## 5. Calcul du risque

`RiskCalculator.assess(DailyConditions, Map<Taxon, Sensitivity>)` applique les règles R-01 à R-05 dans l'ordre et renvoie un `RiskAssessment` (niveau, pollen principal, raisons). C'est une classe **pure** : testez-la sans Spring (`RiskCalculatorTest`).

## 6. Configuration

| Variable | Défaut | Rôle |
|---|---|---|
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/pollen` | base |
| `DATABASE_USER` / `DATABASE_PASSWORD` | `pollen` / `pollen` | identifiants |
| `SPRING_PROFILES_ACTIVE` | `demo` | `demo` injecte les données factices au premier démarrage |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:4200` | origines autorisées |

## 7. Tests

- `RiskCalculatorTest` : règles métier, sans Spring.
- `CommuneControllerTest` : `@WebMvcTest` + MockMvc, dépendances simulées.
- Un test lié à un ticket non fait est marqué `@Disabled("POL-0XX")`.
