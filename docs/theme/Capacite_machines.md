# Capacité des machines

## Technologie des mémoires vives

- *www.youtube.com/watch?v=ZJhbMFC0xgk*
DDR vs GDDR : Pourquoi 2 Types de Mémoires Vives !
- *www.youtube.com/watch?v=7Jk8FFFqLW0*   &nbsp;&nbsp; (45:06)
Cette limite physique va faire tomber Nvidia  
(historique des cartes graphiques)

## Capacité de ma machine
Voir ce que je peux utiliser sur ma machine.
*https://canirun.ai/*

Il faut connaitre :  
- sa RAM (CPU)  
- si carte graphique la mémoire GPU  
- la bande passante mémoire de votre ordinateur :hotsprings:  

```wmic memorychip get speed, capacity, manufacturer, partnumber```
  
Une fois ces données obtenues, vous pouvez utiliser un **calculateur de bande passante mémoire** en ligne ou appliquer la formule suivante pour obtenir le résultat en Go/s 

$$\small \text{Bande passante (Go/s)} = \frac{\text{Fréquence (MT/s)} \times \text{Largeur du bus (bits)} \times \text{Nombre de canaux}}{8 \times 1000}$$

