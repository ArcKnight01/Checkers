<h1 align="center">Checkers</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
  <a href="https://www.microsoft.com/windows"><img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Windows" /></a>
  <a href="https://www.sfml-dev.org/"><img src="https://img.shields.io/badge/library-SFML-8CC445" alt="SFML" /></a>
</p>

Two-player checkers game rendered with SFML ("Aidan's Checkers Game"); Escape quits and R resets.

**Key Dependencies:** [SFML](https://www.sfml-dev.org/)

**Repository:** [github.com/ArcKnight01/Checkers](https://github.com/ArcKnight01/Checkers)

## Installation

- Windows with [Visual Studio](https://visualstudio.microsoft.com/) and the "Desktop development with C++" workload
- [SFML](https://www.sfml-dev.org/download.php); the project expects headers at `C:/Program Files/SFML/include` and the matching `lib` folder

```bash
git clone https://github.com/ArcKnight01/Checkers.git
```

## Build

Open `Checkers.sln` in Visual Studio, select a configuration (Debug/Release, x86/x64), and build with **Build > Build Solution**.

## Usage

Run from Visual Studio with **Debug > Start Without Debugging** (Ctrl+F5).

## Dependencies

- [SFML](https://www.sfml-dev.org/)

## File Structure

```text
Checkers/
├── Checkers/
│   ├── Assets/
│   │   └── arial.ttf
│   ├── board.cpp
│   ├── board.h
│   ├── Checkers.cpp
│   ├── Checkers.vcxproj
│   ├── Checkers.vcxproj.filters
│   ├── game.cpp
│   ├── game.h
│   ├── piece CPP.txt
│   ├── piece.cpp
│   ├── piece.h
│   ├── stdafx.cpp
│   ├── stdafx.h
│   └── targetver.h
├── .gitattributes
├── .gitignore
├── Checkers.sln
└── README.md
```

## Key Files

- [`Checkers.sln`](Checkers.sln): Visual Studio solution.
- [`Checkers/Checkers.cpp`](Checkers/Checkers.cpp): Program source (`main`).
- [`Checkers/board.cpp`](Checkers/board.cpp): Implementation of `board`.
- [`Checkers/board.h`](Checkers/board.h): Declarations for `board`.
- [`Checkers/game.cpp`](Checkers/game.cpp): Implementation of `game`.
- [`Checkers/game.h`](Checkers/game.h): Declarations for `game`.
- [`Checkers/piece.cpp`](Checkers/piece.cpp): Implementation of `piece`.
- [`Checkers/piece.h`](Checkers/piece.h): Declarations for `piece`.
- [`Checkers/stdafx.h`](Checkers/stdafx.h): Precompiled-header support.

## References

- Source comments credit the [iD Tech](https://www.idtech.com/) "Game Plan" SFML template/curriculum as the starting point.

## Authors and Contributors

- [ArcKnight01](https://github.com/ArcKnight01): Repository owner.
