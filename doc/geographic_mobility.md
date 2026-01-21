# Introducing Geographic Mobility in Destinie-2

## Table of Contents

1. [Overview](#overview)
2. [Current State of Geographic Modeling](#current-state-of-geographic-modeling)
3. [Why Geographic Mobility Matters](#why-geographic-mobility-matters)
4. [Design Considerations](#design-considerations)
5. [Data Structure Extensions](#data-structure-extensions)
6. [Geographic Zone Definition](#geographic-zone-definition)
7. [Mobility Model Specification](#mobility-model-specification)
8. [Household Coordination](#household-coordination)
9. [Integration with Existing Modules](#integration-with-existing-modules)
10. [Calibration Strategy](#calibration-strategy)
11. [Implementation Roadmap](#implementation-roadmap)
12. [Example Code Snippets](#example-code-snippets)

---

## Overview

This document outlines a comprehensive approach to introducing geographic mobility for individuals and households in the Destinie-2 microsimulation model. Geographic mobility refers to internal migration within France—the movement of people between different geographic regions (e.g., from rural areas to urban centers, or between regions).

The implementation aims to:
- Model realistic residential mobility patterns by age, household structure, and socioeconomic status
- Coordinate household moves (families migrate together)
- Integrate with the labor market module (job-related mobility)
- Enable regional analysis of pension system impacts

---

## Current State of Geographic Modeling

### Existing Migration Module

Destinie-2 currently includes an **international migration module** (`/src/Migration.h` and `/src/Migration.cpp`) that handles:

- **Emigration**: Outflows of residents leaving France (ages 18-26 primarily)
- **Immigration**: Inflows of new residents entering France (adults and children)
- **`neFrance` indicator**: Binary flag for born in France vs. abroad

### Limitations

The current model does **not** track:
- Internal residential location within France
- Interregional mobility
- Urban/rural dynamics
- Regional labor market effects
- Regional cost-of-living differentials

---

## Why Geographic Mobility Matters

### For Pension Policy Analysis

1. **Regional Disparities**: Employment rates, wages, and career patterns vary significantly across French regions
2. **Cost of Living**: Pension adequacy differs by region (Paris vs. rural areas)
3. **Survivor Benefits**: Family proximity affects caregiving and survivor pension claiming
4. **Public Sector Distribution**: Civil servants have different geographic distributions

### Key Facts About French Internal Migration

- ~10% of the French population changes residence annually
- ~3% move between departments
- Peak mobility ages: 20-35 (education, employment, family formation)
- Families with children are less mobile than singles
- Retirement triggers significant mobility (return migration, amenity migration)

---

## Design Considerations

### Design Principles

1. **Parsimony**: Minimize the number of geographic zones while capturing key dynamics
2. **Consistency**: Coordinate household members' locations
3. **Modularity**: Geographic module should be independent and optional
4. **Calibration**: Match observed mobility patterns and regional populations
5. **Backward Compatibility**: Non-geographic simulations should continue to work

### Key Decisions

| Decision | Recommended Approach | Rationale |
|----------|---------------------|-----------|
| Geographic granularity | ZEAT (8 zones) or Regions (13) | Balance detail vs. complexity |
| Time resolution | Annual mobility | Consistent with demographic module |
| Household treatment | Family-level mobility with individual probability | Reflects actual migration patterns |
| Labor market link | Employment status influences mobility | Job changes trigger moves |

---

## Data Structure Extensions

### Individual-Level Additions to `Indiv` Class

```cpp
// In /src/Indiv.h

class Indiv {
    // ... existing fields ...

    // Geographic mobility additions
    int zone_residence;                    // Current geographic zone (1-13 for regions)
    int zone_naissance;                    // Zone of birth
    int zone_residence_init[AGE_MAX];      // Residence history by age (optional, for detailed analysis)
    int annee_derniere_mobilite;           // Year of last residential move

    // Methods
    int getZone(int t) const;              // Get zone at year t
    bool hasMovedRecently(int t, int years) const;  // Moved within last n years
};
```

### Household-Level Structure (New)

```cpp
// New file: /src/Menage.h

struct Menage {
    int id;                                // Household identifier
    int personne_ref;                      // Reference person ID
    int zone_residence;                    // Household's current zone
    vector<int> membres;                   // IDs of household members

    // Methods
    int taille() const;                    // Household size
    bool hasEnfants(int t) const;          // Has dependent children
    double revenuTotal(int t) const;       // Total household income
};
```

### Zone Definition Structure

```cpp
// New file: /src/Zones.h

enum ZoneType {
    ILE_DE_FRANCE = 1,
    CENTRE_VAL_DE_LOIRE = 2,
    BOURGOGNE_FRANCHE_COMTE = 3,
    NORMANDIE = 4,
    HAUTS_DE_FRANCE = 5,
    GRAND_EST = 6,
    PAYS_DE_LA_LOIRE = 7,
    BRETAGNE = 8,
    NOUVELLE_AQUITAINE = 9,
    OCCITANIE = 10,
    AUVERGNE_RHONE_ALPES = 11,
    PROVENCE_ALPES_COTE_AZUR = 12,
    CORSE = 13
};

// Alternative: Simplified urban/rural classification
enum ZoneTypeSimple {
    ILE_DE_FRANCE = 1,         // Paris region
    GRANDES_METROPOLES = 2,    // Lyon, Marseille, Toulouse, etc.
    VILLES_MOYENNES = 3,       // Medium cities
    RURAL = 4                  // Rural areas
};
```

---

## Geographic Zone Definition

### Option A: French Regions (13 zones)

The 13 administrative regions offer:
- Official statistics availability
- Policy relevance (regional councils)
- Sufficient detail for most analyses

### Option B: ZEAT Classification (8 zones)

Zones d'Études et d'Aménagement du Territoire:
1. Île-de-France
2. Bassin parisien
3. Nord
4. Est
5. Ouest
6. Sud-Ouest
7. Centre-Est
8. Méditerranée

### Option C: Urban/Rural Typology (4-5 zones)

Simpler classification based on:
1. Paris metropolitan area
2. Large metropolitan areas (>500k inhabitants)
3. Medium cities (50k-500k)
4. Small towns and rural areas

### Recommendation

**Start with Option C (Urban/Rural Typology)** for initial implementation, with the option to expand to regional detail. This captures the main mobility dynamics with minimal complexity.

---

## Mobility Model Specification

### Mobility Probability Model

The probability of moving for individual $i$ at time $t$ depends on:

$$P(move_{i,t}) = f(age_i, statut\_familial_i, statut\_emploi_i, diplome_i, zone\_actuelle_i, duree\_residence_i)$$

### Logistic Regression Specification

```
logit(P_move) = β₀
              + β₁ × age + β₂ × age²
              + β₃ × marie + β₄ × nb_enfants
              + β₅ × chomeur + β₆ × nouvel_emploi
              + β₇ × diplome_sup
              + β₈ × duree_residence
              + β₉ × zone_origin
              + ε
```

### Age-Specific Mobility Rates (Calibration Targets)

| Age Group | Annual Mobility Rate |
|-----------|---------------------|
| 18-24 | 15-20% |
| 25-34 | 10-15% |
| 35-44 | 6-8% |
| 45-54 | 4-5% |
| 55-64 | 3-4% |
| 65+ (retirement) | 4-6% |

### Destination Choice Model

Once the decision to move is made, destination zone is chosen via a multinomial logit:

$$P(dest=j | move) = \frac{exp(V_j)}{\sum_k exp(V_k)}$$

Where $V_j$ includes:
- Distance/accessibility from origin
- Employment opportunities in zone $j$
- Housing costs in zone $j$
- Presence of family in zone $j$
- Zone-specific attractiveness

---

## Household Coordination

### Principle: Families Move Together

When modeling household mobility:

1. **Identify the Decision Maker**: Usually the reference person or the higher-earning spouse
2. **Joint Decision**: Couples decide jointly (model at couple level)
3. **Dependent Members Follow**: Children and dependent adults follow the household head

### Implementation Algorithm

```cpp
void mobilite_menage(int t) {
    // Step 1: Identify households at time t
    vector<Menage> menages = construire_menages(t);

    // Step 2: Calculate mobility probability for each household
    for (auto& men : menages) {
        double prob_move = calc_prob_mobilite_menage(men, t);

        // Step 3: Draw mobility event
        if (alea() < prob_move) {
            // Step 4: Choose destination
            int dest = choisir_destination(men, t);

            // Step 5: Move all household members
            for (int id : men.membres) {
                pop[id].zone_residence = dest;
                pop[id].annee_derniere_mobilite = t;
            }
        }
    }
}
```

### Household Formation Events and Mobility

| Event | Mobility Implication |
|-------|---------------------|
| Marriage/Union | One partner moves to the other's location (choice model) |
| Separation/Divorce | One partner must find new residence |
| Children leaving home | Young adults establish independent residence |
| Retirement | Potential return migration or amenity moves |
| Widowhood | Potential move closer to family |

---

## Integration with Existing Modules

### Integration with Demographic Module

Modify `/src/Demographie.cpp` to include mobility in the annual event sequence:

```cpp
for(int t : range(AN_BASE+1, max_sim)) {
    mortalite(t, ...);           // Deaths
    migrant(t);                  // International migration
    mobilite_interne(t);         // NEW: Internal geographic mobility
    separation(t);               // Divorces/separations
    mise_en_couple(t);           // Marriages/partnerships
    naissance(t, ...);           // Births
}
```

### Integration with Labor Market Module

Geographic mobility should interact with employment transitions:

1. **Job Loss → Increased Mobility**: Unemployed individuals more likely to move for work
2. **Job Offer → Triggered Mobility**: New employment in different zone triggers move
3. **Regional Unemployment Rates**: Affect both mobility and labor market transitions

```cpp
void destinieTransMdt_Geo(int t) {
    for (Indiv& X : pop) {
        if (X.est_actif(t)) {
            // Calculate transition probabilities considering zone
            int zone = X.zone_residence;
            double taux_chomage_zone = M->chomage_zone[zone][t];

            // Adjust transition probabilities based on regional labor market
            // ...
        }
    }
}
```

### Integration with Salary Module

Regional wage differentials:

```cpp
double salaire_ajuste(Indiv& X, int t) {
    double salaire_base = X.salaires[X.age(t)];
    double coef_zone = M->coef_salaire_zone[X.zone_residence];
    return salaire_base * coef_zone;
}
```

---

## Calibration Strategy

### Data Sources for Calibration

1. **INSEE Recensement**: Annual mobility rates by age, region
2. **Enquête Emploi**: Employment-related mobility
3. **Fidéli**: Tax-based residence data
4. **Enquête Logement**: Housing-related mobility

### Calibration Targets

#### Stock Targets (Population Distribution)

| Zone | Population Share (%) |
|------|---------------------|
| Île-de-France | 18.2 |
| Grandes métropoles | 25.3 |
| Villes moyennes | 28.1 |
| Rural | 28.4 |

#### Flow Targets (Annual Mobility Matrix)

```
Origin\Destination | IDF  | Metro | Medium | Rural
-------------------|------|-------|--------|------
Île-de-France     | 97%  | 1.5%  | 1.0%   | 0.5%
Grandes métropoles| 0.8% | 96.5% | 1.7%   | 1.0%
Villes moyennes   | 0.5% | 1.2%  | 96.8%  | 1.5%
Rural             | 0.3% | 0.8%  | 1.2%   | 97.7%
```

### Calibration Method: Iterative Proportional Fitting

```cpp
void calibrer_mobilite(int t) {
    // Step 1: Calculate raw mobility probabilities
    // Step 2: Apply IPF to match marginal targets
    // Step 3: Adjust origin-destination matrix
    // Step 4: Apply tirage par tri for exact calibration
}
```

---

## Implementation Roadmap

### Phase 1: Data Structure Foundation
- [ ] Add geographic fields to `Indiv` class
- [ ] Create `Menage` structure for household identification
- [ ] Define zone enumeration and parameters
- [ ] Update input data with initial zone assignments

### Phase 2: Mobility Module Core
- [ ] Implement household identification function
- [ ] Implement mobility probability calculation
- [ ] Implement destination choice model
- [ ] Integrate into demographic simulation loop

### Phase 3: Labor Market Integration
- [ ] Add regional labor market parameters
- [ ] Modify transition equations for regional effects
- [ ] Implement job-related mobility triggers

### Phase 4: Calibration and Validation
- [ ] Load external calibration targets
- [ ] Implement calibrated sampling for mobility
- [ ] Validate against observed mobility patterns
- [ ] Sensitivity analysis

### Phase 5: Output and Analysis
- [ ] Add zone variables to output tables
- [ ] Create regional aggregation functions
- [ ] Document regional indicators

---

## Example Code Snippets

### Mobility Probability Function

```cpp
// In new file: /src/Mobilite.h

double prob_mobilite_individu(const Indiv& X, int t) {
    int age = X.age(t);

    // Base probability by age (logistic curve)
    double logit = -2.5;

    // Age effect (peak at 25-30)
    logit += -0.05 * age + 0.001 * age * age;

    // Family status
    if (X.matri[age] == MARIE) logit -= 0.5;
    int nb_enf = X.NbEnfC(t, 18);
    logit -= 0.3 * nb_enf;

    // Employment status
    if (in(X.statuts[age], Statuts_CHO)) logit += 0.8;

    // Education (higher education = more mobile)
    if (X.findet >= 20) logit += 0.3;

    // Duration in current zone
    int duree = t - X.annee_derniere_mobilite;
    logit -= 0.1 * min(duree, 10);

    return 1.0 / (1.0 + exp(-logit));
}
```

### Household Mobility Function

```cpp
// Coordinate household mobility
void mobilite_interne(int t) {
    // Build household structure
    map<int, vector<int>> menages = construire_menages(t);

    // For each household
    for (auto& [pers_ref, membres] : menages) {
        Indiv& chef = pop[pers_ref];

        // Calculate household mobility probability
        double prob = prob_mobilite_menage(chef, membres, t);

        // Draw mobility event (calibrated sampling)
        if (tirage_uniforme() < prob) {
            // Choose destination zone
            int origine = chef.zone_residence;
            int destination = choisir_zone_destination(chef, origine, t);

            // Move all household members
            for (int id : membres) {
                pop[id].zone_residence = destination;
                pop[id].annee_derniere_mobilite = t;
            }
        }
    }

    // Calibrate to match target mobility rates
    calibrer_flux_mobilite(t);
}
```

### Destination Choice Model

```cpp
int choisir_zone_destination(const Indiv& X, int origine, int t) {
    vector<double> utilites(NB_ZONES, 0.0);

    for (int j = 0; j < NB_ZONES; j++) {
        if (j == origine) continue;

        // Distance disutility
        utilites[j] -= M->distance_zones[origine][j] * 0.1;

        // Employment attractiveness
        utilites[j] += M->emploi_zone[j][t] * 0.5;

        // Housing cost
        utilites[j] -= M->cout_logement_zone[j][t] * 0.3;

        // Family presence (if applicable)
        if (X.a_famille_dans_zone(j)) utilites[j] += 1.0;
    }

    // Multinomial logit choice
    return tirage_multinomial(utilites);
}
```

### R Interface Function

```cpp
// In /src/Destinie.h or new file

// [[Rcpp::export]]
void destinieMobilite(Environment envSim) {
    auto S = SimulGeo(envSim);  // Extended simulation object

    for (int t = AN_BASE + 1; t <= AN_MAX; t++) {
        // Household identification
        S.construire_menages(t);

        // Internal mobility simulation
        S.mobilite_interne(t);

        // Update regional aggregates
        S.update_pop_zones(t);
    }
}
```

---

## Appendix: Parameter Tables

### A.1 Age-Specific Mobility Coefficients

| Age | Coefficient |
|-----|-------------|
| 18-24 | 1.5 |
| 25-29 | 1.8 |
| 30-34 | 1.2 |
| 35-44 | 0.8 |
| 45-54 | 0.6 |
| 55-59 | 0.5 |
| 60-64 | 0.7 |
| 65+ | 0.6 |

### A.2 Family Status Coefficients

| Status | Coefficient |
|--------|-------------|
| Single | Reference (0) |
| Married, no children | -0.3 |
| Married, 1 child | -0.6 |
| Married, 2+ children | -0.9 |
| Separated/Divorced | +0.4 |
| Widowed | +0.2 |

### A.3 Employment Status Coefficients

| Status | Coefficient |
|--------|-------------|
| Employed (stable) | Reference (0) |
| New job (<1 year) | +0.8 |
| Unemployed | +0.6 |
| Inactive | -0.2 |
| Retired | +0.3 |

---

## References

1. INSEE (2021). "La mobilité résidentielle en France"
2. Gobillon, L. (2001). "Emploi, logement et mobilité résidentielle"
3. Détang-Dessendre, C. & Piguet, V. (2016). "Campagnes contemporaines"
4. Bonvalet, C. & Brun, J. (2002). "État des lieux des recherches sur la mobilité résidentielle en France"

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01 | Claude | Initial document |
