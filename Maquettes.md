# Maquettes — Pollen

> Maquettes texte, à transformer en vraies maquettes par l'équipe.

## 1. Accueil

```
┌────────────────────────────────────────────────────────────┐
│ 🌼 Pollen                Mon risque  Mes allergies  Journal │
├────────────────────────────────────────────────────────────┤
│              Allergique aux pollens ?                      │
│   Pollen croise les pollens, la pluie et l'ozone…          │
│              [ Voir mon risque du jour ]                   │
│ ┌────────────────────────────────────────────────────────┐ │
│ │ Les pollens dans ma commune                            │ │
│ │ [ ex. Lyon                ]                            │ │
│ │  Lyon (69001)                                          │ │
│ └────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────┘
```

## 2. Tableau de bord (« Mon risque »)

```
Bonjour Inès 👋
┌──────────────────────────────────────────┐
│          Aujourd'hui à Lyon              │
│            ( 4 · Élevé )                 │
│ • Graminées : 42 grains/m³, niveau 4…    │
│ • Pic d'ozone : … (POL-003)              │
│ Conseils : aérez avant 8 h… (POL-009)    │
└──────────────────────────────────────────┘
Les prochains jours
┌────────────┐ ┌────────────┐ ┌────────────┐
│ Demain     │ │ Mercredi   │ │ Jeudi      │
│ (5 · Très  │ │ (3 · Moyen)│ │ (4 · Élevé)│
│  élevé)    │ │ Graminées  │ │ Graminées  │
└────────────┘ └────────────┘ └────────────┘
```

## 3. Pollens d'une commune

```
Pollens à Lyon
Pollen      | Aujourd'hui   | Demain        | mer. 22 | jeu. 23
Graminées   | (3) 42 g/m³   | (4) 55 g/m³   | …       | …
Bouleau     | (2) 12 g/m³   | …
…
Légende : 0 Nul · 1 Très faible · … (POL-006)
```

## 4. Mes allergies

```
Commune : Lyon   [changer] (POL-007)
☑ Graminées      [Forte ▾]
☑ Bouleau        [Moyenne ▾]
☐ Ambroisie      [Moyenne ▾] (grisé)
…
[ Enregistrer ]
Seuil d'alerte : [3 ▾]  Heure : [la veille à 18 h ▾] (POL-020, POL-037)
```

## 5. Journal (POL-016)

```
Comment ça va aujourd'hui ?
Nez     😀 ─────●───── 😫
Yeux    😀 ──●──────── 😫
Souffle 😀 ●────────── 😫
14 derniers jours : ▁▂▅▇▅▃▂▁▁▃▅▆▄▂
```

## Arbre de composants

```
AppComponent (en-tête, bandeau données factices, pied de page)
├── HomePage (recherche de commune)
├── CommunePage (tableau pollens × jours) ── RiskBadgeComponent
├── DashboardPage (risque du jour + 3 jours) ── RiskBadgeComponent
├── ProfilePage (allergies, sensibilité)
└── JournalPage (POL-016)
```
