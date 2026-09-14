# Zero Return

Shoot'em up 2D à défilement horizontal développé avec **Unity 6**.
Traversez un champ d'astéroïdes, esquivez les créatures de l'espace et retrouvez la baleine spatiale échouée.

> Projet réalisé dans le cadre du module **R4.A.13 – Programmation de jeux** (BUT Informatique, semestre 4).
> Basé sur le projet open source [codingLaboratory/SpaceQuest](https://github.com/codingLaboratory/SpaceQuest).

---

## Sommaire

- [Gameplay](#gameplay)
- [Commandes](#commandes)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Structure du projet](#structure-du-projet)
- [Architecture technique](#architecture-technique)
- [Crédits](#crédits)
- [Licence](#licence)

---

## Gameplay

Le vaisseau reste à l'écran pendant que le monde défile vers lui. L'objectif : survivre assez longtemps pour atteindre la baleine spatiale qui marque la fin du niveau.

- **Astéroïdes** — obstacles destructibles (5 PV). Les percuter coûte de la vie.
- **Critters** — petites créatures inoffensives. En détruire **plus de 15** fait apparaître un boss.
- **Boss** — alterne entre une phase de patrouille et des charges vers le joueur (100 PV, 20 dégâts au contact).
- **Énergie** — le boost consomme la jauge d'énergie, qui se régénère automatiquement au repos. Sous 10 points, le boost devient indisponible.
- **Baleine spatiale** — l'atteindre termine le niveau.

## Commandes

| Action | Clavier / Souris | Manette |
|---|---|---|
| Déplacement | `Z` `Q` `S` `D` ou flèches | Stick gauche / D-pad |
| Tir | `Maj droit` ou clic gauche | Bouton 1 (`B` sur Xbox) |
| Boost (maintenir) | `Espace` | Bouton 7 (`Start` sur Xbox) |
| Pause | `Échap` ou `P` | Bouton 9 |

> Le boost accélère le défilement du monde (`worldSpeed` × 7) tant que la touche est maintenue et que la jauge d'énergie n'est pas vide.

## Prérequis

- **Unity 6000.3.13f1** (Unity 6.3) — la version exacte est verrouillée dans `ProjectSettings/ProjectVersion.txt`
- Module de build **Windows / Mac / Linux** (ou WebGL pour une version navigateur)
- Un IDE C# : Visual Studio, Rider ou VS Code

## Installation

```bash
git clone https://github.com/Selmane94/ZeroReturn.git
```

1. Ouvrir **Unity Hub** → *Add project from disk* → sélectionner le dossier cloné.
2. Laisser Unity régénérer le dossier `Library/` (non versionné, premier import un peu long).
3. Ouvrir la scène `Assets/Scenes/MainMenu.unity` et lancer le mode Play.

Pour produire un exécutable : *File → Build Settings* → choisir la plateforme → *Build*. Les quatre scènes sont déjà déclarées dans la build list, `MainMenu` en premier.

## Structure du projet

```
Assets/
├── Animations/     Contrôleurs et clips (joueur, boss, critters, explosions)
├── Art/            Sprites et couches de parallaxe (layer1 → layer4)
├── Audio/          Musiques et effets sonores
├── Prefabs/        Astéroïde, ennemis, effets, projectiles, UI
├── Resources/      Matériaux chargés à l'exécution (mWhite pour le flash de dégâts)
├── Scenes/         MainMenu · Level1 · Level 1 Complete · GameOver
├── Scripts/
│   ├── Enemies/    Boss1, Critter1
│   ├── Menus/      MenuManager, MenuParallax
│   ├── Obstacles/  Asteroid, LostWhale
│   ├── Utils/      FlashWhite, FloatInSpace, DestroyWhenAnimationFinished
│   ├── Weapons/    PhaserWeapon, PhaserBullet
│   ├── AudioManager.cs
│   ├── GameManager.cs
│   ├── ObjectPooler.cs
│   ├── ObjectSpawner.cs
│   ├── ParallaxBackground.cs
│   ├── PlayerController.cs
│   └── UIController.cs
└── Settings/       Universal Render Pipeline (2D Renderer)
```

## Architecture technique

**Rendu** — Universal Render Pipeline en configuration 2D, avec post-processing via `DefaultVolumeProfile`.

**Singletons** — `GameManager`, `PlayerController`, `UIController`, `AudioManager` et `PhaserWeapon` exposent une instance statique, instanciée dans `Awake()` et détruite si un doublon apparaît.

**Défilement du monde** — `GameManager.worldSpeed` est la variable centrale du jeu : les couches de parallaxe (`ParallaxBackground`), les objets flottants (`FloatInSpace`), les critters et la cadence de spawn s'y réfèrent tous. Le boost et le game over se contentent de la modifier (7, 1 ou 0).

**Spawn par vagues** — `ObjectSpawner` parcourt une liste de `Wave` sérialisées (prefab, intervalle, nombre d'objets) et boucle en fin de liste. Les positions d'apparition sont tirées aléatoirement entre deux `Transform` repères.

**Object pooling** — les projectiles passent par `ObjectPooler` : ils sont désactivés plutôt que détruits, et le pool s'agrandit à la demande s'il est saturé.

**Retour visuel et sonore** — `FlashWhite` échange temporairement le matériau du sprite pour un flash blanc lors des dégâts ; `AudioManager.PlayModifiedSound()` applique un pitch aléatoire (0.7 – 1.3) pour éviter la répétition des sons d'impact.

**Entrées** — le projet est configuré en mode *Both* (ancien Input Manager + nouveau Input System). Le gameplay utilise l'API historique `Input.GetAxisRaw` / `Input.GetKeyDown`.

## Crédits

- Projet d'origine : [**SpaceQuest**](https://github.com/codingLaboratory/SpaceQuest) par codingLaboratory, d'après [ce tutoriel vidéo](https://youtu.be/LD2gfUKkMD0)
- Musiques : **JDSherbert – Nostalgia Music Pack**
- Effets sonores et sprites : packs libres utilisés par le projet d'origine
- Reprise, adaptation et suite du développement : **Benyelles Selmane**

## Licence

Le dépôt d'origine ne publie pas de licence explicite. Les droits sur les assets graphiques et sonores appartiennent à leurs auteurs respectifs ; ce dépôt est publié à des fins pédagogiques.
