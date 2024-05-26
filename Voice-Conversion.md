## RVC Model Voice Conversion

The RVC (Retrieval Voice Conversion) model is a core component of our voice conversion pipeline, designed to transform voices for various user-specific applications. Originally based on a web-based RVC inference notebook, the model has been adapted and enhanced to meet our specific requirements, including the integration of normalizing flow techniques for improved performance.

<div align="center">

![image](https://github.com/Singing-voice-conversion/Overview/assets/91870042/1246cb45-632d-4335-819e-a1c2f9e206d4)

_Process of Retrieval Voice Converison_

</div>

<br>

### Model Enhancements

- **Code Adaptation**: The original RVC inference notebook has been modified to align with our objectives, allowing for more efficient voice conversion.
- **Normalizing Flow**: To boost performance, we have incorporated normalizing flow techniques, which help in better modeling the voice data and producing higher-quality converted voices.

<br>

### Conversion Process

The RVC model must undergo both training and inference for each user-specific request. This ensures that the voice conversion is tailored to the individual user's voice.

#### Steps in the Conversion Process:

1. **Training and Inference Request**:
   - Users can access our service through our website, where they can request voice conversion by simply clicking a button.
   - Each request initiates both the training and inference processes to ensure personalized voice conversion.

2. **Workflow**:
   - **Vocal Separation**: Using the UVR (Ultimate Vocal Remover) model, the vocals are separated from the instrumental (MR) track.
   - **Voice Conversion**: The separated vocals are then passed through the RVC model, where the voice conversion takes place.
   - **Merging**: The converted vocals are merged back with the original MR track, creating a final audio file that combines the instrumental with the newly converted vocals.

<br>

<div align="center">

![image](https://github.com/Singing-voice-conversion/Overview/assets/91870042/10b155a0-bf9d-4dac-a8f5-1c6ac993f91a)

</div>

<br>

### Process Flow

1. **Separation using UVR Model**:
   - **Input**: Original audio file.
   - **Process**: The UVR model separates the vocals from the MR track.
   - **Output**: Separate vocal and MR tracks.

2. **Voice Conversion with RVC Model**:
   - **Input**: Separated vocal track.
   - **Process**: The vocal track is fed into the RVC model, where real-time voice conversion is performed.
   - **Output**: Converted vocal track.

3. **Merging Converted Vocals with MR**:
   - **Input**: Converted vocal track and MR track.
   - **Process**: The converted vocal track is merged with the original MR track.
   - **Output**: Final transformed audio track.

<br>

### Important Considerations

- **Quality of User Voice Files**: The quality of the input voice files significantly impacts the conversion results. It is crucial to use high-quality and large datasets for training to achieve the best possible outcomes.
- **Data Volume**: Providing a large volume of high-quality voice data for training ensures more accurate and natural-sounding voice conversion.

<br>

### Usage Instructions

1. **Access the Service**:
   - Users can visit our website and navigate to the voice conversion section.
   
2. **Submit a Request**:
   - Click the button to submit a training and inference request. The system will process the request, involving both the training of the RVC model on the user's voice and the inference to convert the voice.

3. **Receive the Converted Voice**:
   - Once the process is complete, the converted voice, merged with the MR track, will be available for the user to download or listen to.

<br>

### Other materials

- [🖇️ Retrieval Voice Conversion](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI)
- [🖇️ Administrator page RVC training](https://github.com/Singing-voice-conversion/Overview/wiki/Administrator-page#4-rvc-train)
- [🖇️ Administrator page RVC inference](https://github.com/Singing-voice-conversion/Overview/wiki/Administrator-page#5-rvc-inference)
- [🖇️ Ultimate Vocal Remover wiki](https://github.com/Singing-voice-conversion/Overview/wiki/Vocal-Remover)

<br>

### Contact

For any inquiries or assistance regarding the RVC model voice conversion, please contact us through the help channel.
