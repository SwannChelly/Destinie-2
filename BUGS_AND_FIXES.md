# Destinie-2 Bug Documentation

This document describes bugs identified in the Destinie-2 codebase along with suggested fixes.

---

## Table of Contents

1. [C++ Bugs](#c-bugs)
   - [Array Out-of-Bounds Issues](#array-out-of-bounds-issues)
   - [Division by Zero Issues](#division-by-zero-issues)
   - [Unvalidated Array Access](#unvalidated-array-access)
2. [R Bugs](#r-bugs)
   - [Critical Runtime Errors](#critical-runtime-errors)
   - [Logic Errors](#logic-errors)
   - [Cross-Platform Compatibility](#cross-platform-compatibility)
3. [Summary](#summary)

---

## C++ Bugs

### Array Out-of-Bounds Issues

#### Bug 1: Out-of-bounds array access with `X.ageMax+1` in loops

**File:** `src/Salaires.cpp`
**Lines:** 20, 46, 80, 144, 169
**Severity:** HIGH

**Description:**
The code iterates through arrays using `X.ageMax+1` as the upper bound, but the arrays `statuts` and `salaires` are defined with size `AGE_MAX (128)` in `Indiv.h`. If `X.ageMax >= 127`, accessing index `X.ageMax` will exceed array bounds.

**Problematic Code:**
```cpp
for(int age : range(0,X.ageMax+1)) {
    // Accessing X.salaires[age] and X.statuts[age]
}
```

**Fix:**
```cpp
for(int age : range(0, min(X.ageMax+1, AGE_MAX))) {
    // Access arrays with bounds checking
}
```

---

#### Bug 2: Out-of-bounds array access in `est_decede()`

**File:** `src/Indiv.cpp`
**Line:** 85
**Severity:** HIGH

**Description:**
Direct access to `statuts[ageMax+1]` can exceed bounds. If `ageMax = 127`, then `ageMax+1 = 128`, which is out of bounds for the `statuts` array of size `AGE_MAX (128)`.

**Problematic Code:**
```cpp
bool Indiv::est_decede(int t) const {
  return (t >= anaiss%1900 + ageMax + 1 && statuts[ageMax+1]==0);
}
```

**Fix:**
```cpp
bool Indiv::est_decede(int t) const {
  if (ageMax + 1 >= AGE_MAX) return false;  // Bounds check
  return (t >= anaiss%1900 + ageMax + 1 && statuts[ageMax+1]==0);
}
```

---

#### Bug 3: No bounds check in `multinomiale()` while loop

**File:** `src/Transitions.cpp`
**Lines:** 77-82
**Severity:** CRITICAL

**Description:**
The while loop increments `i` by 2 without checking if `i` exceeds the vector bounds. If the loop condition remains true until `i` exceeds the vector size, `vect[i]` triggers undefined behavior.

**Problematic Code:**
```cpp
double multinomiale(double alea, const vector<double>& vect) {
    int i = 1;
    while(vect[i] < alea)  i+=2;  // NO BOUNDS CHECK!
    return vect[i-1];
}
```

**Fix:**
```cpp
double multinomiale(double alea, const vector<double>& vect) {
    int i = 1;
    while(i < (int)vect.size() && vect[i] < alea)  i+=2;
    return (i > 0 && i - 1 < (int)vect.size()) ? vect[i-1] : 0;
}
```

---

#### Bug 4: Off-by-one error in bounds assertion

**File:** `src/Destinie.cpp`
**Lines:** 297-312
**Severity:** HIGH

**Description:**
The assertion checks `<= pop.size()` but valid indices are `0` to `pop.size()-1`. Index `pop.size()` is out of bounds.

**Problematic Code:**
```cpp
r_assert(X.conjoint[age] >= 0 && X.conjoint[age] <= int(pop.size()));
Indiv& Y = pop[X.conjoint[age]];
```

**Fix:**
```cpp
r_assert(X.conjoint[age] >= 0 && X.conjoint[age] < int(pop.size()));
Indiv& Y = pop[X.conjoint[age]];
```

---

#### Bug 5: Array out-of-bounds in child references

**File:** `src/Indiv.cpp`
**Lines:** 53-58
**Severity:** HIGH

**Description:**
If `enf[0]` (an individual ID) is 0 or exceeds `ech.anaiss` array size, this causes out-of-bounds access. Using `enf[0]-1` makes it even worse if `enf[0] == 0`.

**Problematic Code:**
```cpp
enf[0] = abs(fam.enf1[i_f]);
anaissEnf[0] = ech.anaiss[enf[0]-1];  // enf[0] used as array index
```

**Fix:**
```cpp
enf[0] = abs(fam.enf1[i_f]);
if (enf[0] > 0 && enf[0] <= (int)ech.anaiss.size()) {
    anaissEnf[0] = ech.anaiss[enf[0]-1];
} else {
    enf[0] = 0;  // Reset invalid ID
    anaissEnf[0] = 0;
}
```

---

#### Bug 6: Out-of-bounds in Transitions.cpp loop

**File:** `src/Transitions.cpp`
**Lines:** 107-108
**Severity:** HIGH

**Description:**
If `age >= AGE_MAX`, accessing `X.statuts[age]` is out of bounds.

**Problematic Code:**
```cpp
for(int a : range(0, age + 1)) {
    if(in(X.statuts[a], Statuts_occ)) {
```

**Fix:**
```cpp
for(int a : range(0, min(age + 1, AGE_MAX))) {
    if(in(X.statuts[a], Statuts_occ)) {
```

---

### Division by Zero Issues

#### Bug 7: Division by zero in `affn()` function

**File:** `src/OutilsBase.h`
**Line:** 90
**Severity:** HIGH

**Description:**
If `u[j+2] == u[j]`, the denominator is zero, causing division by zero.

**Problematic Code:**
```cpp
return u[j+1]+(u[j+3]-u[j+1])*(v-u[j])/(u[j+2]-u[j]);
```

**Fix:**
```cpp
double denom = u[j+2] - u[j];
if (denom == 0) return u[j+1];  // Handle edge case
return u[j+1] + (u[j+3]-u[j+1])*(v-u[j])/denom;
```

---

#### Bug 8: Division by zero in `LogLogist()` function

**File:** `src/OutilsBase.h`
**Line:** 256
**Severity:** HIGH

**Description:**
If `v1 == v2`, then `log(v1/v2) = log(1) = 0`, causing division by zero.

**Problematic Code:**
```cpp
double a = ( log(q1/(1-q1)) - log(q2/(1-q2)) ) / ( log(v1/v2) );
```

**Fix:**
```cpp
if (v1 == v2) return 0;  // Handle edge case
double a = ( log(q1/(1-q1)) - log(q2/(1-q2)) ) / ( log(v1/v2) );
```

---

#### Bug 9: Division by zero in `LogLogist()` exponent

**File:** `src/OutilsBase.h`
**Line:** 258
**Severity:** HIGH

**Description:**
If `a == 0` (from line 256), this causes division by zero in the exponent `1/a`.

**Problematic Code:**
```cpp
return pow(b*alea/(1-alea), 1/a);
```

**Fix:**
```cpp
if (a == 0) return 0;  // Handle edge case
return pow(b*alea/(1-alea), 1/a);
```

---

#### Bug 10: Division by zero in `partTx()` function

**File:** `src/OutilsBase.h`
**Line:** 293
**Severity:** HIGH

**Description:**
If `seuil2 == seuil1`, division by zero occurs.

**Problematic Code:**
```cpp
inline double partTx(double base, double seuil1, double seuil2) {
  if (base < seuil1) return 0;
  if (base < seuil2)
    return (base - seuil1)/(seuil2-seuil1);  // Division by zero possible
  return 1;
}
```

**Fix:**
```cpp
inline double partTx(double base, double seuil1, double seuil2) {
  if (seuil2 <= seuil1) return (base >= seuil1) ? 1.0 : 0.0;
  if (base < seuil1) return 0;
  if (base < seuil2)
    return (base - seuil1)/(seuil2-seuil1);
  return 1;
}
```

---

#### Bug 11: Division by zero in Retraite.cpp

**File:** `src/Retraite.cpp`
**Line:** 167
**Severity:** HIGH

**Description:**
If `partavtliq == 1`, division by zero occurs (`1 - partavtliq = 0`).

**Problematic Code:**
```cpp
if(partavtliq<1) {partAvtAnnulCoeffTemp = partAvtAnnulCoeffTemp/(1-partavtliq);}
```

**Fix:**
```cpp
if(partavtliq < 1.0 - 1e-10) {  // Add epsilon for floating point safety
    partAvtAnnulCoeffTemp = partAvtAnnulCoeffTemp/(1-partavtliq);
}
```

---

#### Bug 12: Division by zero in ratio calculation

**File:** `src/Retraite.cpp`
**Line:** 357
**Severity:** HIGH

**Description:**
If `rev_rg + rev_in == 0`, division by zero occurs.

**Problematic Code:**
```cpp
double ratio_rg = rev_rg / (rev_rg + rev_in);
```

**Fix:**
```cpp
double sum_rev = rev_rg + rev_in;
double ratio_rg = (sum_rev != 0) ? rev_rg / sum_rev : 0;
```

---

### Unvalidated Array Access

#### Bug 13: `X.Id` used as array index without validation

**File:** `src/Salaires.cpp`
**Lines:** 43-44, 48-49, 166-167, 171-172
**Severity:** CRITICAL

**Description:**
The `aleas` vector's third dimension is indexed by `X.Id`, which is an individual ID. If `X.Id >= pop.size()`, this causes out-of-bounds access. IDs start at 1, which could exceed vector bounds.

**Problematic Code:**
```cpp
double e1 = aleas[0][0][X.Id];
double e2 = aleas[0][1][X.Id];
```

**Fix:**
```cpp
if (X.Id >= 0 && X.Id < (int)aleas[0][0].size()) {
    double e1 = aleas[0][0][X.Id];
    double e2 = aleas[0][1][X.Id];
    // ... rest of code
}
```

---

#### Bug 14: Direct `pop[]` access without bounds check

**File:** `src/CotisationsTRI.cpp`
**Line:** 93
**Severity:** CRITICAL

**Description:**
No validation that `X.conjoint[age]` is within valid range `[0, pop.size())`.

**Problematic Code:**
```cpp
Indiv& Y = pop[X.conjoint[age]];
```

**Fix:**
```cpp
if (X.conjoint[age] >= 0 && X.conjoint[age] < (int)pop.size()) {
    Indiv& Y = pop[X.conjoint[age]];
    // ... rest of code
}
```

---

## R Bugs

### Critical Runtime Errors

#### Bug 15: Incorrect use of `ls()` function

**File:** `R/Outils.R`
**Line:** 47
**Severity:** CRITICAL

**Description:**
The `ls()` function lists objects in an environment, not columns in a data frame. This will cause incorrect behavior when called on a data frame object.

**Problematic Code:**
```r
vars <- paste0(ls(data), collapse = "|")
```

**Fix:**
```r
vars <- paste0(names(data), collapse = "|")
# or
vars <- paste0(colnames(data), collapse = "|")
```

---

#### Bug 16: Undefined variable in switch statement default case

**File:** `R/Outils.R`
**Lines:** 114-123
**Severity:** CRITICAL

**Description:**
The variable `variante_demo_name` is not defined in the function scope. This would cause an "object not found" error at runtime.

**Problematic Code:**
```r
{
  warning("Pas de nom spécifique, utilisation de noms par défaut")
  variante_demo_name |>
    filter(...)
    pull(name)
}
```

**Fix:**
```r
{
  warning("Pas de nom spécifique, utilisation de noms par défaut")
  destinie::variante_demo_name |>
    filter(
      fecondite == scenario_fecondite,
      esp_vie == scenario_esp_vie,
      migration == scenario_migration
    ) |>
    pull(name)
}
```

---

#### Bug 17: Incorrect use of `all.equal()` for comparison

**File:** `R/Outils.R`
**Line:** 602
**Severity:** HIGH

**Description:**
`all.equal()` returns `TRUE` or a character vector describing differences, not `TRUE/FALSE`. Comparing with `== FALSE` is incorrect and unreliable.

**Problematic Code:**
```r
if (all.equal(as.matrix(scenario), as.matrix(sc_demo)) == FALSE) {
  stop("La feuille scenario n'est pas cohérente...")
}
```

**Fix:**
```r
if (!isTRUE(all.equal(as.matrix(scenario), as.matrix(sc_demo)))) {
  stop("La feuille scenario n'est pas cohérente...")
}
```

---

### Logic Errors

#### Bug 18: Inverted logic in condition check

**File:** `R/Outils.R`
**Lines:** 422-423
**Severity:** HIGH

**Description:**
The error message says "champ_france = 'FE' only outside of annee_projection_pop = 2017" but the condition checks the opposite. The logic appears inverted.

**Problematic Code:**
```r
if (champ_france != "FE" && annee_projection_pop != 2017) {
  stop("champ_france = 'FE' uniquement en dehors de annee_projection_pop = 2017")
}
```

**Fix:**
```r
# If the intent is "must use FE only when NOT in 2017":
if (champ_france != "FE" && annee_projection_pop != 2017) {
  stop("Vous devez utiliser champ_france = 'FE' pour annee_projection_pop != 2017")
}
# Or if "FE" should only be used in 2017:
if (champ_france == "FE" && annee_projection_pop != 2017) {
  stop("champ_france = 'FE' uniquement pour annee_projection_pop = 2017")
}
```

---

#### Bug 19: Awkward logical comparison

**File:** `R/Outils.R`
**Lines:** 413-415
**Severity:** MEDIUM

**Description:**
Using `!= TRUE` instead of `!` is bad practice and semantically different for vectors.

**Problematic Code:**
```r
if (
  scenario_fecondite %in% c("central", "bas", "haut", "travail") != TRUE ||
    scenario_esp_vie %in% c("central", "bas", "haut", "travail") != TRUE ||
    scenario_migration %in% c("central", "bas", "haut", "travail") != TRUE
) {
```

**Fix:**
```r
if (
  !(scenario_fecondite %in% c("central", "bas", "haut", "travail")) ||
    !(scenario_esp_vie %in% c("central", "bas", "haut", "travail")) ||
    !(scenario_migration %in% c("central", "bas", "haut", "travail"))
) {
```

---

### Cross-Platform Compatibility

#### Bug 20: Windows-specific path separator

**File:** `R/Outils.R`
**Lines:** 464, 465, 577, 583
**Severity:** MEDIUM

**Description:**
Using backslash `\` as path separator only works on Windows and will fail on Unix/Linux/macOS systems.

**Problematic Code:**
```r
xlsx::saveWorkbook(paramDemo, file = paste0(tempdir(), "\\paramDemo.xlsx"))
paramDemo <- xlsx::loadWorkbook(paste0(tempdir(), "\\paramDemo.xlsx"))
```

**Fix:**
```r
xlsx::saveWorkbook(paramDemo, file = file.path(tempdir(), "paramDemo.xlsx"))
paramDemo <- xlsx::loadWorkbook(file.path(tempdir(), "paramDemo.xlsx"))
```

---

#### Bug 21: Missing separators in concatenated message

**File:** `R/Outils.R`
**Lines:** 426-428
**Severity:** LOW

**Description:**
Concatenating multiple variables without separators produces output like "...retenu : centralbashaut" instead of "...retenu : central, bas, haut".

**Problematic Code:**
```r
message(
  "Scénario démographique (fecondité, espérance de vie, migration) retenu : ",
  scenario_fecondite, scenario_esp_vie, scenario_migration
)
```

**Fix:**
```r
message(
  "Scénario démographique (fecondité, espérance de vie, migration) retenu : ",
  paste(scenario_fecondite, scenario_esp_vie, scenario_migration, sep = ", ")
)
```

---

#### Bug 22: Hardcoded Excel row numbers

**File:** `R/Outils.R`
**Lines:** 607-614
**Severity:** MEDIUM

**Description:**
These calls use hardcoded row numbers (2-122) without validation. If the Excel sheet has fewer rows, this will cause an error.

**Problematic Code:**
```r
envir$Survie_H <- as.matrix(xlsx::readColumns(morta$getSheet("SH"), 2, 122, 2, colClasses = "numeric"))
```

**Fix:**
```r
read_sheet_safely <- function(sheet, sheet_name, max_rows = 122) {
  tryCatch(
    as.matrix(xlsx::readColumns(sheet, 2, max_rows, 2, colClasses = "numeric")),
    error = function(e) {
      warning("Failed to read ", sheet_name, ": ", e$message)
      return(NULL)
    }
  )
}

envir$Survie_H <- read_sheet_safely(morta$getSheet("SH"), "SH")
```

---

## Summary

| Category | Count | Severity |
|----------|-------|----------|
| C++ Array Out-of-Bounds | 6 | CRITICAL/HIGH |
| C++ Division by Zero | 6 | HIGH |
| C++ Unvalidated Array Access | 2 | CRITICAL |
| R Critical Runtime Errors | 3 | CRITICAL/HIGH |
| R Logic Errors | 2 | HIGH/MEDIUM |
| R Cross-Platform Issues | 3 | MEDIUM/LOW |
| **Total Bugs** | **22** | - |

### Recommendations

1. **Add bounds checking** before all array accesses, especially when using IDs or dynamic indices
2. **Validate numeric inputs** before division operations
3. **Use safe array access** patterns with iterator validation
4. **Enable compiler warnings** for potential array access violations
5. **Use `file.path()`** for cross-platform file path construction
6. **Use `isTRUE()`** when checking results from `all.equal()`
7. **Add unit tests** to catch edge cases like empty arrays, zero denominators, and boundary values
8. **Consider using `std::vector::at()`** instead of `operator[]` in C++ for bounds checking in debug mode
