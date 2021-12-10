## Spécificités
Le signal GPS n'étant pas garanti tout au long d'un parcours, je ne calcule pas la force exercée par le cycliste pour réaliser un dénivelé mais directement l'énergie potentielle requise. Les forces de frottement de l'air et des pneus sont calculées car ne nécessitent

## Correction des mesures
Le signal GPS, et la pression barométrique sont des mesures fortement soumises à des erreurs aléatoires.
![Variation de l'altitude mesurée, par rapport à un point stationaire](logs/2021_11_21_13_23/deltaH.svg)


## Formules

* Les coordonnées WGS84 sont converties en coordonnées lv95, grâce aux [formules](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwjX242zxNn0AhVl8LsIHWsUBAYQFnoECAIQAQ&url=https%3A%2F%2Fwww.swisstopo.admin.ch%2Fcontent%2Fswisstopo-internet%2Ffr%2Ftopics%2Fsurvey%2Freference-systems%2Fswitzerland%2F_jcr_content%2FcontentPar%2Ftabs%2Fitems%2Fdokumente_publikatio%2FtabPar%2Fdownloadlist%2FdownloadItems%2F516_1459343097192.download%2Fch1903wgs84_f.pdf&usg=AOvVaw2wCAyEdCP3e0GxUh4LbiW0) de swisstopo
* La variation d'altitude peux se mesurer selon cette formule : ∆h[m] ~ ∆P[Pa] / 12
* Pour les forces exercées par le cycliste, voir cette référence : https://www.sheldonbrown.com/rinard/aero/formulas.html, <br />
ou le graphe GeoGebra interactif que j'ai réalisé : https://www.geogebra.org/m/nxqevdnj