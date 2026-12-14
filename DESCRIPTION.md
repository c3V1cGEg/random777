# Stand Still

Two brand-new digital actors go out for lunch. They can walk, run, raise an eyebrow and even hold back a laugh. Getting off their marks turns out to be the hard part.

This 66-second character animation demo pairs two Blender MPFB2 models with facial expressions, speech-synchronized mouth shapes and in-place Mixamo motion. Watch the eyebrows, the tape under their feet and the moment both try to keep a straight face.

## Tools and assets

- **Blender 5.1.2 and MPFB2** supplied the original male and female base models, clothing, hair, eyes, teeth and game skeletons, exported as glTF/GLB.
- **MPFB facial packs** supplied the ARKit-compatible expression controls and Microsoft visemes. The animation layers speech with blinks, eyebrow movements, squints, smiles and puffed cheeks.
- **Adobe Mixamo** supplied Idle, Talking, Walking, Running and Laughing. The clips were retargeted to each MPFB skeleton and played in place.
- **Godot 4.7.2 and GDScript** handled the studio, lighting, camera cuts, character animation, facial blending and frame rendering.
- **Windows Speech Synthesis and PowerShell** generated English dialogue and timed mouth cues with Microsoft Zira and David.
- **Python, NumPy and SciPy** produced the original music, movement sounds, dialogue mix and synchronized cue sheet.
- **FFmpeg** encoded the H.264 video, stereo AAC sound and optional English subtitles.

1600 x 900 | 30 fps | 1 min 6 sec
