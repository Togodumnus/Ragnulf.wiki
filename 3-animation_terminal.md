A défaut d'un un visualiseur 3D, nous avons décidé de réaliser une animation ascii en sortie dans le terminal afin que l'utilisateur aie une vue claire du mouvement qu'il doit effectuer à chaque étape pour résoudre son rubik's cube. 

![animation](https://gitlab.univ-nantes.fr/E132397K/Ragnulf/uploads/b0ffeb96175a753455e9d874461502a8/animation.gif)

À lancer sous Unix avec :
```bash
python poqb.py --tuto --moves [--auto] [--speed 0.5]
```

La vitesse par défaut du tuto en mode auto pour l'utilisateur est de 2 mouvements/s, mais pour une résolution optimale, l''utilisateur devrait paramétrer la vitesse à 0.5 mouvements/s, soit 1 mouvement toute les 2 secondes.