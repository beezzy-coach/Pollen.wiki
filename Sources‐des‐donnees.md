# Sources des données — Pollen

> ⚠️ À lire **avant** tout ticket d'intégration (POL-011, POL-013, POL-041).

## 1. Open-Meteo — Air Quality API

- URL : `https://air-quality-api.open-meteo.com/v1/air-quality`
- Données : prévisions **Copernicus Atmosphere Monitoring Service (CAMS)**, Europe, maille ~10 km, 4 jours.
- Variables horaires utilisées : `alder_pollen`, `birch_pollen`, `grass_pollen`, `mugwort_pollen`, `olive_pollen`, `ragweed_pollen` (grains/m³), `ozone` (µg/m³).
- Pas de clé d'API pour un usage non commercial raisonnable ; respectez les limites publiées sur open-meteo.com.

Exemple :

```
https://air-quality-api.open-meteo.com/v1/air-quality?latitude=45.76&longitude=4.84
  &hourly=alder_pollen,birch_pollen,grass_pollen,mugwort_pollen,olive_pollen,ragweed_pollen,ozone
  &timezone=Europe%2FParis&forecast_days=4
```

## 2. Open-Meteo — Forecast API (météo)

- URL : `https://api.open-meteo.com/v1/forecast`
- Variables journalières : `precipitation_sum` (mm), `wind_speed_10m_max` (km/h).

## 3. API Géo (communes)

- URL : `https://geo.api.gouv.fr/communes?fields=nom,code,codesPostaux,centre&format=json`
- Licence Ouverte Etalab 2.0 (POL-014).

## 4. Obligations (règle R-07)

- **Attribution** : « Données pollens : Copernicus Atmosphere Monitoring Service, via Open-Meteo » sur chaque page affichant des pollens ; licence CC BY 4.0.
- **Sobriété** : au plus un appel par heure et par maille de 0,1° ; regrouper les communes proches (POL-041).
- **Honnêteté** : ce sont des **prévisions de modèle**, pas des comptes polliniques ; le dire sur la page Sources (POL-018).

## 5. Données personnelles

Les données de santé du journal (R-08) ne quittent **jamais** l'API Pollen : aucun envoi à Open-Meteo, à un outil d'analyse ou à un service d'IA.
