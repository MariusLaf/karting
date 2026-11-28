# Karting

Jeu de kart vu de dessus, dans le navigateur (ordinateur et mobile) : circuits à débloquer, fantôme, adversaires, éditeur de circuits, et multijoueur jusqu'à 6 sans compte.

## Jouer
Ouvrir `index.html`, ou la page publiée sur GitHub Pages.

## Grands Prix
Spielberg, Monza, Silverstone, Monaco et Montréal, en versions simplifiées (bouton **GRANDS PRIX** de l'accueil). Tracés dérivés de [bacinger/f1-circuits](https://github.com/bacinger/f1-circuits), licence MIT : `circuits.LICENSE`.

## Installer sur Android
Ouvrir le jeu publié dans Chrome, menu **⋮**, puis **Installer l'application** (ou **Ajouter à l'écran d'accueil → Installer**). Le solo fonctionne ensuite sans connexion.

## Multijoueur
1. Chacun ouvre **MULTIJOUEUR** et tape son nom (mémorisé sur l'appareil).
2. Un joueur fait **CRÉER UNE SALLE** ; les autres la touchent dans la liste **SALLES OUVERTES**. En mode **PRIVÉE**, la salle n'apparaît pas : il faut donner son code à 4 lettres.
3. L'hôte choisit le circuit avec ◀ ▶ (les circuits du jeu, puis les siens créés dans **MES CIRCUITS**) et appuie sur **DÉPART** (3 tours). Les invités reçoivent le circuit pour la course, sans qu'il soit ajouté aux leurs.
4. À l'arrivée, le classement se complète en direct et l'hôte peut **REJOUER**.

Une salle **visible** (réglage par défaut) peut être rejointe par n'importe quelle personne qui ouvre le jeu.

La salle dépend de l'hôte : s'il quitte, elle se ferme. La mise en relation passe par le serveur public gratuit de PeerJS (sans garantie de disponibilité), puis les joueurs communiquent directement en WebRTC, ce qui expose leur adresse IP aux autres. Certains réseaux d'entreprise ou mobiles peuvent bloquer la connexion.

## Publier sur GitHub Pages
Chaque envoi sur la branche `main` publie le jeu (`.github/workflows/pages.yml`). Réglage du dépôt : *Settings → Pages → Source → GitHub Actions*.

## Dépendance
PeerJS 1.5.4 est inclus (`peerjs.min.js`, licence MIT : `peerjs.LICENSE`).

## Jouer entre réseaux différents
Il faut un serveur relais (TURN). Créer `turn.js` à côté de `index.html` :

```js
window.KART_ICE = [ /* liste iceServers du fournisseur */ ];
```

Ce fichier n'est pas dans le dépôt : son contenu est enregistré dans le secret GitHub `TURN_JS` (`gh secret set TURN_JS < turn.js`), ajouté au site à la publication. Il reste lisible par quiconque ouvre le jeu.
