# GeoJSON des îles françaises et des territoires d'outre-mer

Les contours de **564 îles françaises**, de **223 communes** et des **13 territoires d'outre-mer**, en
GeoJSON prêt à ouvrir dans QGIS, Leaflet, Mapbox, kepler.gl, Observable ou PostGIS. Une île, un fichier.

Guadeloupe, Martinique, Guyane, La Réunion, Mayotte, Saint-Pierre-et-Miquelon, Saint-Barthélemy,
Saint-Martin, Wallis-et-Futuna, Polynésie française, Nouvelle-Calédonie, Terres australes et
antarctiques françaises, Clipperton. Chaque territoire est livré avec ses communes, ses îles nommées et
une version allégée là où la précision le permet.

Aucune géométrie n'est dessinée à la main : tout vient de l'IGN, de la DTSI-SGT de Nouvelle-Calédonie,
du gouvernement de la Polynésie française et d'Etalab. Pour chaque territoire, c'est la source la plus
précise qui existe qui a été retenue.

## Ce que contient le dépôt

| Dossier | Fichier | Objets | Taille |
|---|---|---:|---:|
| `iles/` | un fichier par île, rangé par archipel | 564 | 101 Mo |
| `territoires/` | `outre-mer_territoires.geojson` | 13 | 71 Mo |
| `territoires/` | `outre-mer_territoires-5m.geojson` | 13 | 16 Mo |
| `territoires/` | `outre-mer_provinces-nc.geojson` | 3 | 30 Mo |
| `territoires/` | `outre-mer_taaf-districts.geojson` | 5 | 2,3 Mo |
| `communes/` | `outre-mer_communes.geojson` | 223 | 82 Mo |
| `communes/` | `outre-mer_communes-5m.geojson` | 223 | 21 Mo |
| `territoires/` | `index.csv` | 13 | 4 Ko |
| `iles/` | `index.csv` | 564 | 60 Ko |

## Les îles, une par une

`iles/` contient un GeoJSON par île, nommé d'après son nom : `iles/guadeloupe/marie-galante.geojson`,
`iles/nouvelle-caledonie/lifou.geojson`, `iles/polynesie/societe/bora-bora.geojson`. Chaque
fichier est autosuffisant — une `FeatureCollection` à un seul objet, avec son `bbox`, son archipel, sa
commune, son type et sa superficie — et se charge seul, sans le reste du jeu.

```
iles/
  index.csv                  la liste des 564 îles
  guadeloupe/                52 îles
  martinique/                52 îles
  nouvelle-caledonie/       198 îles
  polynesie/
    societe.geojson          les 14 îles en un seul fichier
    societe/                 14 fichiers
    marquises/               16 îles
    tuamotu-gambier/         86 îles
    australes/               12 îles
  terres-australes/
    kerguelen/ crozet/ amsterdam-saint-paul/ iles-eparses/
  ...
```

414 îles ont un **contour**, extrait des limites officielles. 150 autres ne sont connues que par un
**point** : aucune source publique ne publie leur tracé, et le fichier porte `"geometrie": "point"` pour
que ce soit clair. Aucune de ces 150 n'est dessinée au hasard.

Les surfaces sont géodésiques (ellipsoïde WGS 84). Quelques vérifications : Basse-Terre 846,8 km²,
Grande-Terre 592,0 km², Lifou 1 135,7 km², Grande Terre de Kerguelen 6 677,9 km², Europa 24,0 km².

## Les 13 territoires

| Code INSEE | Territoire | Statut | Aire | Source |
|---|---|---|---:|---|
| 971 | Guadeloupe | DROM | 1 633,61 km² | IGN, non généralisé |
| 972 | Martinique | DROM | 1 086,47 km² | IGN, non généralisé |
| 973 | Guyane | DROM | 83 128,87 km² | IGN, non généralisé |
| 974 | La Réunion | DROM | 2 503,68 km² | IGN, non généralisé |
| 975 | Saint-Pierre-et-Miquelon | COM | 219,68 km² | Etalab, 5 m |
| 976 | Mayotte | DROM | 366,46 km² | IGN, non généralisé |
| 977 | Saint-Barthélemy | COM | 20,37 km² | Etalab, 5 m |
| 978 | Saint-Martin | COM | 53,48 km² | Etalab, 5 m |
| 984 | Terres australes et antarctiques françaises | Territoire d'outre-mer | 345 176,21 km² | Etalab, 5 m |
| 986 | Wallis-et-Futuna | COM | 139,21 km² | Etalab, 5 m |
| 987 | Polynésie française | COM | 3 466,89 km² | Gouvernement de la Polynésie, non généralisé |
| 988 | Nouvelle-Calédonie | Collectivité *sui generis* | 18 352,64 km² | DTSI-SGT, non généralisé |
| 989 | Île de Clipperton | Propriété domaniale de l'État | 8,85 km² | Etalab, 5 m |

456 156 km² au total, dont 337 476 km² pour la seule Terre Adélie — un secteur antarctique dont la
souveraineté est gelée par le traité de 1959. Hors Antarctique, 118 680 km².

« DOM-TOM » n'existe plus depuis 2003. Les treize relèvent de quatre régimes distincts : DROM
(article 73), COM (article 74), Nouvelle-Calédonie (titre XIII), TAAF et Clipperton (article 72-3). Le
champ `statut` du GeoJSON porte ces précisions.

## Les communes

223 communes et subdivisions, du code INSEE au nom de commune : 32 en Guadeloupe, 34 en Martinique,
22 en Guyane, 24 à La Réunion, 17 à Mayotte, 33 en Nouvelle-Calédonie, 48 en Polynésie, 3 à
Wallis-et-Futuna, 2 à Saint-Pierre-et-Miquelon, 1 à Saint-Barthélemy, 1 à Saint-Martin, 5 districts des
TAAF, 1 pour Clipperton.

Les populations ne sont fournies que pour les DROM (INSEE 2023, via l'IGN). Elles sont absentes des
sources pour les COM ; le champ est omis, jamais rempli à zéro.

## Le format

EPSG:4326, longitude en premier, anneaux extérieurs antihoraires, tous les objets en `MultiPolygon`.
Chaque objet porte sa provenance : `source`, `source_url`, `producteur`, `licence`, `generalisation`,
`date_source`, `methode`.

Les fichiers sans suffixe conservent la géométrie d'origine. Les fichiers `-5m` sont une version
homogène à 5 mètres, quatre fois plus légère, pour le web et la cartographie. L'écart réel entre les
deux est mesuré territoire par territoire : 11 m en Guadeloupe, 44 m en Nouvelle-Calédonie, 83 m en
Polynésie, 128 m en Guyane où des îlots disparaissent de la version généralisée.

GitHub refuse les fichiers de plus de 100 Mo. Les nôtres restent en dessous, 82 Mo au maximum.

## D'où viennent les données

| Source | Territoires | Licence |
|---|---|---|
| [IGN — ADMIN EXPRESS COG 2026](https://geoservices.ign.fr/adminexpress) | 5 DROM | Licence Ouverte 2.0 |
| [DTSI-SGT Nouvelle-Calédonie](https://georep-dtsi-sgt.opendata.arcgis.com) | 988 | Licence Ouverte 2.0 |
| [Géographie administrative de la Polynésie française](https://www.data.gouv.fr/datasets/geographie-administrative-de-la-polynesie-francaise) | 987 | Licence Ouverte 2.0 |
| [Etalab — Contours administratifs 2026](https://www.data.gouv.fr/datasets/contours-administratifs) | 975, 977, 978, 984, 986, 989 | ODbL 1.0 |
| [OpenStreetMap](https://www.openstreetmap.org) | noms des îles | ODbL 1.0 |

Mention à afficher : « Source : IGN ADMIN EXPRESS COG 2026 (Licence Ouverte 2.0), DTSI-SGT,
Gouvernement de la Polynésie française, et Etalab — Contours administratifs 2026 (ODbL 1.0) ».
Le détail est dans [LICENCE.md](LICENCE.md).

## Ce qui est vérifié

Les 564 fichiers d'îles comme les fichiers de territoires ont été contrôlés un par un : anneaux fermés,
aucun sommet dupliqué, aucune géométrie invalide, sens des anneaux conforme, `bbox` exacte, identifiants
uniques. L'union des communes redonne exactement le territoire, sur les treize, à 0,000 km² près.

## Ce qui ne va pas

- **Quatre COM, les TAAF et Clipperton restent à 5 m.** Aucune source plus précise n'est publiée.
- **150 îles n'ont qu'un point**, faute de contour publié.
- **Terre Adélie** est bornée au parallèle 85,05 °S dans la source, pas au pôle.
- **Saint-Martin** ne contient que la partie française de l'île ; **Clipperton** inclut le lagon
  (8,85 km² contre 1,7 km² de terre émergée).
- **La source calédonienne est imparfaite** : 15 communes avaient une géométrie invalide, réparée sans
  perte de surface. Deux paires de communes se chevauchent sur moins d'un mètre carré.
- Le champ `superficie_cadastrale_ha` des communes est la superficie *cadastrale INSEE*, qui peut
  beaucoup différer de la surface géographique. Pour une aire, utiliser `area_km2`.

## Questions fréquentes

**Comment obtenir le contour d'une commune de Guadeloupe en GeoJSON ?**
Chargez `communes/outre-mer_communes.geojson` et filtrez sur `code_insee` commençant par `971`. Pour une
seule commune, `iles/index.csv` et `territoires/index.csv` donnent les codes.

**Quelle est la différence entre les fichiers `-5m` et les autres ?**
Les `-5m` sont une version généralisée à 5 mètres, homogène sur les treize territoires. Les autres
conservent la géométrie d'origine, parfois 80 m plus fine. Les `-5m` suffisent pour du web.

**Pourquoi certaines îles n'ont-elles qu'un point ?**
Parce qu'aucune source publique ne publie leur contour. Elles existent, leur position est certaine, mais
leur tracé n'est pas disponible. Le champ `geometrie` vaut `point` et `area_km2` est nul.

**Les données sont-elles à jour ?**
Millésime 2026 pour l'IGN et Etalab, 2024 pour la Nouvelle-Calédonie, 2022 pour la Polynésie. Le champ
`date_source` de chaque objet donne la date exacte.

**Peut-on les utiliser dans un logiciel de cartographie ou un site web ?**
Oui, sans conversion : QGIS, ArcGIS, Mapbox GL, Leaflet, OpenLayers, kepler.gl, Observable, PostGIS
(`ST_GeomFromGeoJSON`) lisent ces fichiers directement, sans préciser de projection.

**Existe-t-il un équivalent Shapefile ?**
Non, et ce n'est pas prévu : le GeoJSON est un format ouvert, lisible sans logiciel et sans limite de
taille de champ, ce que le Shapefile n'est pas.

**Peut-on les utiliser commercialement ?**
Oui sous réserve de la mention de source. Attention : l'ODbL impose un partage à l'identique pour les
données issues d'Etalab et d'OpenStreetMap.

## Licence

Données sous Licence Ouverte 2.0 (IGN, DTSI-SGT, gouvernement de la Polynésie) et ODbL 1.0 (Etalab,
OpenStreetMap). Le détail par territoire et la mention à afficher sont dans [LICENCE.md](LICENCE.md).
