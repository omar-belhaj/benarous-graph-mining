# Ben Arous : Forest-Road-Urban Graph Mining

Graph-mining analysis of forest patches, the road network and urban zones in the **Ben Arous governorate (Tunisia)**, with an interactive web map.

🗺️ **Interactive map:** https://omar-belhaj.github.io/benarous-graph-mining/

Academic project - M2 Artificial Intelligence & Big Data, Université Paris Dauphine-PSL.  
Pipeline: Google Colab (Python, GeoPandas, NetworkX, PyTorch) → QGIS → qgis2web (Leaflet).

---

## Objective

Assess how mapped roads interact with forests and how well forests are connected to urban zones through the road network:

- **forest-road overlap**: which forest patches are crossed by roads,
- **urban-forest network access**: shortest mapped road distance from towns to forests,
- **critical road-segment failures**: which single road section disconnects towns from forests.

## Data

| Layer | Content | Features |
|---|---|---|
| `FOR_BA32` | Forest inventory polygons | 485 |
| `RTE_BA32` | Road lines (no class or ID attributes) | 5,218 lines |
| `ZU_BA32` | Urban zones | 47 |
| `adm_ba32` | Administrative units (outline only) | 12 |

CRS: **EPSG:32632 (WGS 84 / UTM zone 32N)**. Source data were provided for the course and are **not included** in this repository.

**Data limitations:** roads have no class field (a highway and a track are treated identically); `FOR_IDE` repeats (468 distinct values for 485 patches), so a synthetic `forest_id` is used; the forest inventory has no dates, so the analysis measures **road presence, not deforestation**.

## Repository structure

```
notebook/   BenArousGraphMining.ipynb   executed notebook (S1-S8, interpretations in English)
outputs/    GeoPackage (EPSG:32632) + GeoJSON layers (EPSG:4326)
qgis/       QGIS project (symbology, aliases, pop-ups)
docs/       qgis2web export served by GitHub Pages
```

## Methods and main results

| Session | Method | Key result |
|---|---|---|
| **S1** Road graph | Noded road graph (junctions = nodes, sections = edges weighted in metres); forests and urban zones snapped to nearest road | 4,779 nodes, 5,585 edges, 49 components; largest holds all 47 urban zones and 440/485 forests |
| **S2** Road pressure | `gpd.sjoin` + `intersection.length`; weighted betweenness | 198 patches (40.8%) crossed, covering 77.9% of forest area; 154.8 km of road inside forests; none of the top-20 central junctions within 500 m of a forest |
| **S3** Link ranking | Forest graph (patches ≤ 300 m); Common Neighbours, Jaccard, Adamic-Adar evaluated by ROC-AUC on held-out links | 1,355 links; AUC ≈ 0.95 vs random non-links, Adamic-Adar best (0.848) vs nearby non-links; top-ranked gaps flagged for inspection |
| **S4** Motifs | Triangles, transitivity vs 50 degree-preserving random graphs (`double_edge_swap`) | Transitivity 0.422 vs 0.029 ± 0.003 (z ≈ 154), driven by spatial proximity; patch 328 is a hub (degree 45, clustering 0.10) linking 5 separate groups |
| **S5** Matched profiles | Random walk; neighbour road-exposure vectors; cosine similarity | Patches 56 and 77 share degree 6 and are both uncrossed, yet 83% vs 17% of their neighbours are crossed (cosine 0.385) |
| **S6** Road failure | `nx.bridges`; single-edge removal, critical bridge vs similar-length non-bridge | Critical bridge (1,215 m) removes 20.3% of urban-forest pairs while S_edge = 0.979; control removes none (S_edge = 1.000) |
| **S7** GNN | 1-/2-hop message passing; median baseline vs MLP vs 2-layer GCN, spatial (eastern) hold-out | No model beats the median baseline (MAE 24.8 m/ha): geometry and position do not predict mapped road density — an honest negative result |
| **S8** Synthesis | Typed forest-road-urban graph; multi-source Dijkstra from urban zones; access classes | Median network distance 4.43 km (1.86× straight line); distance to towns does not differ across access classes (Kruskal-Wallis p = 0.28); 45 patches unlinked to the urban network |

## Web map

The map shows forest road-access classes, critical bridges (coloured by lost urban-forest pairs), the S6 critical bridge vs control, S3 connectivity gaps, the S4 hub patch, the S5 matched pair, top betweenness junctions and urban zones. Click a feature to open its pop-up.

<p align="center">
  <img src="screenshots/sc1.png" width="800">
</p>

<p align="center">
  <img src="screenshots/sc2.png" width="800">
</p>

## Limitations

1. Roads carry no class or attribute; access links are nearest-point snaps, not real entrances or travel times.
2. The road network is clipped at the governorate boundary, so some "unlinked" forests may be connected outside Ben Arous; the inventory has no dates, so no change over time can be inferred.

## Reproduce

1. Open `notebook/BenArousGraphMining.ipynb` in Google Colab.
2. *Runtime → Run all* and upload `BenArous_Source_UTM32N.zip` when prompted (≈ 2 min; S2 betweenness is the slowest step).
3. The last cell downloads `BenArous_outputs.zip` (GeoPackage + GeoJSON) for QGIS.

## Author

**Omar Belhaj** - M2 AI & Big Data, Université Paris Dauphine-PSL · [GitHub](https://github.com/omar-belhaj) · [LinkedIn](https://www.linkedin.com/in/belhajomar/)
