A défaut d'un un visualiseur 3D, nous avons décidé de réaliser une animation ascii en sortie dans le terminal afin que l'utilisateur aie une vue claire du mouvement qu'il doit effectuer à chaque étape pour résoudre son rubik's cube. 

![animation](https://gitlab.univ-nantes.fr/E132397K/Ragnulf/uploads/b0ffeb96175a753455e9d874461502a8/animation.gif)

À lancer sous Unix avec :
```bash
python poqb.py --tuto --moves [--auto] [--speed 1]
```

La vitesse par défaut du tuto en mode auto pour l'utilisateur est de 0.5 mouvements/s, ce qui nous semble parfait pour une résolution optimale, mais si l'utilisateur est plus à l'aise avec la manipulation de son cube, ou au contraire a plus de mal, il a la possibilité d'augmenter ou de diminuer la vitesse via le param `--speed <speed>`