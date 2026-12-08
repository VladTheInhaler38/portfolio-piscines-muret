# Écoles et piscines de l'arrondissement de Muret

À combien de minutes d'une piscine couverte sont les 111 écoles élémentaires de l'arrondissement de Muret (Haute-Garonne) ? Étude d'accessibilité par analyse de réseau, réalisée dans QGIS en décembre 2026 pour une mise en situation SIG.

**Voir le site :** https://vladtheinhaler38.github.io/portfolio-piscines-muret/

## Ce que contient l'étude

- Temps de trajet en car scolaire de chaque école vers la piscine la plus proche, puis les 2ᵉ et 3ᵉ (79 bassins couverts dans 7 départements).
- Zones à 15 et 30 minutes de la piscine de Muret.
- Zones de l'arrondissement à plus de 15 minutes de toute piscine couverte (86 % de la surface).
- Apport de la piscine en construction à Auterive : 28 écoles changent de piscine et la surface à 15 minutes ou moins passe de 235,7 à 442,7 km².

## Méthode en bref

- Réseau BD TOPO 2026 des 7 départements, sans autoroute ni péage, vitesse du car à 80 % de la vitesse autorisée, sens de circulation respecté.
- Matrices origine-destination et zones de desserte avec QNEAT3, sélections et calculs en expressions QGIS et PyQGIS.
- Quatre cartes A4 en mises en page QGIS avec thèmes de carte.

## Contenu du dépôt

| Chemin | Contenu |
|---|---|
| `index.html` | La page du projet (HTML, CSS et JavaScript, sans dépendance) |
| `assets/cartes/` | Les 4 cartes en JPG (grand format et vignettes) |
| `fichiers/` | Les cartes en PDF (A4 paysage) et les tableaux de résultats (XLSX) |

Pour l'ouvrir en local, il suffit d'ouvrir `index.html` dans un navigateur.

## Sources des données

- IGN – BD TOPO 2026 (réseau routier) et ADMIN EXPRESS (limites administratives).
- Éducation nationale – annuaire de l'éducation (écoles).
- Data ES – recensement des équipements sportifs (piscines).

## Outils

QGIS 3.44, QNEAT3, PyQGIS, Excel. Un assistant IA (Claude, d'Anthropic) a servi pour les scripts PyQGIS, une partie des calculs, la rédaction et la création de cette page.

## Auteur

Hugo Pellissier
