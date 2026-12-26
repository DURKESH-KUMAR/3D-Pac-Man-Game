# Maze Muncher 3D

> A 3D Pac-Man-style arcade game with NavMesh ghosts, power pellets and a local leaderboard.

Enter your name, clear the maze of dots and avoid the ghosts. Energizers frighten the ghosts for a short time so you can eat them for extra points. You start with three lives, and your score goes to the leaderboard when they run out.

## Features

- Ghosts that chase the player using Unity's NavMesh
- Frightened mode triggered by energizers
- Lives, respawning, score display and a start countdown
- Name entry on the home screen
- Local leaderboard stored in `PlayerPrefs`

## Controls

Move with **WASD** or the **arrow keys**.

## Files

- `Assets/Scripts/GameManager.cs` - game flow, lives and respawning
- `Assets/Scripts/PlayerController.cs` - player movement and collisions
- `Assets/Scripts/GhostBase.cs`, `Assets/Scripts/GhostManager.cs` - ghost chasing and frightened mode
- `Assets/Scripts/Dot.cs`, `Assets/Scripts/Energizer.cs` - collectables
- `Assets/Scripts/ScoreManager.cs`, `Assets/Scripts/LeaderboardManager.cs` - scoring and rankings
- `Assets/Scripts/HomeUIManager.cs`, `Assets/Scripts/CountdownUI.cs`, `Assets/Scripts/BackToHome.cs` - menus and countdown
- `Assets/Scenes/` - HomeScene, GameScene and LeaderboardScene

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/3D-Pac-Man-Game.git
cd 3D-Pac-Man-Game
```

1. Install Unity **6000.3.1f1** through Unity Hub.
2. In Unity Hub choose **Add project from disk** and select the project folder.
3. Open `Assets/Scenes/HomeScene.unity` and press **Play**.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
