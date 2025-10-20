# Labyrinthe avec Reconnaissance Vocale

Un jeu de labyrinthe en Java avec système de reconnaissance vocale utilisant LIUM SpkDiarization pour détecter les locuteurs et leurs genres.

## Description

Ce projet combine un jeu de labyrinthe 2D avec un système de reconnaissance vocale. Le joueur peut naviguer dans un labyrinthe en utilisant les commandes clavier (ZQSD), et le jeu intègre une analyse audio pour détecter le nombre de locuteurs et leur genre (masculin/féminin).

## Fonctionnalités

- **Jeu de labyrinthe** avec graphismes 2D
- **Reconnaissance vocale** via LIUM SpkDiarization
- **Détection du nombre de locuteurs** dans un enregistrement audio
- **Identification du genre** des locuteurs (homme/femme)
- **Menu principal** avec interface graphique
- **Déplacements fluides** du personnage avec animations

## Technologies

- **Java** - Langage principal
- **Swing** - Interface graphique
- **LIUM SpkDiarization 4.2** - Reconnaissance vocale
- **Java Sound API** - Enregistrement audio

## Structure du projet

```
src/
├── main/
│   └── java/
│       ├── controller/     # Contrôleurs (Menu, Tiles)
│       ├── gui/            # Interface graphique (Menu, Jeu, Player)
│       └── model/          # Logique métier (Labyrinthe, Audio)
└── resources/              # Images et fichiers audio
```

## Installation

1. Clonez le dépôt et téléchargez [LIUM_SpkDiarization-4.2.jar](https://git-lium.univ-lemans.fr/Meignier/lium-spkdiarization/blob/master/jar/LIUM_SpkDiarization-4.2.jar) et placez-le dans le dossier du projet

2. Compilez le projet :
```bash
javac src/main/java/gui/Main.java
```

3. Lancez le jeu :
```bash
java src.main.java.gui.Main
```

## Utilisation

### Commandes du jeu
- **Z** : Déplacement vers le haut
- **Q** : Déplacement vers la gauche
- **S** : Déplacement vers le bas
- **D** : Déplacement vers la droite

### Enregistrement audio
Le système enregistre automatiquement 10 secondes d'audio via le microphone et génère un fichier d'analyse dans [`src/resources/RecordAudio.txt`](src/resources/RecordAudio.txt).

## Classes principales

- [`Main`](src/main/java/gui/Main.java) - Point d'entrée de l'application
- [`Menu`](src/main/java/gui/Menu.java) - Menu principal du jeu
- [`LabyrintheJeu`](src/main/java/gui/LabyrintheJeu.java) - Fenêtre du jeu
- [`Player`](src/main/java/gui/Player.java) - Gestion du personnage
- [`Labyrinthe`](src/main/java/model/Labyrinthe.java) - Structure du labyrinthe
- [`Micro_Model`](src/main/java/model/Micro_Model.java) - Enregistrement audio
- [`Analyse_audio`](src/main/java/model/Analyse_audio.java) - Analyse des locuteurs

## Configuration système

Le script [`test.sh`](src/main/java/model/test.sh) détecte automatiquement le système d'exploitation :
- **Linux** : Utilise `/usr/bin/java`
- **Windows** : Utilise `cmd`

## Auteurs

Voir [AUTHORS.md](AUTHORS.md) pour la liste complète des contributeurs.

## Licence

Ce projet est sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

