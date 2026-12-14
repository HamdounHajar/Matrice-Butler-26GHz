# Matrice de Butler 4×4 à 26 GHz – réseau à faisceaux commutés 5G mmWave

Conception et simulation sous **CST Studio Suite** d'une matrice de Butler 4×4 en microstrip associée à 4 antennes patch, pour orienter le faisceau dans 4 directions dans la bande 5G **n258 (24,25 – 27,5 GHz)**. Une extension commande le faisceau par **diodes PIN** (commutateur SP4T) depuis une seule entrée, validée dans un modèle 3D complet.

Projet du module *Antenna Design for Integrated Circuits*, Master Microélectronique & Radiofréquence, Faculté des Sciences de Tétouan (2026/2027). Réalisé en binôme par **Hajar Hamdoun** et Abdelmounaim El Aoumi, sous l'encadrement du Pr. Mariem Aznabet.

**Outils :** CST Studio Suite 2025 (solveur temporel, ports guide d'onde, ports discrets, schéma CST)

![Système complet](figures/E7_systeme_complet_crop.png)

## Principe

Avec 4 antennes espacées de λ₀/2, un déphasage progressif β entre antennes voisines incline le faisceau d'un angle θ tel que **sin θ = β / 180°**. La matrice de Butler est un circuit **passif** qui produit ce déphasage : chaque entrée donne un β différent, donc une direction différente.

| Entrée | β | θ théorique |
|---|---|---|
| 1 | +45° | +14,5° |
| 2 | −135° | −48,6° |
| 3 | +135° | +48,6° |
| 4 | −45° | −14,5° |

La matrice comprend 4 coupleurs hybrides 90°, 2 crossovers, 2 déphaseurs 45° et 2 lignes de compensation.

## Cahier des charges

| Paramètre | Valeur |
|---|---|
| Bande | 24,26 – 27,5 GHz (n258), centre 26 GHz, λ₀ = 11,53 mm |
| Substrat | Rogers RT/duroid 5880, εr = 2,2, h = 0,254 mm |
| Métal | Cuivre, t = 35 µm |
| Adaptation visée | S11 < −10 dB |
| Sorties visées | −6 dB ± 1 dB |
| Erreur de phase tolérée | ± 10° |

## Démarche : valider chaque brique avant d'assembler

### 1. Ligne microstrip 50 Ω
W = 0,78 mm. **S11 = −36 dB, S21 = −0,08 dB** à 26 GHz.

<p align="center"><img src="figures/E1_geometrie.png" width="49%"> <img src="figures/E1_S11_S21.png" width="49%"></p>

### 2. Coupleur hybride 90°
Bras 35,4 Ω (W = 1,27 mm), côté Lq = 2,45 mm, accès droits sans coudes.

| S21 / S31 | Écart de phase | S11 | Isolation S41 |
|---|---|---|---|
| −3,3 / −4,1 dB | **85,8°** (cible 90° ± 10°) | −24 dB | −28 dB |

<p align="center"><img src="figures/E2_geometrie_finale.png" width="49%"> <img src="figures/E2_parametres_S.png" width="49%"></p>

### 3. Crossover
Deux coupleurs en cascade : **S31 = −0,71 dB**, S11 = −33 dB, fuite S21 = −17 dB. Le crossover ajoute un retard d'environ **41°** par rapport à une ligne droite de même longueur, qui sert ensuite à dimensionner le déphaseur.

<p align="center"><img src="figures/E3_geometrie.png" width="49%"> <img src="figures/E3_parametres_S.png" width="49%"></p>

### 4. Déphaseur 45°, calé sur le crossover
Dans la matrice, le déphaseur longe le crossover : il doit retarder **41° + 45° = 86°** de plus qu'une ligne droite. Un méandre Hm = 1,0 mm donnait 49° ; **Hm = 1,5 mm donne 90°**, soit une erreur de 3,6°. Une ligne de compensation (Hm0 = 0,91 mm) reproduit le retard du crossover sur l'autre branche.

<p align="center"><img src="figures/E4_geometrie.png" width="49%"> <img src="figures/E4_phase.png" width="49%"></p>

### 5. Matrice 4×4 assemblée

| Sorties 5 · 6 · 7 · 8 (entrée 1) | S11 | Isolation S21 · S31 · S41 |
|---|---|---|
| −7,3 · −7,1 · −7,9 · −7,7 dB (écart 0,8 dB, ≈ 1,5 dB de pertes) | −18 dB | −19,6 · −32 · −25,4 dB |

Progression de phase pour l'entrée 1 : pas de −31,3°, −41,8° et −46,5° (moyenne **−39,9°**, idéal −45°).

<p align="center"><img src="figures/E5b_geometrie.png" width="49%"> <img src="figures/E5b_transmission.png" width="49%"></p>
<p align="center"><img src="figures/E5b_phase.png" width="60%"></p>

### 6. Antenne patch à encoche
Patch 4,56 × 3,70 mm, encoche 1,3 × 0,2 mm. En raccourcissant Lp de 3,75 à 3,70 mm, la résonance passe de 25,65 à 25,95 GHz : **S11 = −17,3 dB** à 26 GHz, directivité **8,15 dBi**, efficacité de rayonnement −0,61 dB (≈ 87 %).

<p align="center"><img src="figures/E6_geometrie.png" width="32%"> <img src="figures/E6_S11.png" width="32%"> <img src="figures/E6_farfield_3D.png" width="32%"></p>

### 7. Éventail et système complet
Les sorties de la matrice (pas de 2,45 mm) sont écartées jusqu'au pas des patchs (5,77 mm = λ₀/2) ; un méandre Hmf = 2,1 mm égalise les longueurs (écart de phase de 1,5°). Carte finale : 26 × 56,6 mm.

## Résultat : 4 entrées, 4 faisceaux

| Entrée | Direction simulée | Théorie | Directivité | Ouverture −3 dB | Lobes secondaires |
|---|---|---|---|---|---|
| 1 | +11° | +14,5° | 10,7 dBi | 28,6° | −17,4 dB |
| 2 | −40° | −48,6° | 9,39 dBi | 28,7° | −5,4 dB |
| 3 | +40° | +48,6° | 9,39 dBi | 28,7° | −5,3 dB |
| 4 | −11° | −14,5° | 10,7 dBi | 28,6° | −17,2 dB |

<p align="center">
  <img src="figures/E7_port1_polar.png" width="49%"> <img src="figures/E7_port2_polar.png" width="49%">
  <img src="figures/E7_port3_polar.png" width="49%"> <img src="figures/E7_port4_polar.png" width="49%">
</p>

## Analyse des écarts

- **Direction** : le pas de phase moyen de la matrice (−39,9° au lieu de −45°) donne θ = arcsin(39,9/180) = 12,8° ; le diagramme du patch, plus fort dans l'axe, ramène ensuite le faisceau à 11°.
- **Adaptation** : S11 passe de −18 dB (matrice seule) à −15,8 dB avec les antennes, qui renvoient une partie du signal.
- **Isolation** : elle baisse avec les antennes (jusqu'à −11,9 dB) à cause du couplage mutuel entre patchs voisins.
- **Autres limites** : lobes secondaires élevés (−5,4 dB) pour les faisceaux à ±40°, environ 1,5 dB de pertes dans la matrice, et bande du patch d'environ 0,7 GHz seulement (substrat de 0,254 mm).

## Extension : commande du faisceau par diodes PIN

Objectif : remplacer les 4 entrées par une seule, avec un commutateur **SP4T** (3 SPDT en arbre, 6 diodes PIN en shunt placées à λ/4 du nœud) qui choisit la direction du faisceau.

- **Série ou shunt ?** Une diode en série n'isole que 2,6 dB à 26 GHz. En shunt, le contact à la masse ajoute une inductance parasite (≈ 0,14 nH) ; en répartissant le contact sur 4 éléments en parallèle, l'isolation passe de 3,9 à **12,4 dB** avec le modèle de la diode MACOM MA4AGBLP912 (Rs = 4 Ω, Ct = 26 fF).
- **Modélisation** : chaque diode est représentée dans le modèle 3D par 4 **ports discrets** (24 au total), chargés dans le schéma CST par R ∥ C. Changer l'état d'une diode revient à changer R, sans relancer la simulation 3D.
- **SP4T seul** : trajet passant S51 = −2,06 dB, sorties bloquées à −23 à −25 dB (isolation ≈ 21 dB), S11 = −8,6 dB.
- **SP4T + matrice** : 4 états distincts, β simulé = −32,9°, +136,4°, −131° et +34,8° (écart maximal de 12,1° avec la théorie) ; commuter 2 diodes suffit à changer de faisceau.

<p align="center"><img src="figures/SP4T_geometrie3D.png" width="35%"> <img src="figures/SP4T_seul_S.png" width="60%"></p>
<p align="center"><img src="figures/SP4T_schema_final.png" width="80%"></p>

Dans cette première approche, le SP4T et la matrice sont simulés séparément puis reliés dans le schéma CST : le couplage direct entre les deux n'est pas pris en compte.

### Modèle 3D complet : une seule entrée, quatre faisceaux

Le SP4T, l'éventail, la matrice et les 4 patchs sont ensuite réunis dans **un seul modèle 3D**, avec une **excitation unique** (port 1, à l'entrée du SP4T). Les 6 diodes sont modélisées chacune par 4 éléments R ∥ C (ON : R = 16 Ω par élément ; OFF : R = 1e9 Ω avec C = 6,5 fF) ; seul l'état des diodes change d'une simulation à l'autre. Le couplage direct entre le SP4T et la matrice est cette fois pris en compte.

<p align="center"><img src="figures/E9_3D_annote.png" width="60%"></p>

| État | Diodes ON | Direction | Matrice seule | Directivité | Ouverture −3 dB | Lobes secondaires | S11 |
|---|---|---|---|---|---|---|---|
| E1 | R1b · R2b | +12° | +11° | 9,58 dBi | 28,4° | −9,7 dB | −9,75 dB |
| E2 | R1b · R2a | −36° | −40° | 7,81 dBi | 83,6° | −9,8 dB | −5,42 dB |
| E3 | R1a · R3b | +36° | +40° | 7,81 dBi | 83,5° | −9,7 dB | −5,42 dB |
| E4 | R1a · R3a | −12° | −11° | 9,57 dBi | 28,4° | −9,6 dB | −9,74 dB |

![Diagrammes des 4 états](figures/E9_patterns_4etats.png)

Commuter 2 diodes suffit à passer d'une direction à l'autre depuis une seule entrée. Les faisceaux intérieurs (±12°) restent proches de la matrice seule ; les faisceaux extérieurs (±36°) sont plus larges et moins directifs, et l'adaptation reste à améliorer (S11 de −5,4 à −9,8 dB), car les commutateurs sont réflectifs (pas de terminaison 50 Ω).

## Comparaison avec la littérature

| Critère | Ce travail (simulation) | Lee et al., 2021 (28 GHz) | Nayyef et al., 2026 (26 GHz) |
|---|---|---|---|
| Matrice | Microstrip : 4 coupleurs, 2 crossovers, 2 déphaseurs | Même topologie, coupleurs à deux sections | SIW sans crossover ni déphaseur |
| Commutateur | SP4T à 6 diodes PIN, réflectif | ADRF5045 commercial, absorptif | Aucun |
| Pertes de la matrice | ≈ 1,5 dB | ≤ 2,9 dB (simulation) | 1,5 à 1,9 dB (mesure) |
| Erreur de phase | ≈ 5° (matrice seule), ≤ 12° avec SP4T | ≤ 7° (simulation) | ≈ 2° (mesure) |
| Réalisation | Simulation CST | Fabriqué et mesuré | Fabriqué et mesuré |

Les ordres de grandeur sont comparables ; nos résultats restent simulés, les leurs sont mesurés. Références : Lee S., Lee Y., Shin H., *Sensors* 2021, 21, 5128 · Nayyef N. et al., *F1000Research* 2026, 14, 969.

## Perspectives

- Coupleurs à deux sections pour couvrir toute la bande n258
- Patch large bande (substrat plus épais ou fentes) et coudes chanfreinés
- Commutateurs absorbants et circuit de polarisation des diodes
- **Réalisation du circuit et mesures au VNA**

## Contenu du dépôt

```
├── cst/        Projets CST de chaque étape (E1 à E7b), essais de diodes (série, shunt, shunt à 4 éléments),
│               SPDT, SP4T (SP4T_3D_v2), SP4T + matrice (E8) et modèle 3D complet (E9)
└── figures/    Géométries et résultats CST
```

Les projets `.cst` sont enregistrés sans résultats : relancer la simulation dans CST Studio Suite 2025 ou plus récent.

Présentation interactive du projet : https://claude.ai/artifact/ASf4qnAGb2h2qD3D6ex4pM

## Auteure

**Hajar Hamdoun** — Master Microélectronique & Radiofréquence
[LinkedIn](https://linkedin.com/in/hajar-hamdoun) · hamdounhajar1@gmail.com
