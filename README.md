[English](README.md) | [Русский](README.ru.md)

# Labirynth VR

*This is a personal portfolio page for a team project. This repository contains no code, only a description of my part of the work. The original repository: [RTU-TVP/Labirynth-VR](https://github.com/RTU-TVP/Labirynth-VR).*

- **Type:** team project, {LAB NAME}
- **My role:** VR gameplay developer (player, items, inventory, scene transitions, doors)
- **Tech stack:** Unity 2022.3.53f1 (the original project's version), C#, XR Interaction Toolkit / XR Hands, DOTween, NavMesh
- **Platform:** VR

## About the project

A VR game in which the player tries to escape a labyrinth while a monster hunts them. As the monster gets closer, the player hears a heartbeat and can run, hide in a safe zone, or fight back. To escape, the player needs to find a key card and open the exit door; an exit locator helps find the card and the door.
The player can use several items found in the labyrinth:
- Pistol: The player can shoot the pistol to stop the monster for a short time. To shoot, a magazine must be inserted into the pistol's grip.
- Magazine: When inserted into the pistol, it allows the player to shoot. Holds 6 rounds.
- Flashlight: Lights up part of the labyrinth.
- Key card: Lets the player open doors to safe zones.

## Screenshots

| ![The last corridor](img/last-corridor.png) | ![The starting room](img/start-room.png) |
|---|---|
| The last corridor | The starting room |
| ![The monster](img/monster.png) | ![Keycard location](img/keycard-room.png) |
| The monster | The keycard location |

## What I worked on

- **Player:** XR rig setup, movement, hand interaction setup.
- **Items:** adapted third-party assets (pistol, flashlight, keycard) into interactive VR objects with XR Interaction Toolkit.
- **Pistol magazines:** inserting and ejecting magazines by switching interaction layers, plus a quick-eject button on the controller.
- **Inventory:** items are stored on the player's body, and the slots are shown as a hologram on the torso.
- **Scene transitions:** scene loading with a fade, main menu, pause, quit, and the win trigger.
- **Doors (shared with teammates):** card-reader doors animated with DOTween, with indicator lights. A door stays open while the player is in the doorway.

## Retrospective

1. **Code architecture.** Parts of the implementation are overcomplicated: some logic is polled in `Update` instead of being event-driven, and components are linked through object lookups and tags. This increases coupling and makes the code harder to maintain. An event-based model and explicit references between components would make the code cleaner.
2. **Repository organization.** After several rounds of rework, the file structure and commit history in the original repository are very messy. It would have been better to agree on common conventions from the start and keep the folder structure clean.
3. **Player onboarding.** The controls are shown only in the main menu, and it is hard to remember all the actions. Introducing mechanics step by step would improve the opening of the game.

## Assets in the project

Rights to third-party materials belong to their authors.

- [Sci-Fi Construction Kit](https://assetstore.unity.com/packages/3d/environments/sci-fi/sci-fi-construction-kit-modular-159280) – Sickhead Games
- [Free Sci-Fi Office Pack](https://assetstore.unity.com/packages/3d/environments/sci-fi/free-sci-fi-office-pack-195067) – Terresquall
- [Modern Guns: Handgun](https://assetstore.unity.com/packages/3d/props/guns/modern-guns-handgun-129821) – Nokobot
- [Hospital Horror Pack](https://assetstore.unity.com/packages/3d/environments/pbr-hospital-horror-pack-free-80117) – DNK_DEV
- [Electric Torch](https://assetstore.unity.com/packages/package/224071) – Michele Marcelli
- [Blood Splatter Decal Package](https://assetstore.unity.com/packages/2d/textures-materials/blood-splatter-decal-package-7518#content) – NorSat Entertainment
- Characters and animations – Mixamo
- DOTween – Demigiant
- XR Hands, XR Interaction Toolkit – Unity Technologies

If you are an asset author and want the attribution changed or a screenshot removed, contact me via the email in my GitHub profile.