The following file formats are supported: **wav**, **flac**, **ogg**, **mp3**, **aiff** (see the [full list](https://github.com/Hangman/TuningFork/wiki/Supported-audio-formats-and-codecs)).  
There is a loader for each format and a SoundBufferLoader that works with libGDX's AssetManager.

# Direct Loading
This loading mode will block the main thread until it's done.
## BufferedSoundSources
There's 5 loaders you can use, one for each supported file type.
```java
SoundBuffer wavSound = WaveLoader.load(Gdx.files.internal("sound.wav"));
SoundBuffer aiffSound = AiffLoader.load(Gdx.files.internal("sound.aiff"));
SoundBuffer oggSound = OggLoader.load(Gdx.files.internal("sound.ogg"));
SoundBuffer flacSound = FlacLoader.load(Gdx.files.internal("sound.flac"));
SoundBuffer mp3Sound = Mp3Loader.load(Gdx.files.internal("sound.mp3"));
```
Make sure to dispose sounds when you're done using them.
```java
wavSound.dispose();
aiffSound.dispose();
oggSound.dispose();
flacSound.dispose();
mp3Sound.dispose();
```
## StreamedSoundSources
It's a bit different for streamed sounds. There's no SoundBuffer you can put into a StreamedSoundSource like it's done with SoundBuffer and BufferedSoundSources. Instead you create a StreamedSoundSource with a FileHandle directly, so the source comes bundled with it's audio data.
```java
StreamedSoundSource wavSoundSource = new StreamedSoundSource(Gdx.files.internal("sound.wav"));
StreamedSoundSource aiffSoundSource = new StreamedSoundSource(Gdx.files.internal("sound.aiff"));
StreamedSoundSource oggSoundSource = new StreamedSoundSource(Gdx.files.internal("sound.ogg"));
StreamedSoundSource flacSoundSource = new StreamedSoundSource(Gdx.files.internal("sound.flac"));
StreamedSoundSource mp3SoundSource = new StreamedSoundSource(Gdx.files.internal("sound.mp3"));
```
A StreamedSoundSource must be disposed as well, if you don't need it anymore:
```java
wavSoundSource.dispose();
aiffSoundSource.dispose();
oggSoundSource.dispose();
flacSoundSource.dispose();
mp3SoundSource.dispose();
```
# Loading via AssetManager
In case you don't know how to use the libGDX AssetManager, please read this wiki entry first: [AssetManager](https://libgdx.com/wiki/managing-your-assets)\
Asynchronous loading is supported only for SoundBuffer as the other sources are async by nature.\
First, you need to tell the AssetManager about the loader:
```java
assetManager.setLoader(SoundBuffer.class, new SoundBufferLoader(new InternalFileHandleResolver()));
```
Afterwards, you can queue sound files for loading and retrieve SoundBuffers when the AssetManager finished loading:
```java
assetManager.load("sound.wav", SoundBuffer.class);
assetManager.load("sound.aiff", SoundBuffer.class);
assetManager.load("sound.ogg", SoundBuffer.class);
assetManager.load("sound.flac", SoundBuffer.class);
assetManager.load("sound.mp3", SoundBuffer.class);
// ...

SoundBuffer wavSound = assetManager.get("sound.wav", SoundBuffer.class);
SoundBuffer aiffSound = assetManager.get("sound.aiff", SoundBuffer.class);
SoundBuffer oggSound = assetManager.get("sound.ogg", SoundBuffer.class);
SoundBuffer flacSound = assetManager.get("sound.flac", SoundBuffer.class);
SoundBuffer mp3Sound = assetManager.get("sound.mp3", SoundBuffer.class);
```
Here's a full example: [AsyncLoadTest](https://github.com/Hangman/TuningFork/blob/master/core/src/test/java/de/pottgames/tuningfork/test/AsyncLoadTest.java)