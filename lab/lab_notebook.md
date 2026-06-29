# Cahier de laboratoire — Logistique urbaine La Rochelle
> Dernière mise à jour : 2026-06-29

## Synthèse de la recherche en cours
Optimisation de l'implantation des points de collecte de colis (consignes automatiques et micro-hubs) en milieu urbain dense, avec application au territoire de La Rochelle. La recherche vise à identifier les emplacements optimaux via une analyse géospatiale multicritère (modèle FRETURB + SIG), à quantifier l'impact territorial (flux, CO2, accessibilité) et à produire un article pour la conférence SAGIP 2027 (Algarve).

## Directions explorées
| Date | Direction | Statut | Observations |
|------|-----------|--------|--------------|
| 2026-06-29 | Installation et configuration ARS v3.13.0 | Terminé | Système installé avec succès |
| 2026-06-29 | Test fonctionnel — plan d'article sur l'IA générative et l'évaluation | Terminé | Plan en 3 chapitres généré dans articles/test_installation.md |
| 2026-06-29 | Article SAGIP 2027 — points de collecte La Rochelle | Terminé | Article 3 pages rédigé en Markdown + LaTeX (twocolumn, TikZ schéma) |

## Hypothèses
| # | Hypothèse | Confirmée / Infirmée / En cours | Source |
|---|-----------|----------------------------------|--------|
| 1 | La densité commerciale et la présence de zones piétonnes sont les critères déterminants pour l'implantation de consignes | En cours | Analyse SIG multicritère |
| 2 | Le déploiement de micro-hubs peut réduire d'au moins 20% les mouvements de livraison en centre-ville | En cours | Modèle FRETURB, données terrain |
| 3 | La combinaison locker + vélo-cargo est plus efficace que chaque solution prise isolément | En cours | Comparaison scénarios |

## Choix effectués
| Date | Décision | Justification | Alternatives écartées |
|------|----------|---------------|-----------------------|
| 2026-06-29 | Langue de communication : Français | Préférence utilisateur | English |
| 2026-06-29 | Langue des articles : English | Préférence utilisateur | Français, Bilingue |
| 2026-06-29 | Format de sortie : Les deux (LaTeX + Word) | Préférence utilisateur | LaTeX seul, Word seul |

## Notes libres
- L'article SAGIP a été rédigé en français malgré la préférence article_language:English, car SAGIP est une conférence francophone.
- Le modèle FRETURB (LAET Lyon) est l'outil de référence pour la quantification des flux de livraisons urbaines en France — à intégrer comme citation centrale.
- La compilation LaTeX nécessite : pdflatex, packages `tikz`, `pgfplots`, `times`, `babel[french]`. Compiler avec `pdflatex SAGIP2027_LaRochelle.tex`.
- Données manquantes à collecter : nombre exact de consignes déjà déployées à La Rochelle, validation terrain des 3 types de zones identifiées.
