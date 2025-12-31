# Commander Keen 1-3 - Modern Port

Portage du code source original de Commander Keen (Episodes 1-3) vers les compilateurs modernes.

## Pre-requis

### Windows
- **Visual Studio 2019/2022** avec le support C/C++ (ou Build Tools for Visual Studio)
- **CMake 3.16** ou superieur
- Optionnel: **Ninja** pour des builds plus rapides

### Linux/macOS
- **GCC 9+** ou **Clang 10+**
- **CMake 3.16** ou superieur
- **SDL2** (inclus dans le projet pour Windows, a installer via package manager pour Linux/macOS)

## Structure du projet

```
release/
├── CMakeLists.txt      # Configuration CMake
├── README.md           # Ce fichier
├── build.bat           # Script de compilation Windows
├── build/              # Dossier de compilation (genere)
├── src/                # Code source du jeu
│   ├── main_sdl.c      # Point d'entree principal
│   ├── ega_emu.c       # Emulation EGA
│   ├── keyboard.c      # Gestion clavier
│   ├── sound.c         # Gestion son
│   ├── joystick.c      # Gestion joystick
│   ├── keen*_port.c    # Code du jeu porte
│   └── ...
├── include/            # Headers
│   ├── modern_keen.h   # Header principal
│   ├── ega_emu.h       # Emulation EGA
│   └── ...
├── libs/               # Dependances
│   └── SDL2/           # SDL2 2.30.10 (Windows)
│       ├── include/    # Headers SDL2
│       └── lib/        # Bibliotheques
│           ├── x64/    # 64-bit
│           └── x86/    # 32-bit
└── data/               # Fichiers de donnees du jeu (a ajouter)
```

## Compilation

### Windows (recommande)

#### Methode 1: Script automatique
```batch
build.bat
```

#### Methode 2: CMake manuel
```batch
cd build
cmake .. -G "Visual Studio 17 2022" -A x64 -DKEEN_EPISODE=1
cmake --build . --config Release
```

#### Options CMake
- `-DKEEN_EPISODE=1|2|3` : Choisir l'episode a compiler (defaut: 1)
- `-DKEEN_DEBUG=ON` : Activer le mode debug

### Linux/macOS

```bash
# Installer SDL2
# Ubuntu/Debian: sudo apt install libsdl2-dev
# macOS: brew install sdl2

mkdir build && cd build
cmake .. -DKEEN_EPISODE=1
make -j$(nproc)
```

## Executables generes

| Executable | Description |
|------------|-------------|
| `keen_sdl` | Jeu principal avec SDL2 |
| `keen_test` | Test de compilation basique |
| `sdl_test` | Test des fonctionnalites SDL2 |

## Fichiers de donnees requis

Pour jouer, vous devez placer les fichiers de donnees du jeu original dans le dossier `data/`:

### Episode 1 (Marooned on Mars)
- `EGAHEAD.CK1`
- `EGALATCH.CK1`
- `EGASPRIT.CK1`
- `SOUNDS.CK1`
- `LEVEL*.CK1` (tous les niveaux)
- `TILEINFO.CK1`

### Episode 2 (The Earth Explodes)
- `EGAHEAD.CK2`
- `EGALATCH.CK2`
- `EGASPRIT.CK2`
- `SOUNDS.CK2`
- `LEVEL*.CK2`
- `TILEINFO.CK2`

### Episode 3 (Keen Must Die!)
- `EGAHEAD.CK3`
- `EGALATCH.CK3`
- `EGASPRIT.CK3`
- `SOUNDS.CK3`
- `LEVEL*.CK3`
- `TILEINFO.CK3`

## Controles

| Touche | Action |
|--------|--------|
| Fleches | Deplacement |
| Ctrl | Sauter |
| Alt | Tirer (pogo) |
| Espace | Pogo stick |
| Echap | Menu/Pause |
| F1 | Aide |

## Historique

Ce projet est un portage du code source original de Commander Keen 1-3, initialement ecrit pour:
- **Turbo C++ 1.00**
- **Turbo Assembler 2.0**
- **DOS 16-bit**

Le portage moderne utilise:
- **C11** standard
- **SDL2** pour les graphiques, le son et les entrees
- **CMake** pour la compilation multi-plateforme

## Licence

Commander Keen est une propriete intellectuelle de id Software.
Ce portage est fourni a des fins educatives uniquement.

## Credits

- **Code original**: id Software (John Carmack, John Romero, Tom Hall, Adrian Carmack)
- **Portage moderne**: Projet communautaire

---

*Commander Keen (C) 1990-1991 id Software*
