# Immunohistochimie (EpCAM) : analyse au seuil 0–150

## Objectif
Mesurer le marquage EpCAM avec un seuil identique pour toutes les images, afin de déterminer quelles affirmations de Northbridge et de Westhaven sont soutenues par les données. Cette analyse complète celle du [README principal](../../README.md), faite avec un seuil de 0–120.

## Méthode
Fiji, Colour Deconvolution (H DAB), canal Colour_2, seuil 0–150 identique pour les 9 images, mesure du pourcentage de surface marquée sur l’image entière.

## Résultats

| Condition | Northbridge | Westhaven | Notre analyse |
|---|---:|---:|---:|
| Négatif (%) | 0,07 (n = 2) | 0,001 (n = 3) | 0,001 (n = 3) |
| Positif (%) | 66,61 (n = 3) | 55,51 (n = 3) | 55,37 (n = 3) |
| Traité (%) | 47,98 (n = 3) | 8,72 (n = 2) | 30,44 (n = 3) |
| Diminution (%) | 27,97 | 84,30 | 45,02 |

Les valeurs des laboratoires sont recalculées après nettoyage : doublons retirés (20 lignes IHC au départ, 16 après nettoyage), valeur manquante non remplacée, valeur impossible de 140 % écartée.

![Comparaison IHC au seuil 0–150](ihc_comparison_0-150.png)

Test du seuil (IHC_TRT_01) : 75 : 8,53 % ; 150 : 26,62 % ; 200 : 43,06 %.

L’[export Fiji] IHC_fiji_resultats,csv.csv contient aussi des lignes répétées, les essais de seuil et des mesures invalides (surface de 9387 ou 22750 pixels). Seules les mesures sur l’image entière (1482752 pixels) sont retenues.

## Interprétation
On voit clairement la différence entre les contrôles négatifs (0,001 %) et les positifs (55,37 %). Après traitement, le marquage baisse à 30,44 %, ce qui représente une diminution d’environ 45 %. Avec le seuil 0–120 du README principal, elle est d’environ 57 % : le sens du résultat ne change pas, mais son ampleur dépend du seuil.

L’écart entre les deux laboratoires vient en grande partie du choix des seuils : Northbridge a pris une plage très large (0–200), alors que Westhaven a gardé 0–150 pour les contrôles mais l’a resserrée à 0–75 pour les traités. Changer le seuil d’un groupe à l’autre fausse la comparaison, car on exclut des pixels moyennement marqués uniquement dans les images traitées : la baisse observée vient alors en partie du réglage lui-même et non uniquement du traitement.

## Conclusion
En appliquant un seuil unique à toutes nos images, on observe bien une diminution du marquage EpCAM, mais elle reste moins marquée que celle rapportée par Westhaven. Le résultat final dépend donc beaucoup de ce paramètre. De plus, comme nous n’avons analysé que trois champs par condition sur des images simulées, ces données ne suffisent pas pour affirmer que le traitement est réellement efficace.

## Aide de l’IA
Pour la partie IHC, Claude a guidé les manipulations dans Fiji, écrit le code (dont celui de la figure), proposé les règles de nettoyage , J'ai réalisé moi-même les mesures Fiji.
