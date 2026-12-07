# Khalil-Lab : Asservissement automatique continu

Simulateur web d'automatique continue (transformée de Laplace, PID, analyse fréquentielle), inspiré du logiciel de TP SYNUM 2. Un seul fichier HTML, sans installation ni dépendance : il suffit de l'ouvrir dans un navigateur.

*Single-file web simulator for continuous control systems (Laplace, PID, frequency analysis). Open `index.html` in any browser.*

## Démo

Une fois GitHub Pages activé : [`https://<ton-pseudo>.github.io/<nom-du-repo>/`](https://khalilbelgacem.github.io/autoasservis/)

## Systèmes simulés (8 modes)

| Système | Modes | Particularité du modèle |
|---|---|---|
| Moteur à courant continu | vitesse, position | moteur exact (R, L, Kt, Ke, J, f) |
| Antenne parabolique | azimut, élévation | réducteur, inertie de la charge, résonance du réflecteur |
| Radar de surveillance | balayage, poursuite | balayage réel, cible à poser et à détecter |
| Drone quadrirotor | altitude, tangage | masse et traînée, retard des rotors |

Chaque système a ses propres paramètres physiques, sa fonction de transfert G(s) et sa chaîne de blocs.

## Fonctionnalités

- Schéma bloc du PID filtré et chaîne physique propre à chaque système
- Fonctions de transfert exactes, pôles de la boucle fermée, stabilité
- Réponse temporelle (échelon, rampe, sinusoïde), perturbation, saturation de l'actionneur
- Diagrammes de Bode, Nyquist, Black, marges de phase et de gain
- Plan des pôles et zéros, tableau de précision (Kp, Kv, Ka, erreurs)
- Réglage optimal et auto-réglage du PID
- Animation du système : moteur, antenne, radar avec cible, drone
- Thème sombre « console de contrôle » et thème clair

## Utilisation

1. Télécharger ou cloner le dépôt.
2. Ouvrir `index.html` dans un navigateur (Chrome, Edge, Firefox). Internet n'est utile que pour les polices.

## Hypothèses

Les valeurs du moteur (K ≈ 508 tr/min/V, τ ≈ 22 ms) viennent de mesures de TP sur SYNUM 2. Les rapports de réduction, inerties et masses des autres systèmes sont des valeurs réalistes choisies pour l'exemple.

## Licence

MIT, voir `LICENSE`.
