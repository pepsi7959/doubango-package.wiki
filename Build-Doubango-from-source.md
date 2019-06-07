# Build Doubango

## Prerequisite

Install essential library

```
apt install libssl1.0-dev build-essential libtool automake libxml2-dev xmlstarle libogg-dev nasm cmake libsrtp-dev libspeex-dev libspeexdsp-dev yasm libvpx-dev libopus-dev libopencore-amrnb-dev libopencore-amrwb-dev libgsm1-dev asterisk-opus libx264-dev
```

## h264
```
git clone https://github.com/cisco/openh264.git
cd openh264/
git checkout v1.5.0
make ENABLE64BIT=Yes && make install
```

## g729
```
git clone https://github.com/DoubangoTelecom/g729.git
cd g729/
patch < bad_lsf.patch
./autogen.sh
./configure --enable-static --enable-shared
make && make install
```

## ffmpeg
```
git clone git://source.ffmpeg.org/ffmpeg.git
cd ffmpeg/
git checkout n1.2
./configure --extra-cflags="-fPIC" --extra-ldflags="-lpthread" --enable-pic --enable-memalign-hack --enable-pthreads --enable-shared --disable-static --disable-network --enable-pthreads --disable-ffmpeg --disable-ffplay --disable-ffserver --disable-ffprobe --enable-gpl --enable-nonfree --disable-debug
make && make install
```

## yuv
```
git clone https://chromium.googlesource.com/libyuv/libyuv
cd libyuv/
cmake .
make -j6 V=1 BUILDTYPE=Release
make install
```

## iLbc
```
cd doubango/thirdparties/scripts/ilbc/
wget http://www.ietf.org/rfc/rfc3951.txt
awk -f extract.awk rfc3951.txt
./autogen.sh
./configure
make && make install
```

## doubango
```
git clone https://github.com/DoubangoTelecom/doubango.git
cd doubango/
./autogen.sh
./configure --with-ssl --with-srtp --with-vpx --with-yuv --with-amr --with-speex --with-speexdsp --enable-speexresampler --enable-speexdenoiser --with-opus --with-gsm --with-ilbc --with-g729 --with-ffmpeg
make && make install
```

## webrtc2sip
```
git clone https://github.com/DoubangoTelecom/webrtc2sip.git
cd webrtc2sip/
./autogen.sh
make
```

