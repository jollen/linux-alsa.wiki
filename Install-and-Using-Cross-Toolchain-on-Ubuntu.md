# Install 

```
$ sudo apt-get install libc6-armel-cross libc6-dev-armel-cross
$ sudo apt-get install binutils-arm-linux-gnueabi
$ sudo apt-get install libncurses5-dev
$ sudo apt-get install gcc-arm-linux-gnueabi
```

## alsa-lib

```
$ wget ftp://ftp.alsa-project.org/pub/lib/alsa-lib-1.1.4.1.tar.bz2
$ tar jxvf alsa-lib-1.1.4.1.tar.bz2
$ cd alsa-lib-1.1.4.1/
```

```
$ CC=arm-linux-gnueabi-gcc  ./configure --host=arm-linux --disable-python --enable-static --disable-shared --without-pthread --without-libdl --without-pcm-plugins
$ make
$ sudo make install
```

## Usage

```
$ arm-linux-gnueabi-gcc aplay.c -o aplay -lasound -static
```
