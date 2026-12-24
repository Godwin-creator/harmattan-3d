# Harmattan, monde de sable

Un monde 3D interactif dans le navigateur : des dizaines de milliers de grains de sable, simulés par la carte graphique, volent dans le vent d'harmattan puis forment un tourbillon, un baobab, des dunes et le mot « Lomé ».

**Site en ligne :** https://godwin-creator.github.io/harmattan-3d/

## Comment l'utiliser

- **Sur PC :** bouge la souris pour souffler sur le sable, clique pour lancer une rafale, glisse pour tourner autour, molette pour zoomer.
- **Sur téléphone :** pose un doigt pour souffler, deux doigts pour tourner ou zoomer, touche une fois pour une rafale.
- Les boutons en bas changent la forme du sable. « Voir le calcul » affiche la texture où sont stockées les positions des grains.

## Techniques

- **Simulation de particules sur la carte graphique (GPGPU) :** positions et vitesses de chaque grain stockées dans des textures, recalculées à chaque image par deux shaders. 65 536 grains sur PC, 25 600 sur téléphone.
- **Bruit de curl :** un champ de vecteurs sans divergence qui donne au vent des tourbillons naturels.
- **Formes générées par code :** baobab, dunes et lettres sont des nuages de points calculés par des fonctions, sans modèle 3D.
- **Rayons de soleil volumétriques :** passe de silhouettes puis flou radial vers le soleil.
- **Post-traitement :** ondulation de chaleur, vignettage, grain de film.
- **Qualité adaptative :** la page mesure ses images par seconde et baisse la résolution si l'appareil peine.

Pile : HTML, CSS et JavaScript sans étape de build, [Three.js](https://threejs.org) 0.147 chargé depuis jsDelivr.

## Lancer en local

```bash
python3 -m http.server 8080
# puis ouvrir http://localhost:8080
```

## Vérification et mise en ligne automatiques

GitHub Pages publie le site depuis la branche `main`. GitHub Actions s'occupe des contrôles :

1. à chaque envoi, il vérifie le HTML, les fichiers référencés et la syntaxe JavaScript (`scripts/check.mjs`) ;
2. il ouvre la page dans Chrome sans écran et échoue si elle affiche une erreur ou ne démarre pas (`scripts/smoke.mjs`) ;
3. après chaque publication de Pages, il ouvre le site en ligne et refait le même contrôle.

## Crédits

- Police Archivo, Google Fonts (SIL Open Font License).
- Three.js, licence MIT.
- Démo conçue avec Claude pour Komi Godwin EDOH BEDI, décembre 2026.

## Licence

Code sous licence MIT, voir [LICENSE](LICENSE).
