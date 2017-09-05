Install ALSA kernel modules:

```
$ sudo modprobe soundcore 
$ sudo modprobe snd
$ sudo modprobe snd-pcm
```

Checkout:

```
$ lsmod
snd_pcm               102099  0 
snd_page_alloc         18710  1 snd_pcm
snd_timer              29482  1 snd_pcm
snd                    69322  2 snd_timer,snd_pcm
soundcore              12680  1 snd
```

Install ```alsa_my_pcm```:

```
$ sudo insmod snd_pcm_pi_i2s.ko
$ lsmod 
snd_pcm_pi_i2s         13049  0 
snd_pcm               102099  1 snd_pcm_pi_i2s
snd_page_alloc         18710  1 snd_pcm
snd_timer              29482  1 snd_pcm
snd                    69322  3 snd_timer,snd_pcm,snd_pcm_pi_i2s
soundcore              12680  1 snd
```