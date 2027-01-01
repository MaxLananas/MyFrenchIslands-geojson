## Petit dépôt GeoJson de toute les îles française 🇫🇷

**564 îles · 223 communes · 13 territoires · 1 dataset**

Du GeoJSON propre, du WGS84, des limites administratives et des milliers de coordonnées. De la Guadeloupe à Clipperton, en passant par la Polynésie et les TAAF.

Compatible QGIS, ArcGIS, Leaflet, Mapbox GL, OpenLayers, kepler.gl et PostGIS.

## What's inside ?

| Dataset | Contenu |
|---|---|
| `iles/` | 564 îles, un GeoJSON par île |
| `communes/` | 223 communes et subdivisions |
| `territoires/` | 13 territoires ultramarins |
| `*-5m` | Géométries simplifiées pour le web |
| `index.csv` | Index des îles et métadonnées |

## Coverage

Guadeloupe, Martinique, Guyane, La Réunion, Mayotte, Saint-Pierre-et-Miquelon, Saint-Barthélemy, Saint-Martin, Wallis-et-Futuna, Polynésie française, Nouvelle-Calédonie, TAAF et Clipperton. ABSOLUMENT PARTOUT. En cas de manquements de territoire ce qui n'est normalement pas le cas n'hésitez pas a ouvrir une PR ou une issues.

## Tech specs

- **Format :** GeoJSON (RFC 7946)
- **CRS :** EPSG:4326 / WGS84
- **Geometry :** MultiPolygon / Point
- **Coordinates :** Longitude, latitude
- **Surface :** km² (calcul géodésique)
- **Metadata :** identifiants, sources, licences et dates

414 îles disposent d'un contour géographique. Les 150 restantes sont référencées par coordonnées ponctuelles, faute de géométrie publique.

Deux niveaux de détail : géométries originales et versions `-5m`, optimisées pour les performances web.

## Data sources

Pas de géométrie sortie d'un chapeau : le dataset repose sur des sources open data.

| Source | Couverture | Licence |
|---|---|---|
| [IGN — ADMIN EXPRESS COG 2026](https://geoservices.ign.fr/adminexpress) | DROM | LO 2.0 |
| [DTSI-SGT](https://georep-dtsi-sgt.opendata.arcgis.com) | Nouvelle-Calédonie | LO 2.0 |
| [Gouvernement de Polynésie](https://www.data.gouv.fr/datasets/geographie-administrative-de-la-polynesie-francaise) | Polynésie | LO 2.0 |
| [Etalab](https://www.data.gouv.fr/datasets/contours-administratifs) | COM, TAAF, Clipperton | ODbL 1.0 |
| [OpenStreetMap](https://www.openstreetmap.org) | Référencement des îles | ODbL 1.0 |

## License & credits

Open data sous Licence Ouverte 2.0 et ODbL 1.0. Utilisation commerciale possible dans le respect des licences et obligations d'attribution.

Détails : [LICENCE.md](LICENCE.md).

---

*Made with data, geometry and probably too much time spent looking at maps.*
