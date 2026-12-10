# Pierre, Feuille, Ciseaux

Un petit jeu **Pierre, Feuille, Ciseaux** (Rock, Paper, Scissors) où vous jouez contre le bot.

Ce projet contient :
- `projet2.py` : la version console originale en Python (non modifiée).
- `index.html`, `style.css`, `script.js` : une interface web simple (front end) pour jouer dans le navigateur.

## Règles du jeu

- **Pierre** bat **Ciseaux**
- **Ciseaux** bat **Feuille**
- **Feuille** bat **Pierre**
- Si les deux choix sont identiques, c'est une **égalité**.

## Lancer la version Python (console)

### Prérequis
- Python 3 installé

### Exécution

1. Ouvrez un terminal dans le dossier du projet.
2. Lancez la commande :

```bash
python projet2.py
```

3. Tapez `pierre`, `feuille` ou `ciseaux` pour jouer.
4. Tapez `quitter` pour arrêter la partie et afficher le score final.

## Lancer le front end (navigateur)

Aucune installation n'est nécessaire.

1. Ouvrez le fichier `index.html` dans votre navigateur (double-clic).
2. Cliquez sur **Pierre**, **Feuille** ou **Ciseaux** pour jouer.
3. Utilisez le bouton **Recommencer** pour remettre les scores à zéro.

## Structure du projet

```text
.
├── projet2.py      # Jeu original en Python (console)
├── index.html      # Structure de la page web
├── style.css       # Styles du front end
├── script.js       # Logique du jeu côté navigateur
└── README.md       # Documentation du projet
```

## Remarque

Le fichier `projet2.py` est conservé tel quel. Le front end reprend la même logique de jeu pour une utilisation plus visuelle.
