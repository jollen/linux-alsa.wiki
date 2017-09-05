## Generating WAV files

```
$ ffmpeg -i big_buck_bunny.webm -vn -ar 44100 -ac 2 -ab 192k -f wav ar44100_ac2_ab192k.wav
```