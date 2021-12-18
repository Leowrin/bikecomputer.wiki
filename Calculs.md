## Spécificités

Le signal GPS n'étant pas garanti tout au long d'un parcours, je ne calcule pas la force exercée par le cycliste pour réaliser un dénivelé mais directement l'énergie potentielle requise. Les forces de frottement de l'air et des pneus ne peuvent être calculées qu'avec la vitesse du vélo. En cas de perte momentanée du signal GPS, des mesures de [correction](https://github.com/Leowrin/bikecomputer/wiki/Calculs#correction-des-mesures) peuvent être faites. Je fais l'hypothèse que dans la région, la majorité de l'énergie nécessaire vient du relief, et pas de la résistance au vent. Le calcul de l'énergie potentielle est donc prioritaire.

## Formules

### Coordonnées GPS et altitude

* Les coordonnées WGS84 du GPS sont converties en coordonnées lv95, grâce aux [formules](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwjX242zxNn0AhVl8LsIHWsUBAYQFnoECAIQAQ&url=https%3A%2F%2Fwww.swisstopo.admin.ch%2Fcontent%2Fswisstopo-internet%2Ffr%2Ftopics%2Fsurvey%2Freference-systems%2Fswitzerland%2F_jcr_content%2FcontentPar%2Ftabs%2Fitems%2Fdokumente_publikatio%2FtabPar%2Fdownloadlist%2FdownloadItems%2F516_1459343097192.download%2Fch1903wgs84_f.pdf&usg=AOvVaw2wCAyEdCP3e0GxUh4LbiW0) de swisstopo.
* L'altitude ne peut pas se mesurer directement, car la pression peut varier au niveau de la mer. Par contre la variation d'altitude peux se mesurer selon cette formule : ∆h[m] ~ ∆P[Pa] / 12.

### Vitesse
* Comme l’échantillonnage de la position et de l'altitude se fait une fois par seconde, la différence de position en mètres correspond à la vitesse en [m/s].

### Forces
* Les forces de frottement de l'air et de roulement sont données par ces formules:
  * Fa = 1/2 * cw * A * v².
  * Fr = cr * m * g.
    > cw est le coefficient aérodynamique, A est la surface frontale du cycliste, v sa vitesse.
    > cr est le coefficient de roulement.
* Pour avoir un aperçu des valeurs que peuvent prendre ces coefficients, voir cette référence : https://www.sheldonbrown.com/rinard/aero/formulas.html, <br />
ou le graphe GeoGebra interactif que j'ai réalisé : https://www.geogebra.org/m/nxqevdnj.


### Puissance et énergie
* L'énergie potentielle est calculée avec la formule Epot = m * g * ∆h.
* L'énergie due aux frottements est calculée en multipliant les forces de frottements par le déplacement.
* Alors que l'énergie s'accumule, la valeur de la puissance correspond à la différence d'énergie entre deux mesures. Cela vient du fait qu'elles sont faites chaque secondes.


## Correction des mesures

### Dénivelé
L'altitude GPS et la différence de pression ont été envisagées pour mesurer une partie de l'énergie dépensée par le cycliste.
Néanmoins, le signal GPS, et la pression barométrique sont des mesures fortement soumises à des erreurs aléatoires, et après analyse des données venant des deux capteurs, il semble que le capteur barométrique soit un meilleur choix pour la mesure du dénivelé.

![Variation de l'altitude mesurée, par rapport à un point stationaire](https://github.com/Leowrin/bikecomputer/blob/838127b60191603034ec4ca45707d9925986ca08/logs/2021_11_21_13_23/deltaH.svg)

Comme présenté dans la figure ci-dessus, l'altitude mesurée varie plus fortement pour le capteur GPS que pour le capteur barométrique. C'est une première raison à son utilisation. La deuxième raison, est que le capteur de pression est bien plus constant et fidèle. Ci dessous, nous pouvons voir trois graphiques représentant (en premier) la puissance nécessaire en chaque instant afin de réaliser le dénivelé mesuré par le capteur GPS et le capteur barométrique, pour une masse de 90kg. En dessous se trouve l'intégrale des puissance positives, à savoir l'énergie nécessaire pour déplacer une masse de 90kg sur tous les dénivelés positifs.

![](https://github.com/Leowrin/bikecomputer/blob/838127b60191603034ec4ca45707d9925986ca08/logs/2021_11_21_13_23/energy_comparison.svg)
![](https://github.com/Leowrin/bikecomputer/blob/838127b60191603034ec4ca45707d9925986ca08/logs/2021_11_21_13_48/energy_comparison.svg)
![](https://github.com/Leowrin/bikecomputer/blob/838127b60191603034ec4ca45707d9925986ca08/logs/2021_11_21_14_18/energy_comparison.svg)

Alors que l'énergie pour le déplacement mesuré par GPS varie significativement, l'énergie "mesurée" par le capteur barométrique est quasi-constante au cours du temps et fidèle entre les répliques. Une mesure de correction relativement simple peut alors être réalisée. En additionnant à la courbe de l'énergie une courbe de signe opposé à celles illustrées ci dessus, nous devrions avoir une meilleure estimation de l'énergie dépensée sur un trajet. La courbe de compensation est légèrement inférieur à la pente la plus faible observée sur plusieurs mesures, afin de ne pas sous estimer l'effort.
Dans la figure ci dessous, l'énergie calculée à partir du capteur barométrique, après 1000 [s], atteint presque 5 [wh] comme dans les trois tests précédents. La correction permet d'être bien plus proche des 0 [wh] théorique.

![](https://github.com/Leowrin/bikecomputer/blob/b1e75aae1cf21141ba0350d3d10ed2afc679459e/images/correction_of_energy.svg)


### Position et vitesse
La correction des pertes de signal GPS est faite relativement simplement. 

- Si le signal GPS est perdu en cours de parcours, une droite est simulée entre le dernier et le premier point connu, les positions sont ensuite placées à équidistance entre eux, sur cette droite.

- Si le signal est perdu en début ou fin de parcours, les données manquantes sont remplacées par le premier ou le dernier point connu. Ceci corrige la position, mais pas la vitesse.

Exemple, sur l'image ci-dessous nous pouvons voir un trajet avec quelques trous, qui correspondent à des pertes de signal GPS:

![](https://github.com/Leowrin/bikecomputer/blob/ebb0fb3daeadae9fb65cff8d83b181972b1b2aa5/images/gps_to_correct.svg)

Après interpolation des points manquants nous obtenons ceci:

![](https://github.com/Leowrin/bikecomputer/blob/ebb0fb3daeadae9fb65cff8d83b181972b1b2aa5/images/gps_corrected.svg)

Cette méthode n'est pas parfaite, elle relie les points manquants par une droite. Or si la perte de données a lieu dans une courbe, cette méthode sous-estime la distance parcourue. Néanmoins si cette sous-estimation a lieu en descente, le cycliste ne fournit de toute manière pas de travail. Si elle a lieu en montée, la principale énergie du cycliste va à l'accumulation d'énergie potentielle, et la sous-estimation du déplacement peut-être négligée (hypothèse).