A full list of supported audio formats:
| Format | Codec                     | Decoder           | Bits Per Sample | Bit Rate | Bit Format | Channels | Comment                              |
|--------|---------------------------|-------------------|-----------------|----------|------------|----------|--------------------------------------|
| wav    | PCM                       | TuningFork        | 8               | -        | ubyte      | 1 - 8    |                                      |
| wav    | PCM                       | TuningFork        | 16              | -        | short      | 1 - 8    |                                      |
| wav    | PCM                       | TuningFork        | 24              | -        | int        | 1 - 8    | Is downsampled to 16 bits per sample |
| wav    | PCM                       | TuningFork        | 32              | -        | int        | 1 - 8    | Is downsampled to 16 bits per sample |
| wav    | PCM                       | TuningFork        | 32              | -        | float      | 1 - 2    |                                      |
| wav    | PCM                       | TuningFork        | 64              | -        | float      | 1 - 2    |                                      |
| wav    | IMA ADPCM                 | TuningFork        | 4               | -        | nibble     | 1 - 2    |                                      |
| aiff   | PCM                       | TuningFork        | 8 - 16          | -        | int        | 1 - 8    |                                      |
| aiff   | PCM                       | TuningFork        | 17 - 32         | -        | int        | 1 - 8    | Is downsampled to 16 bits per sample |
| ogg    | Vorbis                    | jorbis            | -               | all      | int        | 1 - 8    |                                      |
| mp3    | MPEG-Layer-3              | javazoom.jlayer   | -               | all      | int        | 1 - 2    |                                      |
| flac   | FLAC                      | FLAC-library-Java | 8               | -        | int        | 1 - 8    |                                      |
| flac   | FLAC                      | FLAC-library-Java | 12              | -        | int        | 1 - 8    |                                      |
| flac   | FLAC                      | FLAC-library-Java | 16              | -        | int        | 1 - 8    |                                      |
| flac   | FLAC                      | FLAC-library-Java | 20              | -        | int        | 1 - 8    |                                      |
| flac   | FLAC                      | FLAC-library-Java | 24              | -        | int        | 1 - 8    |                                      |
| flac   | FLAC                      | FLAC-library-Java | 32              | -        | int        | 1 - 8    |                                      |