# System libraries

The following system packages are required, and you will be prompted by build.sh to install them if they can't be found when the build is started.

## Linux (Debian)
    cmake
    libjpeg-dev
    libgl-dev
    libsdl2-dev
    libudev-dev
    libv4l-dev
    libdc1394-dev
    libgstreamer1.0-dev
    libsqlite3-dev
    libcurl4-openssl-dev
    libssl-dev

## Linux (Fedora)
    gcc
    gcc-c++
    make
    cmake
    libjpeg-turbo-devel
    mesa-libGL-devel
    libSDL2-devel
    systemd-devel
    libv4l-devel
    libdc1394-devel
    gstreamer1-devel
    libsqlite3x-devel
    libcurl-devel
    libopenssl-devel
## Linux (Raspbian)
    build-essential
    cmake
    libjpeg-dev
    libraspberrypi-dev
    libudev-dev
    libv4l-dev
    libdc1394-22-dev
    libsqlite3-dev
    libcurl4-openssl-dev

# libjpeg
# libcurl
# OpenCV

These are the OpenCV libraries required:

    opencv_calib3d
    opencv_core
    opencv_features2d
    opencv_flann
    opencv_imgproc
    opencv_video

## Linux (Debian)
```
sudo apt-get install build-essential cmake git pkg-config
sudo apt-get install libgtk2.0-dev libavcodec-dev libavformat-dev libswscale-dev
sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-dev
git clone https://github.com/opencv/opencv
cd opencv
mkdir build-linux
cd build-linux
cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF -DBUILD_JAVA=OFF '-DCMAKE_INSTALL_RPATH="$ORIGIN/../lib"'
make
make install DESTDIR=${PWD}/installed
```
## Linux (Raspbian)
```
sudo apt-get install build-essential git cmake pkg-config
sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt-get install libxvidcore-dev libx264-dev
sudo apt-get install libgtk2.0-dev
sudo apt-get install libatlas-base-dev gfortran
git clone https://github.com/opencv/opencv.git
cd opencv
mkdir build-raspbian
cd build-raspbian
cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF -DBUILD_JAVA=OFF -DBUILD_PERF_TESTS=OFF -DBUILD_DOCS=OFF -DBUILD_EXAMPLES=OFF  '-DCMAKE_INSTALL_RPATH="$ORIGIN/../lib"'
```
## macOS
```
git clone https://github.com/opencv/opencv
cd opencv
# Build opencv2.framework into build-macos.
python ./platforms/macos/build_framework.py build-osx
```
## iOS

We use OpenCV binaries from opencv.org. Alternately, a slightly smaller static framework can be built thus:
```
git clone https://github.com/opencv/opencv
cd opencv
# Build opencv2.framework into build-ios without only the modules we require.
python ./platforms/ios/build_framework.py \
    ios \
    --without dnn \
    --without objdetect \
    --without ml \
    --without photo \
    --without stitching \
    --without videostab \
    --without cudaarithm \
    --without cudabgsegm \
    --without cudacodec \
    --without cudafeatures2d \
    --without cudafilters \
    --without cudaimgproc \
    --without cudalegacy \
    --without cudaobjdetect \
    --without cudaoptflow \
    --without cudastereo \
    --without cudawarping \
    --without cudev \
    --without viz \
    --without superres \
    --without objectdetect \
    build-ios
# Remove unwanted iOS simulator architectures from fat binary.
mv build-ios/opencv2.framework/opencv2 .
lipo opencv2 -remove i386 -remove x86_64 -output build-ios/opencv2.framework/opencv2
rm opencv2
```
## Emscripten build

```
git clone https://github.com/opencv/opencv
cd opencv
git checkout 4.x
emsdk install 3.1.38
mkdir build-emscripten && cd build-emscripten
python3 ../platforms/js/build_js.py --emscripten_dir "$EMSDK/upstream/emscripten" --threads --simd --build_wasm --build_flags="-fwasm-exceptions -mbulk-memory -mnontrapping-fptoint -msse4.2 -sWASM_BIGINT -sSUPPORT_LONGJMP=wasm" .
make install DESTDIR=install
```
