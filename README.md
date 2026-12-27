# Nonverbal Sounds in Unity

Real-time recognition of nonverbal sounds (laughter, clapping, coughing, and the rest of the 521 AudioSet classes) from the microphone in Unity, using the YAMNet model on Unity Barracuda.

**Course project** · 2022 · C# · Unity · Apache-2.0 · Archived

Kept for reference and not maintained.

## Overview

[YAMNet](https://www.tensorflow.org/hub/tutorials/yamnet) is a deep network that predicts 521 audio event classes from the AudioSet corpus [1]. This project runs it inside Unity: it listens to the microphone, classifies the incoming audio, and shows the recognised sound on screen when the model is confident.

It is built on [kaiidams/YamNetUnityDemo](https://github.com/kaiidams/YamNetUnityDemo), which converts YAMNet to ONNX for Barracuda and computes the mel spectrogram in C#.

## Changes from YamNetUnityDemo

- **Shorter audio buffer:** 1 second instead of 10, for a faster response (`YamNet.cs`).
- **Confidence threshold:** the demo shows only the class name, and only when the best score is above 0.65 (`YamNetDemo.cs`).
- **Class names without quote marks:** the class map loader splits each line on commas, so quoted names such as `"Child speech, kid speaking"` showed with a stray quote. The quotes are removed from `yamnet_class_map.csv`.
- **A demo scene:** `Assets/Scenes/SampleScene.unity`.

## Getting started

### Requirements

- Unity 2020.3 (the project was made with 2020.3.20f1)
- Unity Barracuda, installed by the Package Manager from `Packages/manifest.json`
- A microphone

### Run

1. Clone the repository and open the folder in Unity Hub.
2. Open `Assets/Scenes/SampleScene.unity`.
3. Press **Play** and make a sound. The recognised class appears on screen.

## Repository structure

```
Assets/
  Scenes/SampleScene.unity        demo scene
  Scripts/YamNetDemo.cs           shows the recognised class
  YamNetUnity/
    NNModels/yamnet.onnx          YAMNet model (from YamNetUnityDemo)
    Resources/yamnet_class_map.csv   the 521 class names
    Scripts/YamNet.cs             microphone input and inference
    Scripts/MelSpectrogram.cs     mel spectrogram in C#
    Scripts/AudioFeatureBuffer.cs audio buffering
Packages/, ProjectSettings/       Unity project files
```

## Context

Developed in 2022 as a course project.

## References

1. J. F. Gemmeke, D. P. W. Ellis, D. Freedman, A. Jansen, W. Lawrence, R. C. Moore, M. Plakal and M. Ritter. Audio Set: An ontology and human-labeled dataset for audio events. *2017 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)*, pp. 776–780, 2017. [doi:10.1109/ICASSP.2017.7952261](https://doi.org/10.1109/ICASSP.2017.7952261)
2. TensorFlow. YAMNet. *tensorflow/models*, GitHub. [github.com/tensorflow/models](https://github.com/tensorflow/models/tree/master/research/audioset/yamnet)
3. K. Iida. YamNetUnityDemo: YAMNet prediction demo on Unity Barracuda. *kaiidams/YamNetUnityDemo*, GitHub. [github.com/kaiidams/YamNetUnityDemo](https://github.com/kaiidams/YamNetUnityDemo)

## License

[Apache-2.0](LICENSE) © 2022 Georgios Hadjiantonis, for the changes listed above. Based on YamNetUnityDemo, also under Apache-2.0.
