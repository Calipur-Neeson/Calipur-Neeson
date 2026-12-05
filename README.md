### Hi there 👋, my name is Hanlin Ni, you can also call me Neeson😁
#### Game programmer, developer 
<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Banner.png" width="100%" />
</p>
I'm a Game Programmer working with Unity and Godot, with a focus on gameplay programming and system development.
Currently working on inde game development.

# Social Links
<a href="https://github.com/Calipur-Neeson">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/github_icon.png" height="40">
</a>
<a href="https://www.linkedin.com/in/hanlin-ni-倪翰林-561318328/">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/linkedin_icon.svg" height="40">
</a> 

<br />
<br />

---

# Selected Work
## 🎮 Cry( ) Still

<p align="center">
    <img src="https://img.shields.io/badge/Genre-Adventure-blue" />
    <img src="https://img.shields.io/badge/Explorsion-blue" />
    <img src="https://img.shields.io/badge/3D-blue" />
    <img src="https://img.shields.io/badge/Third_Person-blue" />
    <img src="https://img.shields.io/badge/Enviromental_Puzzle-blue" />
    <img src="https://img.shields.io/badge/Stealth-blue" />
    <img src="https://img.shields.io/badge/Platformer-blue" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-Godot-478CBF" />
  <img src="https://img.shields.io/badge/Language-GDScript-355570" />
  <img src="https://img.shields.io/badge/Platform-PC-lightgrey" />
  <img src="https://img.shields.io/badge/Status-Steam--Released-success" />
</p>

<p align="center">
    <img src="https://img.shields.io/badge/Role-Lead_Programmer-green" />
    <img src="https://img.shields.io/badge/Marketing-green" />
    <img src="https://img.shields.io/badge/Steam--Publishing-green" />
</p>

### Project Overview

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/library_hero_2x.jpg" width="99%" />
</p>

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Overview1.png" width="32%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Overview2.png" width="32%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Overview3.png" width="32%" />
</p>

<table align="center">
  <tr>
    <td align="center" width="180">
      <strong>Team Size</strong><br>
      5 Members
    </td>
    <td align="center" width="180">
      <strong>Development Period</strong><br>
      3.5 Months
    </td>
    <td align="center" width="180">
      <strong>Release Date</strong><br>
      15 December 2026
    </td>
  </tr>
</table>

Cryo Still is a 3D adventure game set in frozen ruins, where heat is your most valuable resource.
Explore an ancient frozen environment, solve puzzles, avoid dangerous enemies, and find your way out before the cold takes over.

### My Contribution
- **Gameplay Programming:** Designed and implemented the core gameplay mechanics, including PlayerState, HeatSystem, SoundDetection, Enemy AI and Interaction.
- **System Pattern Development:** Developed game systems including Save/Load, SceneLoader, CutSceneManager.
- **Marketing & Promotion:** Creating promotional content for project Instagram.
- **Steam Publishing:** Configured and maintained the Steam store page, managed Steamworks settings, and handled build uploads and release preparation.

<details>
  <summary>—————— More Details about My Works ——————</summary>
<br />
<details>
  <summary>▸—— Player Controller & State Machine ——</summary>
<br />
Implemented a third-person player controller supporting various movement, including walking, running, jumping, falling, crouching, vaulting, hanging, climbing, picking, aiming and throwing.

I created a custom state machine using a base `BasePlayerState`, class with dedicated `Enter()`, `Exit()`, `PreUpdate()`, and `Update()` methods. State transitions are handled through `ChangePlayerState()` frome `Player`, while animations are controlled separately through AnimationTree parameters. This separation keeps gameplay logic independent from animation logic, making player behaviors easier to manage, extend, and maintain.

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/player1.png" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/player2.png" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/climb.gif" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/vault.gif" width="49%" />
</p>

</details>

<details>
  <summary>▸—— Heat Resource System ——</summary>
<br />
The heat resource system that gradually decreases over time and directly influences player behavior. Campfires provide heat recovery, reduce heat loss while the player is nearby, while enemies will drain your heat. 

The main challenge was managing heat depletion when multiple enemies could attack the player simultaneously. I applied encapsulation by keeping the heat value and its modification logic within `HeatSystem`. Other systems interact with the resource through the `InterveneHeat()` method instead of modifying currentHeat directly. This centralizes resource management and ensures that changes from multiple sources are handled consistently.

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Heat/heat1.gif" width="30%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Heat/heat2.gif" width="30%" />
</p>

</details>

<details>
  <summary>▸—— Interaction System ——</summary>
<br />
Interaction system that allows players to interact with environmental objects, pick up and drop items, and throw objects. The system also provides visual feedback through interaction prompts and shader-based outlines when an object is targeted.

Designed the system using inheritance, with `BaseInteractable` serving as the parent class for shared interaction behavior and `BasePickable` extending it with item-specific functionality. This structure reduces code duplication and makes it easier to create new interactable objects while reusing common functionality.

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Interaction/flowchart.png" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Interaction/pick.gif" width="49%" />
</p>

</details>

<details>
  <summary>▸—— Enemy AI & Sound Detection ——</summary>
<br />
Implemented a third-person player controller supporting various movement, including walking, running, jumping, falling, crouching, vaulting, hanging, climbing, picking, aiming and throwing.

I created a custom state machine using a base `BasePlayerState`, class with dedicated `Enter()`, `Exit()`, `PreUpdate()`, and `Update()` methods. State transitions are handled through `ChangePlayerState()` frome `Player`, while animations are controlled separately through AnimationTree parameters. This separation keeps gameplay logic independent from animation logic, making player behaviors easier to manage, extend, and maintain.

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/player1.png" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/player2.png" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/climb.gif" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/vault.gif" width="49%" />
</p>

</details>

<details>
  <summary>▸—— Game State Management ——</summary>
<br />
Implemented a third-person player controller supporting various movement, including walking, running, jumping, falling, crouching, vaulting, hanging, climbing, picking, aiming and throwing.

I created a custom state machine using a base `BasePlayerState`, class with dedicated `Enter()`, `Exit()`, `PreUpdate()`, and `Update()` methods. State transitions are handled through `ChangePlayerState()` frome `Player`, while animations are controlled separately through AnimationTree parameters. This separation keeps gameplay logic independent from animation logic, making player behaviors easier to manage, extend, and maintain.

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/player1.png" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/player2.png" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/climb.gif" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/vault.gif" width="49%" />
</p>

</details>

<details>
  <summary>▸—— Multi-thread Scene Loader ——</summary>
<br />
Implemented a third-person player controller supporting various movement, including walking, running, jumping, falling, crouching, vaulting, hanging, climbing, picking, aiming and throwing.

I created a custom state machine using a base `BasePlayerState`, class with dedicated `Enter()`, `Exit()`, `PreUpdate()`, and `Update()` methods. State transitions are handled through `ChangePlayerState()` frome `Player`, while animations are controlled separately through AnimationTree parameters. This separation keeps gameplay logic independent from animation logic, making player behaviors easier to manage, extend, and maintain.

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/player1.png" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/player2.png" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/climb.gif" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/vault.gif" width="49%" />
</p>

</details>

<details>
  <summary>▸—— CutScene Manager ——</summary>
<br />
Implemented a third-person player controller supporting various movement, including walking, running, jumping, falling, crouching, vaulting, hanging, climbing, picking, aiming and throwing.

I created a custom state machine using a base `BasePlayerState`, class with dedicated `Enter()`, `Exit()`, `PreUpdate()`, and `Update()` methods. State transitions are handled through `ChangePlayerState()` frome `Player`, while animations are controlled separately through AnimationTree parameters. This separation keeps gameplay logic independent from animation logic, making player behaviors easier to manage, extend, and maintain.

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/player1.png" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/player2.png" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/climb.gif" width="49%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Cryo%20Still/Player/vault.gif" width="49%" />
</p>

</details>

</details>

### Personal Insights

- **Beyond Programming:** This project helped me understand that game development goes far beyond writing code. Being involved in marketing, social media content creation, and Steam publishing gave me a broader perspective on how different aspects of game development connect to bring a game to players.

- **Taking Ownership:** As the team's sole programmer, I learned to take responsibility for the entire technical side of the project. From making technical decisions to solving unexpected problems and implementing gameplay systems, I became more confident in working independently and taking ownership of my work.

- **Understanding Indie Development:** Experiencing the complete journey from development to Steam release gave me a much deeper understanding of indie game development. It showed me the challenges behind bringing a game to market and strengthened my motivation to pursue my long-term goal of becoming an independent game developer.

<p align="center">
  <a href="https://store.steampowered.com/app/5571110/Cry_Still/">
    <img src="https://img.shields.io/badge/PLAY%20ON-STEAM-171A21?style=for-the-badge&logo=steam&logoColor=whit" />
  </a>
</p>

<br />
<br />

---

# Internship Experiences — Hovi (Finland)

Worked as a Game Programmer, contributing to multiple game development projects.

Key Responsibilities：
- Implemented gameplay mechanics and features.
- Developed and maintained gameplay systems.
- Integrated features into existing projects and collaborated with team members.
- Worked on visual effects and particle systems.

## 🎮 Niki's Threads & Needles
**My Contribution**
- **Particle Systems:** Created and implemented particle effects for stage visuals, enhancing the game's atmosphere and visual presentation.
- **UI Development:** Implemented interactive UI features, including a smartphone-style interface.
<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Niki's%20Threads%20%26%20Needles/Particle.gif" width="40%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Niki's%20Threads%20%26%20Needles/PhoneUI.gif" width="40%" />
</p>

## 🎮 Necroveil
**My Contribution**
- **Strafe Jump:** Implemented strafe jumping mechanics to enhance player movement and mobility.
- **Combat Feedback:** Developed combat feedback effects, including camera shake, impact visual effects, and hit-stop to make combat interactions feel more responsive and impactful.
<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Necroveil/StrafeJump.gif" width="40%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Necroveil/CombatFeedback.gif" width="40%" />
</p>

---

# Project Experiences

<details>
  <summary>—————— More Projects Experience ——————</summary>
  
## 💻🚥🚗🚚🚛 Unity DOTS Traffic Simulation

<p align="center">
    <img src="https://img.shields.io/badge/Unity-blue" />
    <img src="https://img.shields.io/badge/C%23-blue" />
    <img src="https://img.shields.io/badge/ECS-blue" />
    <img src="https://img.shields.io/badge/DOTS-blue" />
</p>

**My Contribution**
- **System Architecture:** Designed and implemented an ECS-based traffic simulation system using Unity DOTS.
- **Traffic Simulation:** Developed vehicle movement, waypoint navigation, road networks, traffic lights, and vehicle-following systems.
- **Performance Optimization:** Applied Burst Compiler and Job System to improve simulation performance.
- **Performance Testing:** Conducted experiments with different vehicle counts to evaluate frame time, CPU workload, and memory usage.

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Traffic/Picture1.png" width="33%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Traffic/Picture2.png" width="33%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Traffic/Picture3.png" width="33%" />
</p>

**Resources**
- **[🎬 YouTube Video](https://www.youtube.com/watch?v=tL8uUxcMt5k)**
- **[📄 Read My Thesis](https://www.theseus.fi/handle/11111/410456)**
- **[💻 Source Code](https://github.com/Calipur-Neeson/Unity_DOTS_Tutorial_SimpleTrafficStimulation.git)**

<br />
<br />

---

## 🎮 Raft_Mod

<p align="center">
    <img src="https://img.shields.io/badge/Engine-Unity-black" />
    <img src="https://img.shields.io/badge/Framework-BepInEx-orange" />
    <img src="https://img.shields.io/badge/Language-C%23-purple" />
    <img src="https://img.shields.io/badge/IDE-Rider-blue" />
</p>

A mod for Raft that extends the original game with additional
features and gameplay functionality.

**My Contribution**
- **Mod Development:** Reverse engineering for Raft, implement new features to existing system.

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/RaftMod/2.gif" width="40%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/RaftMod/1.gif" width="40%" />
</p>

<br />
<br />

**[🌐 Mod Page](https://www.nexusmods.com/raft/mods/134)**

---

## 🥽ᯅ🎮 Educational VR Game

<p align="center">
    <img src="https://img.shields.io/badge/Genre-VR-blue" />
    <img src="https://img.shields.io/badge/Education-blue" />
</p>
<p align="center">
    <img src="https://img.shields.io/badge/Engine-Unity-black" />
    <img src="https://img.shields.io/badge/Unity XR Interaction Toolkit-black" />
    <img src="https://img.shields.io/badge/Language-C%23-purple" />
</p>
<p align="center">
    <img src="https://img.shields.io/badge/Role-Main_Programmer-green" />
</p>

The game allows players to take on the role of a teacher, experience common classroom scenarios, and enhance their problem-solving and decision-making skills.​

**My Contribution**
- **Main Programmer:** Implemented VR gameplay features and interactions for the classroom simulation.

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/VR_Education/Media1.gif" width="40%" />
    <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/VR_Education/Media2.gif" width="40%" />
    <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/VR_Education/Media3.gif" width="80%" />
</p>

<br />
<br />

---

## 🎮 Daisy Town Disaster

<p align="center">
    <img src="https://img.shields.io/badge/Genre-Multiplayer-blue" />
    <img src="https://img.shields.io/badge/CO--OP-blue" />
    <img src="https://img.shields.io/badge/First_Person-blue" />
    <img src="https://img.shields.io/badge/Shooter-blue" />
    <img src="https://img.shields.io/badge/Bullet--Hell-blue" />
    <img src="https://img.shields.io/badge/Wild--Western-blue" />
    <img src="https://img.shields.io/badge/Cowboy-blue" />
</p>
<p align="center">
    <img src="https://img.shields.io/badge/Engine-Unity-black" />
    <img src="https://img.shields.io/badge/Language-C%23-purple" />
</p>
<p align="center">
    <img src="https://img.shields.io/badge/Role-Main_Programmer-green" />
</p>

The Lucky 4 cowboys must save Daisy Town from the evil Cassidy family's powerful mechanical contraptions. In the 3D CO-OP shooter that blends wild west action with bullet-hell battles.

**My Contribution**
- **Main Programmer:** Multiplay system and bullet hell design 

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Daisy/gif.gif" width="80%" />
</p>

**[✨ Instagram Page](https://www.instagram.com/daisytowndisaster?dlrf=dG5ldjJ2NHczbG5u)**

<br />
<br />

---

## 🎮 Necrofest

<p align="center">
    <img src="https://img.shields.io/badge/Genre-Roguelike-blue" />
    <img src="https://img.shields.io/badge/Deck--Building-blue" />
    <img src="https://img.shields.io/badge/First_Person-blue" />
    <img src="https://img.shields.io/badge/Adventure-blue" />
    <img src="https://img.shields.io/badge/Action-blue" />
    <img src="https://img.shields.io/badge/Horror-blue" />
</p>
<p align="center">
    <img src="https://img.shields.io/badge/Engine-Unity-black" />
    <img src="https://img.shields.io/badge/Language-C%23-purple" />
</p>
<p align="center">
    <img src="https://img.shields.io/badge/Role-Main_Programmer-green" />
    <img src="https://img.shields.io/badge/Engine_Implementer-green" />
</p>

Necrofest is a roguelike party where everything wants you dead, but at least you get cool weapons and questionable magical powers along the way. Slice enemies up close, shoot them from afar, or let your deck of chaotic abilities do the questionable decision-making for you.

Build ridiculous card combos, pick powers you probably shouldn’t trust, and stumble deeper into dungeons that absolutely do not meet safety regulations. Every run is different: sometimes you become an unstoppable monster, and sometimes you trip over your own spell and explode. That’s the fun!

**My Contribution**
- **Main Programmer:** Took primary responsibility for the game's programming and gameplay system implementation. Including RPG System, Card Effects and Dungeon Builder.

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Necrofest/Necrofest1.png" width="30%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Necrofest/Necrofest2.png" width="30%" />
  <br />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Necrofest/Necrofest3.png" width="30%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Necrofest/Necrofest4.png" width="30%" />
</p>

**[🎬 Gameplay Trailer](http://www.youtube.com/watch?feature=player_embedded&v=U0f2WEjFt5Q)**

**[▶ Play on itch.io](https://calipurn-neeson.itch.io/necrofest)**

<br />
<br />

---

## 🎮 Yoink

<p align="center">
    <img src="https://img.shields.io/badge/Genre-3D_Platformer-blue" />
    <img src="https://img.shields.io/badge/Third_Person-blue" />
    <img src="https://img.shields.io/badge/Puzzle-blue" />
</p>
<p align="center">
    <img src="https://img.shields.io/badge/Engine-Unity-black" />
    <img src="https://img.shields.io/badge/Language-C%23-purple" />
</p>
<p align="center">
    <img src="https://img.shields.io/badge/Role-Level_Design-green" />
</p>

A chaotic 3D bouncing adventure where gravity takes a day off and reflexes are put to the test.

Bounce through challenging obstacles, navigate unpredictable platforms, avoid deadly traps, and collect shiny items on your way to victory. Easy to pick up, but much harder to master.

**My Contribution**
- **Level Design:** Designed and built game levels, including platform layouts, obstacles, and gameplay challenges.

<p align="center">
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Yoink/Yoink1.png" width="32%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Yoink/Yoink2.png" width="32%" />
  <img src="https://github.com/Calipur-Neeson/Calipur-Neeson/blob/main/Yoink/Yoink3.png" width="32%" />
</p>

**[▶ Play on itch.io](https://calipurn-neeson.itch.io/yoink)**

</details>

