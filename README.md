Markdown
# Standalone Launcher - User Guide

This guide provides instructions on how to launch the mixed-reality environment and utilize the interaction system for movement and object manipulation.

## 🚀 How to Launch

### For Standalone Hardware (ARM64)
To run the project on standalone Linux/ARM64 devices (such as the Raspberry Pi CM5), use the provided shell script to initialize the environment and the binary:
```bash
chmod +x standalone-launcher.sh
./standalone-launcher.sh
For Development (PC)
Open the Godot Engine v4.5.

Import the project.godot file.

Press F5 to run the main.tscn scene.

Ensure the XrSimulator is enabled in the Autoload settings for testing without a headset.

🎮 Movement & Locomotion
The project uses a synchronized PlayerBody and XROrigin3D system to ensure smooth movement without tracking drift.

Jumping
Action: Press the Action Button (typically the 'A' button or designated jump trigger) on your XR Controller.

Physics: The system applies a vertical impulse to the PlayerBody. You must be grounded to initiate a jump.

Turning
Snap Turning: Use the Right Joystick (Left/Right) to rotate your view in fixed increments.

Smooth Turning: Can be configured in the XRToolsUserSettings to provide continuous rotation.

🖐 Interactions & Hand Tracking
The project utilizes the XR_EXT_hand_tracking extension to provide joint-level data for controller-free interaction.

Grabbing Objects
How to Grab: Reach toward a "Pickable" object and close your hand (Grip gesture) or press the Grip Trigger.

Physics Alignment: Objects will snap to your hand’s XRHandSnap points for realistic positioning.

Releasing: Open your hand or release the trigger to drop the object with inherited velocity.

Poking (UI Interaction)
Index Finger Poke: The index finger is mapped via a BoneAttachment3D to a function_poke node.

Action: Move your physical index finger tip into a 3D UI element (on Collision Layer 2) to "press" buttons or interact with sliders.

Ranged Pointer
Point and Click: If an object is out of reach, use the ranged_pointer (activated by pointing your palm or finger) to select distant items.

🛠 Technical Configuration
Rendering: The project uses the Mobile Renderer for optimal performance on standalone hardware.

Physics Layers:

Layer 1: Environment / Static World.

Layer 2: Interactable Buttons and UI.
