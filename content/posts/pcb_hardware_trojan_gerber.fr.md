---
title: "Rétro-ingénierie PCB : traquer un hardware trojan dans des fichiers Gerber"
date: 2026-11-26
draft: false
translationKey: "pcb-hardware-trojan-gerber"
description: "Guide pas à pas pour lire des fichiers de fabrication Gerber (.gbr), isoler les calques d'un circuit imprimé dans gerbv et repérer un sabotage caché dans le cuivre d'un contrôleur de vol open source."
tags: ["cybersécurité", "hardware", "reverse-engineering", "pcb", "gerber", "hack-the-box"]
---

# 🛩️ Rétro-ingénierie PCB : le sabotage caché dans le cuivre

> **Niveau :** Débutant en rétro-ingénierie matérielle
> **Format :** Fichiers de fabrication Gerber (.gbr)
> **Objectif :** Analyser un circuit imprimé calque par calque pour repérer une modification malveillante (hardware trojan) cachée dans le cuivre

---

## 📋 Table des matières

- [🛩️ Rétro-ingénierie PCB : le sabotage caché dans le cuivre](#️-rétro-ingénierie-pcb--le-sabotage-caché-dans-le-cuivre)
  - [📋 Table des matières](#-table-des-matières)
  - [🎯 Le contexte](#-le-contexte)
  - [🧱 Qu'est-ce qu'un PCB et un fichier Gerber](#-quest-ce-quun-pcb-et-un-fichier-gerber)
  - [🧰 Outil : gerbv](#-outil--gerbv)
  - [🔍 Lister les fichiers fournis](#-lister-les-fichiers-fournis)
  - [🕵️ Méthode : isoler les calques un par un](#️-méthode--isoler-les-calques-un-par-un)
  - [🚩 Étape 1 — Une anomalie dans le cuivre face arrière](#-étape-1--une-anomalie-dans-le-cuivre-face-arrière)
  - [🧩 Étape 2 — Un texte coupé par un trou de perçage](#-étape-2--un-texte-coupé-par-un-trou-de-perçage)
  - [🔦 Étape 3 — Le fragment caché dans une couche interne](#-étape-3--le-fragment-caché-dans-une-couche-interne)
  - [🏁 Assembler les fragments](#-assembler-les-fragments)
  - [🗺️ Récapitulatif visuel](#️-récapitulatif-visuel)
  - [🚀 Pour aller plus loin](#-pour-aller-plus-loin)

---

## 🎯 Le contexte

Le scénario du challenge : une équipe a utilisé une version **open source** modifiée d'un contrôleur de vol pour gagner du temps, et des drones artisanaux s'écrasent en vol. La conception a été **sabotée avant la production**. Mission : examiner les fichiers de fabrication du circuit imprimé (PCB) pour identifier les modifications suspectes — un **hardware trojan** injecté dans les fichiers Gerber avant l'envoi en usine.

Contrairement aux deux challenges précédents (buffer overflow logiciel, backdoor dans un circuit VHDL), ici on ne lit ni du code qui s'exécute, ni une description logique d'un circuit numérique : on inspecte le **plan physique de fabrication** d'une carte électronique réelle.

---

## 🧱 Qu'est-ce qu'un PCB et un fichier Gerber

Un **PCB** (*Printed Circuit Board*, circuit imprimé) est la plaque sur laquelle sont soudés les composants électroniques d'un appareil. Elle a deux rôles :

- **support physique** pour les composants (puces, connecteurs, résistances...)
- **câblage** : au lieu de fils classiques, des **pistes de cuivre** gravées directement dans la plaque relient les composants entre eux.

Pour gagner de la place, une carte empile souvent **plusieurs couches de cuivre**, séparées par de l'isolant. Ici, la carte `HadesMicro` en a quatre : `F_Cu` (face avant), `In1_Cu` et `In2_Cu` (couches internes, invisibles une fois la carte assemblée), et `B_Cu` (face arrière).

Un fichier **Gerber** (`.gbr`) décrit un seul calque de fabrication (une couche de cuivre, le masque de soudure, la sérigraphie...) sous forme d'instructions textuelles : « trace une ligne de telle épaisseur de tel point à tel point », « perce un trou ici », etc. L'ensemble des fichiers Gerber constitue le plan complet envoyé à l'usine.

| Fichier | Rôle |
|---|---|
| `F_Cu` / `B_Cu` | Pistes de cuivre, dessus/dessous |
| `In1_Cu` / `In2_Cu` | Pistes de cuivre internes, invisibles une fois la carte assemblée |
| `F_Mask` / `B_Mask` | Masque de soudure (vernis protecteur) |
| `F_Paste` / `B_Paste` | Pâte à souder |
| `F_Silkscreen` / `B_Silkscreen` | Sérigraphie — texte/dessins imprimés en surface, purement visuels |
| `F_Fab` / `B_Fab` | Plan d'assemblage des composants |
| `Edge_Cuts` | Contour découpé de la carte |

---

## 🧰 Outil : gerbv

**gerbv** est un visualiseur de fichiers Gerber. Il lit les instructions de chaque fichier et les dessine, pour reconstituer visuellement la carte telle qu'elle sortirait de l'usine. Chaque fichier chargé devient un **calque** qu'on peut afficher ou masquer indépendamment dans un panneau latéral.

```bash
sudo apt install gerbv   # Debian/Ubuntu
gerbv *.gbr
```

---

## 🔍 Lister les fichiers fournis

```bash
ls
```

```
HadesMicro-B_Cu.gbr          HadesMicro-F_Fab.gbr
HadesMicro-B_Fab.gbr         HadesMicro-F_Mask.gbr
HadesMicro-B_Mask.gbr        HadesMicro-F_Paste.gbr
HadesMicro-B_Paste.gbr       HadesMicro-F_Silkscreen.gbr
HadesMicro-B_Silkscreen.gbr  HadesMicro-In1_Cu.gbr
HadesMicro-Edge_Cuts.gbr     HadesMicro-In2_Cu.gbr
HadesMicro-F_Cu.gbr
```

Une carte à **4 couches de cuivre** (`F_Cu`, `In1_Cu`, `In2_Cu`, `B_Cu`) — un détail important : les couches internes sont l'endroit classique où cacher une modification, puisqu'elles sont invisibles une fois la carte assemblée et soudée.

---

## 🕵️ Méthode : isoler les calques un par un

Superposer tous les calques d'un coup donne une vue globale utile, mais noie les détails. La méthode efficace consiste à **décocher tout, puis cocher un seul calque à la fois**, pour repérer ce qui sort de son rôle habituel :

- une couche de cuivre (`*_Cu`) ne devrait contenir que des pistes et des pads — pas de texte lisible
- une couche de sérigraphie (`*_Silkscreen`) contient du texte normal (noms de connecteurs, labels, logo)
- les couches internes (`In1_Cu`, `In2_Cu`) ne devraient contenir que du routage, jamais quelque chose de "présentable"

---

## 🚩 Étape 1 — Une anomalie dans le cuivre face arrière

En isolant `HadesMicro-B_Cu.gbr` seul, un élément détonne immédiatement : un **texte lisible gravé directement dans le cuivre**, le long d'un connecteur.

Une piste de cuivre sert uniquement à conduire un signal d'un point A à un point B — jamais à former des lettres lisibles. Ce texte n'a donc **aucune fonction électrique** : c'est la signature d'une modification volontaire du fichier de fabrication.

---

## 🧩 Étape 2 — Un texte coupé par un trou de perçage

En zoomant sur ce texte, il se lit clairement caractère par caractère — mais il s'arrête net juste avant un trou de perçage (un des trous de fixation de la carte), sans accolade de fermeture `}` visible. Le perçage a littéralement effacé la portion de cuivre qui s'y trouvait, emportant avec elle la fin potentielle du texte.

Premier réflexe naturel : soumettre ce fragment tel quel, en ajoutant soi-même une accolade fermante. **Mauvaise idée** — la soumission échoue systématiquement, copié-collé ou tapé à la main. Le flag n'était tout simplement pas encore complet.

---

## 🔦 Étape 3 — Le fragment caché dans une couche interne

Après avoir vérifié `F_Cu` (rien d'anormal trouvé malgré une densité de routage bien supérieure), la bonne piste se trouve en isolant une **couche interne** : `In1_Cu`. Un second fragment de texte y apparaît, cette fois avec une **accolade fermante bien visible**.

Ce fragment confirme la méthode suivie depuis le début : les couches internes, invisibles à l'œil nu une fois la carte assemblée, sont l'endroit idéal pour cacher ce genre d'ajout — exactement ce qu'on soupçonnait avant même d'ouvrir le premier fichier.

---

## 🏁 Assembler les fragments

Le flag complet n'était pas sur une seule couche, mais **réparti sur deux calques distincts** :

| Calque | Fragment |
|---|---|
| `B_Cu` (face arrière) | Début du flag, coupé par un trou de perçage |
| `In1_Cu` (couche interne) | Suite et fin du flag, avec l'accolade fermante |

```
HTB{...}
```

Une fois les deux morceaux raboutés dans le bon ordre, la soumission passe.

---

## 🗺️ Récapitulatif visuel

```
┌──────────────────────────────────────────────────────────┐
│  1. ls / gerbv *.gbr                                        │
│     → repérer une carte 4 couches (F_Cu, In1, In2, B_Cu)     │
├──────────────────────────────────────────────────────────┤
│  2. Décocher tout, isoler chaque calque un par un            │
│     → ne jamais se fier à la seule vue superposée             │
├──────────────────────────────────────────────────────────┤
│  3. B_Cu isolé                                                │
│     → texte lisible gravé en cuivre = anomalie                │
├──────────────────────────────────────────────────────────┤
│  4. Zoom sur le texte                                          │
│     → fragment coupé par un trou de perçage, pas de "}"        │
├──────────────────────────────────────────────────────────┤
│  5. F_Cu isolé                                                  │
│     → rien d'anormal malgré la densité de routage                │
├──────────────────────────────────────────────────────────┤
│  6. In1_Cu isolé                                                 │
│     → second fragment, avec l'accolade fermante                  │
├──────────────────────────────────────────────────────────┤
│  7. Assemblage des deux fragments                                 │
│     → flag complet, soumission validée 🚩                         │
└──────────────────────────────────────────────────────────┘
```

---

## 🚀 Pour aller plus loin

- **Hardware trojans réels** : contrairement à ce challenge où le texte est volontairement lisible, un vrai hardware trojan cherche à être **indétectable** — une piste discrète reliant deux points sensibles, un composant quasi identique à l'original mais légèrement modifié. La détection passe alors par la comparaison avec un design de référence, ou des outils d'analyse automatisée de netlist.
- **Pourquoi les couches internes sont un point faible** : une fois le PCB assemblé et recouvert de composants, il est quasiment impossible d'inspecter visuellement une couche interne sans recourir à des rayons X ou à un décapage destructif — un sabotage qui s'y cache a de bonnes chances de passer inaperçu en production.
- **Chaîne d'approvisionnement open source** : ce scénario illustre un risque réel — réutiliser un design "open source" sans vérifier l'intégrité des fichiers de fabrication peut suffire à introduire une faille, même sans toucher au code du firmware.
- **Au-delà du texte lisible** : dans un vrai audit, on ne cherche pas du texte caché mais des différences de routage ou de composants par rapport à la version de référence — comparer deux jeux de Gerber calque par calque (diff visuel ou programmatique) est une piste bien plus robuste qu'une inspection à l'œil.

---

> 📝 **En une phrase :** un simple passage calque par calque dans un visualiseur Gerber a suffi à révéler qu'un flag — et donc, dans un scénario réel, un sabotage — peut être dissimulé n'importe où dans un circuit imprimé, y compris réparti entre une face visible et une couche de cuivre totalement invisible une fois la carte assemblée.
