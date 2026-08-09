---
title: "GTA5 / Blender - Painting Livery"
date: 2026-08-09T22:54:00+02:00
draft: false
author: "Paul ( Rigonkmalk ) Azema"
---

Petit article lié à mes activités au sein de l'équipe de SOZ sur la mise en place de livery pour les voitures de GTA5.

Pour une documentation plus détaillée, consultez le [Wiki Sollumz](https://docs.sollumz.org/documentation/fragments.yft/vehicle-shaders).

# Voiture en paint4 pour le LSPD

La voiture doit passer en paint1 pour avoir la même configuration que les autres voitures du LSPD ( vehicle_paint1), l'idée étant que les voitures du LSPD ont tous le même shader et la même configuration et appelle tous la même texture.

## How-To

Sur Blender, avec ZenUV, ce mettre en edit mode :

![viewport](/blog/img/livery/viewport_uv.png)

* sélectionner le vehicle_generic_smallspecmap [PRIMARY] en paint4 en UVMap 0
* Copier le UVMap 0
* Coller celui-ci dans UVMap 1

![viewport](/blog/img/livery/img_1.png)

Pour ensuite convertir le materials en vehicle_paint1

![viewport](/blog/img/livery/img_2.png)

![viewport](/blog/img/livery/img_3.png)

### Pourquoi :

Cela permet de bouger le genericmudcar ( saleté ) dans le bon UVMap ( UVMap 1 pour paint1 mais UVMap 0 pour paint3 et paint4 ) pour ne pas avoir des soucis visuels dans les saletés.

# Passage d’un paint1 en paint4 pour Livery

La voiture doit passer en paint 3 ou 4 pour y recevoir des liveries ( sticker )

## How-To

Sur Blender, avec ZenUV, ce mettre en edit mode :

* Sélectionner le vehicle_generic_smallspecmap [PRIMARY] en paint4 en UVMap 1 
* Copier le UVMap 1
* Coller celui-ci dans UVMap 0

### Pourquoi :

Cela permet de bouger le genericmudcar ( saleté ) dans le bon UVMap ( UVMap 1 pour paint1 mais UVMap 0 pour paint3 et paint4 ) pour ne pas avoir des soucis visuels dans les saletés.

Et il faut éditer le UVMap 1 pour la livery
