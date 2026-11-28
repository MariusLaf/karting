# Karting

Jeu de kart vu de dessus, dans le navigateur (ordinateur et mobile) : circuits à débloquer, fantôme, adversaires, éditeur de circuits, et multijoueur jusqu'à 6 sans compte.

## Jouer
Ouvrir `index.html`, ou la page publiée sur GitHub Pages.

## Multijoueur
1. Chacun ouvre **MULTIJOUEUR** et tape son nom (mémorisé sur l'appareil).
2. Un joueur fait **CRÉER UNE SALLE** et donne le code à 4 lettres ; les autres le tapent puis **REJOINDRE**.
3. L'hôte choisit le circuit et appuie sur **DÉPART** (3 tours).
4. À l'arrivée, le classement se complète en direct et l'hôte peut **REJOUER**.

Pour l'instant, la connexion n'est fiable que si les joueurs sont sur le même réseau.

La salle dépend de l'hôte : s'il quitte, elle se ferme. La mise en relation passe par le serveur public gratuit de PeerJS (sans garantie de disponibilité), puis les joueurs communiquent directement en WebRTC, ce qui expose leur adresse IP aux autres. Certains réseaux d'entreprise ou mobiles peuvent bloquer la connexion.

## Publier sur GitHub Pages
1. Créer un dépôt **public** `karting` et y pousser ce dossier sur la branche `main`.
2. Dans le dépôt : *Settings → Pages → Deploy from a branch → `main` / `(root)`*.
3. La page apparaît après une à deux minutes sur `https://<compte>.github.io/karting/`.

## Dépendance
PeerJS 1.5.4 est inclus (`peerjs.min.js`, licence MIT : `peerjs.LICENSE`).
