# Initial Bad solution
The initial idea for this mod was developed by [Yuna](https://github.com/YunaRockAndRoll), who created the first version. That early attempt adjusted only the horizontal angle of the camera, due to the use of an incorrect method:

The early versions of AimForTheCamera relied on an incorrect method that checked whether the player was performing certain animations:

<img width="541" height="511" alt="image" src="https://github.com/user-attachments/assets/eaa80af4-98a4-4a3f-acd0-66b133b4896e" />

(don’t be alarmed by the low-level code — I no longer have the original source code of the first version, so I had to decompile the script with [Sanny Builder](https://github.com/sannybuilder))

When the condition was true, the script simply used an existing command from the game’s scripting system to change the player’s Z angle.

<img width="518" height="63" alt="image" src="https://github.com/user-attachments/assets/4240e18a-30db-4bbb-96d9-4afa50e9b213" />

However, this was a poor approach — both visually and functionally. If what we really wanted was related to the state of the camera, what sense did it make to check the player’s animation?

# Correct solution
Later, I analyzed the game’s internals through reverse engineering and discovered that in Rockstar’s camera class (CCam), two key values are defined: alpha and beta, representing the vertical and horizontal camera angles. This insight made it possible to design a more accurate solution.

Versions 2.0 and 2.1 were still developed in [CLEO](https://github.com/cleolibrary/CLEO-ANDROID), with much better logic compared to the initial releases. However, they relied on an outdated INI file system (due to the limitations of CLEO Android at the time) and were not compatible with the 64-bit 2.10 version. After some time, I realized the need to completely rewrite the script in a more appropriate language: C++.

To ensure the code would run on every frame, it was necessary to hook into the function call `CCranes::UpdateCranes`. This function itself is empty, but modders frequently hook into it for this exact purpose (similar to the approach used in the [Plugin-Sdk](https://github.com/DK22Pac/plugin-sdk)). The reason is that it is consistently invoked by `CGame::Process`, which is responsible for handling many recurring game processes such as clouds, weather, text rendering, and more.
<img width="756" height="114" alt="image" src="https://github.com/user-attachments/assets/3b50843e-6beb-43a1-8ad1-30370e91d59c" />

# Final notes
The mod works by identifying the current camera mode and temporarily storing both alpha and beta values on every frame. When the player aims, stops aiming, or fires a weapon, the stored angles are reapplied, ensuring the camera maintains the expected orientation without sudden resets.

It is important to note that the mod does not completely remove all camera reorientation. Movements such as walking or running still trigger natural reorientation, as in the base game. The fix is focused specifically on the undesired reorientation that occurs when aiming, un-aiming, or shooting.

This approach solved the original problem while preserving the intended camera behavior in other situations.

This project uses [AML (AndroidModloader)](https://github.com/AndroidModLoader).
