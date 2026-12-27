## Immunohistochimie (EpCAM)

**Méthode.** Fiji, Colour Deconvolution (H DAB), canal Colour_2, seuil 0–150 identique pour les 9 images, mesure du % de surface sur l’image entière.

| Condition | Northbridge | Westhaven | Notre analyse |
|---|---:|---:|---:|
| Négatif (%) | 0,07 | 0,001 | 0,001 |
| Positif (%) | 66,61 | 55,51 | 55,37 |
| Traité (%) | 47,98 | 8,72 | 30,44 |
| Diminution (%) | 27,97 | 84,30 | 45,02 |

Valeurs des labos recalculées après nettoyage (doublons retirés, valeur manquante non remplacée, valeur de 140 % écartée).

**Test du seuil (IHC_TRT_01).** 75 : 8,53 % ; 150 : 26,62 % ; 200 : 43,06 %.

**Interprétation.** Northbridge déclare un seuil 0–200 ; Westhaven 0–150 pour les contrôles et 0–75 pour les traités. Notre test montre que ce réglage change fortement le résultat. Appliquer un seuil plus strict aux seuls traités accentue la baisse observée par Westhaven. Avec un seuil unique, le marquage diminue après traitement, mais moins que ne l’annonce Westhaven.

**Limites.** Trois champs par condition, images simulées, test du seuil sur une seule image. Le % de surface ne mesure pas l’intensité du marquage et dépend de la proportion de tissu dans le champ.
