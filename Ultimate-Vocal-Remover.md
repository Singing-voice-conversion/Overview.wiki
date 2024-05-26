
## Vocal Remover Feature

The vocal remover feature is an essential part of our audio processing pipeline. When an audio file is submitted, the first step is to separate the vocals and the instrumental (MR) to ensure a perfect voice conversion. This process utilizes the **Ultimate Vocal Remover** model. We've modified the original GUI-based version of this tool to function as a CLI command for more efficient processing.

<div align="center">

![image](https://github.com/Singing-voice-conversion/Overview/assets/91870042/255aa540-c34f-4843-8892-2739c2f526c0)

*The process of ultimate vocal remover*
</div>

<br>

### Process Overview

1. **Separation of Vocals and MR**:
   - Upon receiving an audio file, the first task is to separate the vocals from the instrumental track (MR). This separation is crucial for subsequent voice conversion.
   - We use the **Ultimate Vocal Remover** model for this task. The model has been adapted to run via CLI commands for streamlined processing in our system.

2. **Voice Conversion using RVC Model**:
   - After the vocals are separated, they are passed through our RVC (Real-time Voice Conversion) model. This model performs the voice conversion, transforming the original vocals into the desired output voice.

3. **Merging Vocals with MR**:
   - Once the vocals have been converted using the RVC model, the final step is to merge the converted vocals back with the MR track. This creates a complete transformed audio track, maintaining the original instrumental while featuring the new vocals.

<br>

### Detailed Steps

#### Step 1: Separation using Ultimate Vocal Remover

- **Input**: Original audio file.
- **Process**:
  - The Ultimate Vocal Remover model processes the input file to separate the vocals from the instrumental track.
  - The model has been optimized to run as a CLI command, making it easier to integrate into our automated pipeline.
- **Output**: Separate vocal and MR tracks.

#### Step 2: Voice Conversion with RVC Model

- **Input**: Separated vocal track.
- **Process**:
  - The vocal track is fed into the RVC model.
  - The RVC model performs real-time voice conversion, transforming the original vocals to the target voice.
- **Output**: Converted vocal track.

#### Step 3: Merging Converted Vocals with MR

- **Input**: Converted vocal track and MR track.
- **Process**:
  - The converted vocal track is merged back with the original MR track.
  - This results in a final audio file that combines the original instrumental with the newly converted vocals.
- **Output**: Final transformed audio track.

<br>

### Other materials

- [🖇️ Ultimate Vocal Remover official website](https://ultimatevocalremover.com/)
- [🖇️ UVR Administrator usage](https://github.com/Singing-voice-conversion/Overview/wiki/Administrator-page#3-uvr-inference)

<br>

### Contact

For any inquiries or assistance regarding this feature, please contact us through the help channel.

---

This document provides a comprehensive overview of the vocal remover feature, detailing the steps involved in separating vocals, converting them using the RVC model, and merging them back with the instrumental track. It also clarifies the intended usage and contact information for further assistance.

