# Bataille Navale - Battleship game

## 🇬🇧 English

### Overview
A fully interactive **Battleship** game built in Java with a Swing GUI, developed as a group project at the University of Caen Normandy. The project implements the **MVC architecture** with a clean package organisation, two game modes (Human vs Human, Human vs AI), and custom Iterator design patterns.

**Group:** Andrea Gjoreska, Mehmet Tuna Ozkalkanli, Mila Bucevska, Ibtissame Zindine

### Project Structure
```
jeu/
├── modele/
│   ├── iterators/      # ShipIterator, ShipListIterator (Iterator design pattern)
│   ├── logics/         # BatailleNavale - main game logic, Cell, fireShot(), isOver()
│   ├── players/        # Player interface, Human, RandomPlayer, AbstractPlayer
│   ├── plays/          # Game flow management
│   └── ships/          # Abstract Ship class + concrete ships (Battleship, Destroyer, etc.) 
├── vue/                # Swing UI - GameView, CardLayout screens, grid buttons
├── controleur/         # Event listeners, MVC bridge, turn management
├── util/               # Abstract base classes
├── tests/              # Model unit tests (assert-based)
└── testsswing/         # Swing/UI tests
```

### Technologies Used
- **Java** - Core language
- **Swing** - Full graphical interface (CardLayout, JButton grids, event listeners)
- **MVC architecture** - Clean separation of model, view, and controller
- **Iterator design pattern** - `ShipIterator` (ship cell positions) and `ShipListIterator` (fleet iteration)
- **OOP** - Abstract classes, interfaces, inheritance (Ship hierarchy, Player hierarchy)
- **ANT** - Build automation

### Features
- Two 10×10 grids (one per player) with colour-coded feedback (hit, miss, sunk)
- Ship placement phase - click to place, toggle horizontal/vertical orientation
- Two game modes: **Human vs Human** and **Human vs AI**
- AI opponent using `RandomPlayer` with a slight move delay for UX
- `fireShot()` checks hits, calls `registerHit()` and `isShipSunk()` on the Ship model
- `isOver()` uses `ShipListIterator` to verify if all opponent ships are sunk
- `EcouteurModele` - view listens to model updates and repaints on change
- Grid buttons enabled/disabled automatically based on whose turn it is
- Full unit test coverage of the model and Swing components

### My Contributions
Andrea Gjoreska led the development of `modele/logics` (core game logic), `modele/players` (player types and AI), `modele/plays` (game flow), and `util` (abstract base classes), with support from teammates on other parts of the project.

### How to Run
1. Compile the project using ANT (`ant build`) or your IDE
2. Run the main class in `vue/` to launch the Swing interface
3. Enter player names, choose game mode, place your ships, and play

### Authors
Group project - L2, University of Caen Normandy, March 2025

---

## 🇫🇷 Français

### Présentation
Un jeu de **Bataille Navale** interactif en Java avec interface graphique Swing, réalisé en groupe à l'Université de Caen Normandie. Le projet implémente l'**architecture MVC** avec une organisation rigoureuse des packages, deux modes de jeu (Humain vs Humain, Humain vs IA) et le patron de conception Iterator.

**Groupe :** Andrea GjoreskaMehmet Tuna Ozkalkanli, Mila Bucevska, Ibtissame Zindine

### Structure du projet
```
jeu/
├── modele/
│   ├── iterators/      # ShipIterator, ShipListIterator (patron Iterator)
│   ├── logics/         # BatailleNavale - logique principale, Cell, fireShot(), isOver()
│   ├── players/        # Interface Player, Human, RandomPlayer, AbstractPlayer
│   ├── plays/          # Gestion du déroulement de la partie
│   └── ships/          # Classe abstraite Ship + navires concrets (Cuirassé, Destroyer, etc.)
├── vue/                # Interface Swing - GameView, CardLayout, grilles de boutons
├── controleur/         # Écouteurs d'événements, pont MVC, gestion des tours
├── util/               # Classes abstraites de base
├── tests/              # Tests unitaires du modèle (assert)
└── testsswing/         # Tests Swing/UI
```

### Technologies utilisées
- **Java** - Langage principal
- **Swing** - Interface graphique complète (CardLayout, grilles JButton, écouteurs d'événements)
- **Architecture MVC** - Séparation claire du modèle, de la vue et du contrôleur
- **Patron de conception Iterator** - `ShipIterator` (positions des cellules d'un navire) et `ShipListIterator` (itération sur la flotte)
- **POO** - Classes abstraites, interfaces, héritage (hiérarchie Ship, hiérarchie Player)
- **ANT** - Automatisation de la compilation

### Fonctionnalités
- Deux grilles de 10×10 (une par joueur) avec retour visuel coloré (touché, raté, coulé)
- Phase de placement des navires - clic pour placer, bouton pour basculer horizontal/vertical
- Deux modes de jeu : **Humain vs Humain** et **Humain vs IA**
- Adversaire IA (`RandomPlayer`) avec léger délai pour l'expérience utilisateur
- `fireShot()` vérifie les touches, appelle `registerHit()` et `isShipSunk()` sur le modèle Ship
- `isOver()` utilise `ShipListIterator` pour vérifier si tous les navires adverses sont coulés
- `EcouteurModele` - la vue écoute les mises à jour du modèle et se repeint automatiquement
- Activation/désactivation automatique des boutons de grille selon le tour
- Couverture complète de tests unitaires du modèle et des composants Swing

### Mes contributions
Andrea Gjoreska a dirigé le développement de `modele/logics` (logique principale du jeu), `modele/players` (types de joueurs et IA), `modele/plays` (déroulement de la partie) et `util` (classes abstraites de base), avec la collaboration des autres membres du groupe sur les autres parties du projet.

### Exécution
1. Compiler le projet avec ANT (`ant build`) ou votre IDE
2. Lancer la classe principale dans `vue/` pour ouvrir l'interface Swing
3. Saisir les noms des joueurs, choisir le mode de jeu, placer les navires et jouer

### Auteurs
Projet de groupe - L2, Université de Caen Normandie, mars 2025
