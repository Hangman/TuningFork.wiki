TuningFork tries to be a thin wrapper around OpenAL Soft while providing some high-level and convenience features that reduce developer effort. Here is a rough overview of the core components.

| TuningFork Class    |          Description          |
|      :----:         | :---                          |
| Audio               | The main class needed for initialization. It provides general settings like setting the attenuation model, master volume and provides access to the used AudioDevice and the SoundListener. Additionally there are all methods for playing fire & forget sounds. |
| AudioDevice         | Provides access to hardware specific settings like HRTF. |
| SoundListener       | Represents the listener in the audio world (there's only one at a time). You can set the position, orientation and some more attributes to adjust the audio output. |
| SoundBuffer         | Holds a buffer with audio data that can be used by BufferedSoundSource to play a sound. |
| BufferedSoundSource | An audio source that can play fully loaded audio (not streaming). |
| StreamedSoundSource | An audio source that uses audio data that is streamed from disk. |
| PcmSoundSource      | An audio source that can be fed with raw pcm data. |
| OggLoader           | Used to load ogg files. |
| WaveLoader          | Used to load wav files. |
| FlacLoader          | Used to load flac files. |
| Mp3Loader           | Used to load mp3 files. |
| SoundEffect         | Can be attached to a SoundSource (either BufferedSoundSource or StreamedSound) to change the sound output of the source based on one of the various effects available. |
| Filter              | Provides a simple band-pass filter that can be applied to sound sources. |
| CaptureDevice       | Used to record audio from capture devices like microphones. |