# 🔋 Upgrade Batterie Trottinette — Plus d'autonomie, le BMS d'origine suffit

## Objectif

Je voulais **plus d'autonomie** — pas plus de vitesse, pas de folie, juste pouvoir rouler plus longtemps sans recharger.

L'idée de départ :
- Acheter une batterie plus grosse capacité ✅
- Acheter une **soudeuse à point** pour assembler les cellules ✅
- Imprimer un **boîtier sur mesure en 3D** (PLA/PETG) ✅

## Ce que j'ai fait

### 🔧 Le BMS d'origine — pas touché

J'ai gardé le **BMS d'origine** de la trottinette. Pourquoi ?

- Il est déjà calibré pour la chimie des cellules
- Il gère déjà l'équilibrage, la protection surtension/sous-tension
- **Pas besoin d'en changer** tant qu'on augmente juste la capacité, pas l'intensité max

### 🌡️ La sonde de température du DMS

Le **DMS (Display Management System)** d'origine a déjà une sonde de température intégrée. J'avais prévu d'ajouter un **ESP32** pour le monitoring température... finalement **inutile** — le DMS fait déjà le taf.

### ⚡ Capacité augmentée, intensité identique

Le point clé : j'ai changé les cellules pour une **capacité supérieure (Ah)** mais gardé la **même intensité max (A)** . Résultat :
- ✅ Plus d'énergie disponible → plus d'autonomie
- ✅ Aucun risque pour le BMS — il ne voit pas la différence
- ✅ Pas de câble à changer, pas de fusible à upgrade

### 🖨️ Boîtier imprimé en 3D

Nouveau boîtier pour accueillir les nouvelles cellules (plus nombreuses / plus grosses). Modélisé et imprimé maison.

### ⚡ Soudeuse à point

Investissement : une soudeuse à point pour assembler les cellules au bon format. Indispensable pour faire un pack propre avec des straps nickel.

## Résultat

|| Avant | Après |
|---|---|---|
| **Vitesse max** | 53 km/h | 53 km/h |
| **Autonomie** | ~30 km | **~60 km** ✅ |
| **BMS** | Origine | Origine (inchangé) |
| **Monitoring** | DMS + sonde origine | DMS + sonde origine |
| **Poids** | Standard | Un peu plus (plus de cellules) |

**53 km/h de pointe** — ça suffit très largement en ville/périurbain. Plus tu tires de courant, plus tu vides la batterie vite. Autant garder une conso raisonnable et profiter des bornes.

## Photos

![Photo 1](photos/photo1.jpg)
*La nouvelle batterie installée dans le deck de la trottinette — on voit bien la place que ça prend*

![Photo 2](photos/photo2.jpg)
*Comparaison avant/après — différence de taille entre la batterie d'origine et la nouvelle*

![Photo 3](photos/photo3.jpg)
*Vue de la batterie dans le deck — l'espace est bien optimisé*

![Photo 4](photos/photo4.jpg)
*La batterie montée dans la trottinette, prête à rouler*

## Fichiers STL

- [`boitier-batterie.stl`](stl/boitier-batterie.stl) — Boîtier principal imprimé en 3D pour accueillir les nouvelles cellules
- [`boitier-batterie2.stl`](stl/boitier-batterie2.stl) — Deuxième partie du boîtier / couvercle

## Leçons apprises

- Le **BMS d'origine est souvent très bien** — inutile de le changer si tu restes dans les clous niveau intensité
- La **sonde de température du DMS** suffit largement, pas besoin d'ESP32 / BMS externe
- **Augmenter la capacité (Ah) sans changer l'intensité (A)** permet un upgrade safe et propre
- Une soudeuse à point, ça change la vie pour ce genre de projet
- L'autonomie > la vitesse au quotidien

---

*Projet monté par [@djmike88](https://t.me/djmike88) — juin 2026*
