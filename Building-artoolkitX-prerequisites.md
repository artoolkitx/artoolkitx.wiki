# libjpeg
# libcurl
# OpenCV
## iOS

    git clone https://github.com/opencv/opencv
    cd opencv
    git checkout 3.4.0
    # Build opencv2.framework into build-ios without only the modules we require.
    python ./platforms/ios/build_framework.py \
        ios \
        --dynamic \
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