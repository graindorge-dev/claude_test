# Optimisation de l'implantation des points de collecte de colis en logistique urbaine : application au territoire de La Rochelle

**T. Graindorge¹, R. Campbell¹**

¹ EIGSI La Rochelle — École d'Ingénieurs Généralistes, 26 rue de Vaux de Foletier, 17041 La Rochelle Cedex 1  
tatiana.graindorge@eigsi.fr

---

**Résumé** — La croissance du commerce électronique intensifie la pression logistique dans les centres-villes. Le territoire de La Rochelle, engagé dans un objectif zéro carbone, ambitionne 100 % de livraisons bas-carbone d'ici 2025. Dans ce contexte, cet article propose une méthode d'optimisation multicritère géospatiale pour l'implantation de points de collecte de colis (lockers et micro-hubs) et un schéma d'organisation logistique adapté au tissu urbain rochelais. À partir d'une analyse des flux de marchandises (modèle FRETURB, 2018), d'une cartographie sous Python/Geopandas et d'une analyse de terrain, nous identifions des zones de couverture déficientes et proposons des emplacements prioritaires. Le schéma logistique intègre un centre de distribution urbain (CDU), des micro-hubs de consolidation et des lockers de proximité desservis par des véhicules légers. Les résultats montrent un potentiel de réduction significatif des mouvements en centre-ville et des émissions de CO₂ associées.

**Mots-clés** — logistique urbaine, dernier kilomètre, locker, micro-hub, optimisation multicritère, e-commerce, La Rochelle.

---

## 1. Introduction

Le secteur de la livraison du dernier kilomètre représente 20 % du coût total de la chaîne logistique, 30 % de l'occupation des voiries et contribue à 30 % de l'augmentation des gaz à effet de serre en milieu urbain (Triporteurs Rochelais, 2021). Sur le territoire de la Communauté d'Agglomération (CdA) de La Rochelle, le transport de marchandises génère quotidiennement 19 000 mouvements, 53 tonnes de CO₂ et mobilise 8 300 véhicules, dont 5 800 véhicules utilitaires légers (VUL) de moins de 3,5 tonnes (Interface Transport, 2018).

Le centre-ville de La Rochelle concentre à lui seul 2 290 mouvements journaliers — soit 25 % des mouvements de la commune — sur seulement 0,3 % du territoire de la CdA. Cette pression logistique est exacerbée par la configuration historique de la ville : rues piétonnes, arcades, ruelles étroites, et bornes escamotables rendent difficile l'accès aux véhicules traditionnels. Avec 633 commerces répartis sur 38 rues et 31 % situés dans des zones piétonnes à accès réglementé (Barcelo et al., 2021), la nécessité de solutions alternatives est établie.

La réglementation locale renforce cette urgence : dès 2025, seuls les véhicules faiblement émissifs (électriques, gaz, vélos-cargos) seront autorisés à livrer dans le centre-ville de La Rochelle. Par ailleurs, la densité du e-commerce atteint 23 colis/semaine/habitant dans le centre-ville et le quartier de Mireuil, générant une demande croissante de points de retrait flexibles et accessibles.

Cet article apporte deux contributions : (1) une méthode d'optimisation multicritère géospatiale pour l'implantation de lockers et micro-hubs, et (2) un schéma logistique hiérarchisé pour l'organisation des flux de livraison sur le territoire.

---

## 2. État de l'art

### 2.1 Points de collecte et solutions de dernier kilomètre

Les solutions alternatives à la livraison à domicile se déclinent en deux grandes catégories : les **lockers** (casiers automatisés, 84 compartiments en configuration standard) et les **micro-hubs** (espaces de consolidation de proximité de l'ordre de 300 × 500 × 350 cm). Kiba-Janiak et al. (2024) montrent, par analyse conjointe et méthode MCDM Promethee-Gaia sur un panel européen, que le prix reste le critère dominant des e-consommateurs, mais que les modèles préférés ne sont pas les plus durables à l'échelle urbaine. Leur étude identifie un modèle de compromis intégrant les points de collecte alternatifs et les modes de transport bas-carbone comme le vélo-cargo.

### 2.2 Contexte rochelais

La CdA de La Rochelle s'est engagée dans une feuille de route de logistique urbaine durable depuis 2016 (charte InterLUD, 2022 ; étude foncière, 2024). Le Centre de Distribution Urbaine (CDU) Elcidis, pionnier en Europe, a démontré la viabilité de la mutualisation des flux. L'étude foncière de 2024 (Interface Transport) établit un cadre hiérarchisé des objets logistiques : entrepôts périphériques → plateformes d'agglomération → hubs urbains → points de collecte de proximité. Les études de terrain réalisées en 2021 et 2024 par des équipes d'étudiants de l'EIGSI en partenariat avec la CdA ont produit une base de données cartographique complète des points relais existants et une analyse des flux commerciaux par secteur.

---

## 3. Méthodologie

### 3.1 Analyse des flux de marchandises

Le modèle FRETURB (LAET, données SIRENE 2016) a permis de quantifier les flux de marchandises à l'échelle de la CdA et du centre-ville. La répartition des mouvements par type d'opérateur en centre-ville se décompose comme suit : 48 % en compte propre expéditeur (fournisseurs), 34 % en compte d'autrui (transporteurs professionnels), 19 % en compte propre destinataire (commerçants). 72 % des mouvements s'effectuent en tournée et 67 % des véhicules utilisés sont des VUL, cohérents avec les contraintes physiques du centre-ville.

### 3.2 Optimisation géospatiale multicritère

La méthode d'identification des emplacements optimaux repose sur cinq étapes :

1. **Recensement des points relais existants** : création d'une base de données exhaustive des points relais et lockers déployés sur La Rochelle (toutes enseignes confondues).
2. **Cartographie sous Python/Geopandas** : visualisation des zones couvertes et identification des lacunes de couverture.
3. **Enrichissement multicouche** : ajout des données géospatiales (arrêts de bus, stations vélo en libre-service, parkings, zones piétonnes, commerces).
4. **Analyse de buffers** : calcul des zones tampon de 5 minutes à pied autour de chaque infrastructure, identification des intersections représentant les emplacements optimaux (accessibilité piétonne + TC + vélo).
5. **Sélection multicritère** : pondération des critères — distance aux points relais existants (> 5 min), proximité aux transports en commun (< 5 min), accessibilité cycliste, densité résidentielle, flux de marchandises B2C.

---

## 4. Résultats

### 4.1 Emplacements proposés

L'analyse multicritère a permis d'identifier trois types de zones d'implantation prioritaires :

- **Lockers de proximité** : quartiers résidentiels denses peu couverts (périphérie est du centre, quartier Mireuil) avec forte demande B2C (23 colis/sem./hab.), à proximité des nœuds de transport en commun et stations de vélos en libre-service. Ces lockers ciblent le retrait individuel de colis e-commerce.
- **Micro-hubs de consolidation** : positionnés en interface entre les voies d'accès pour véhicules > 3,5 t (en dehors du centre historique) et les zones piétonnes, desservis ensuite par vélos-cargos ou triporteurs électriques. Deux secteurs prioritaires ont été identifiés : les abords du Vieux-Port et l'axe nord du centre-ville.
- **Espaces Urbains de Distribution (EUD)** : mobilisation de parkings souterrains sous-utilisés ou d'anciens locaux artisanaux comme points de déchargement mutualisé pour les transporteurs professionnels.

### 4.2 Schéma logistique d'organisation des livraisons

Le schéma logistique proposé s'organise en trois niveaux hiérarchisés (Figure 1) :

```
┌─────────────────────────────────────────────────────┐
│     ENTREPÔT / PLATEFORME LOGISTIQUE (périphérie)   │
│     (flux massifiés, véhicules lourds > 3,5 t)      │
└─────────────────┬───────────────────────────────────┘
                  │  Consolidation inter-opérateurs
                  ▼
┌─────────────────────────────────────────────────────┐
│        MICRO-HUB URBAIN (interface centre-ville)    │
│    Mutualisation B2B + B2C │ Véhicules légers < 3,5t │
│    Gestion numérique des créneaux de livraison      │
└─────┬──────────────────────────────────┬────────────┘
      │                                  │
      ▼  Vélo-cargo / triporteur élec.   ▼  Locker automatisé
┌──────────────┐                  ┌──────────────────┐
│  Livraison   │                  │  Point de retrait │
│  directe au  │                  │  autonome 24h/24 │
│  commerce    │                  │  (code/QR code)  │
└──────────────┘                  └──────────────────┘
```
*Figure 1 — Schéma logistique hiérarchisé pour La Rochelle*

Ce schéma s'appuie sur les enseignements de l'expérience Elcidis : la mutualisation des flux au niveau du micro-hub permet de rationaliser le nombre de véhicules circulant en centre-ville. La gestion numérique des créneaux d'approvisionnement (heures creuses : 6h–8h et 19h–21h30, conformément à la réglementation rochelaise) limite les conflits de trafic. Les livraisons finales vers les commerces piétonniers sont assurées par des vélos-cargos (capacité 80–250 kg) ou triporteurs électriques (150–300 kg, autonomie 60 km), seuls véhicules adaptés aux contraintes physiques du centre-ville.

---

## 5. Discussion et impact territorial

La mise en place de ce schéma génère des impacts mesurables à plusieurs échelles :

**Réduction des mouvements en centre-ville** : la consolidation au niveau des micro-hubs permet d'agréger les livraisons de plusieurs commerçants d'une même zone. Sur la base des données FRETURB (12 126 mouvements hebdomadaires en centre-ville), une mutualisation à hauteur de 30 % représente une réduction potentielle de ~3 600 mouvements/semaine.

**Impact carbone** : le remplacement de VUL thermiques par des vélos-cargos et triporteurs électriques, combiné à la réduction des kilométrages via la consolidation, contribue directement à l'objectif zéro carbone de la CdA. L'étude des émissions CO₂ menée en 2021 a démontré que le vélo-cargo génère une réduction de 100 % des émissions directes par rapport à un véhicule diesel de livraison pour les tournées en zone piétonne.

**Accessibilité et qualité de vie** : les lockers répondent aux besoins d'une population aux horaires diversifiés (accès 24h/24) et réduisent les livraisons non abouties. Ils s'intègrent dans les parcours quotidiens (transport en commun, vélo), limitant les déplacements dédiés au retrait de colis.

**Intégration urbaine** : les micro-hubs, conçus à partir de locaux existants sous-utilisés (anciens ateliers, parkings), s'inscrivent dans une logique de requalification urbaine cohérente avec le Plan de Sauvegarde et de Mise en Valeur (PSMV) de La Rochelle.

---

## 6. Conclusion

Cet article présente une approche méthodologique intégrée pour l'optimisation de l'implantation des points de collecte de colis en milieu urbain contraint. Appliquée au territoire de La Rochelle, la combinaison d'une analyse multicritère géospatiale et d'un schéma logistique hiérarchisé (entrepôt → micro-hub → locker/livraison directe) permet d'identifier des emplacements prioritaires et d'organiser les flux de manière à réduire la congestion, les émissions de CO₂ et les nuisances sonores en centre-ville.

Les perspectives de ce travail incluent : (1) le déploiement d'une maquette numérique (jumeau digital) des flux logistiques pour simulation dynamique des scénarios, (2) l'intégration de données de retours (reverse logistics) dans le modèle, et (3) la construction d'un modèle économique partagé entre la CdA, les transporteurs et les commerçants pour la pérennisation du système.

---

## Références

Barcelona, M., Dueymes, S., Dulau, L., et al. (2021). *Projet Innovation & Entrepreneuriat n°1 : Cargo-Vélo à La Rochelle — Rapport final*. EIGSI La Rochelle.

Interface Transport (2018). *Mission d'accompagnement à l'élaboration d'une politique de transport de marchandises sur le territoire de la Communauté d'Agglomération de La Rochelle — Base de connaissances marchandises*. CdA La Rochelle.

Interface Transport (2024). *Étude sur les besoins en foncier logistique pour le territoire de La Rochelle — Réunion de restitution, 30 janvier 2024*. CdA La Rochelle.

Kiba-Janiak, M., Cheba, K., Mucowska, M., de Oliveira, L.K., Piecyk, M., Evangelista, P., Prockl, G., & Rześny-Cieplińska, J. (2024). How to design a sustainable last-mile delivery and returns business model from E-Customers' expectations perspective? *Research in Transportation Business & Management*, 56, 101194.

Zimmermann, M., Ouhnine, M., Ntamack, I.O., et al. (2024). *Projet IE Groupe 49 — LOG_URB_ROCHELLE : Rapport final*. EIGSI La Rochelle.

World Economic Forum (2020). *The Future of the Last-Mile Ecosystem*. WEF, Genève.
