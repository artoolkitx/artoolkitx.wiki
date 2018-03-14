# libjpeg
# libcurl
# OpenCV
## iOS

    # Remove iOS simulator architectures from fat binary.
    mv ios/opencv2.framework/opencv2 .
    lipo opencv2 -remove i386 -remove x86_64 -output ios/opencv2.framework/opencv2
    rm opencv2