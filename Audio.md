Sounds are added to spawnable objects using the `ObjectAudioManager.cs` script. This script should be attached to the GameObject on your spawnable that has the colliders used for detecting when a sound should be played.

<br>
The script takes three inputs:

**audioSource** - The AudioSource component on your spawnable object.

**defaultCollisionSound** - The Audio Clip that should be played when a collision occurs.

**volumeMultiplier** - The volume for the sound effect is determined by `Collision Magnitude * Volume Multiplier`. The max volume on an AudioSource is 1, but the magnitude of a collision is usually a value from 1 - 10, so your Volume Multiplier should generally be a number less than one.