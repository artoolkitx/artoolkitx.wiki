artoolkitX supports the use of two-dimensional (2D) barcode markers. These work on the same basic principle as pictorial square markers in that they are square with a solid border, but instead of the picture in the marker interior, feature a matrix grid of black and white squares. artoolkitX treats the squares in a matrix pattern as a 2D-barcode; each unique matrix pattern being associated with an predetermined identifier.

# Barcode markers offer superior performance and reduced identification error rates

Identification of 2D barcode markers does not require the generation or loading of a pattern file. Instead the marker's ID is read directly from the barcode. This is computationally less costly than identifying a pattern-based marker.
When using pattern markers, the interior of every black square in the image captured from the camera must be compared against every known marker pattern at all four possible orientations. For a handful of markers, this computation comes at small cost, but as the number of markers in use in a single tracker rises to 20 or 100; the cost becomes significant. Additionally, pattern based markers are more likely to be confused by the tracker when there are a large number of markers (since there is a lower degree of uniqueness within the set of markers), leading to markers being misrepresented as each other.

2D barcode markers can incorporate error detection and correction (EDC) in the pattern, so that when a marker is found in the video frame, it is possible to identify *which* marker it is with a high degree of confidence. This makes 2D barcodes with EDC a very good choice for tracking when a large numbers of markers must be able to be reliably identified.

## Choosing the right barcode set.

artoolkitX supports several different barcode densities and EDC algorithms. The choice of density and EDC algorithm constrain the possible maximum number of barcodes that can be used in a given application. In general, using better EDC will result in a smaller set of barcodes being available, but lower likelihood of markers being misrecognized during tracking.

The barcode type is set via the function [arSetMatrixCodeType][arSetMatrixCodeType]

The following table sets out the available types, in order from most robust to least robust:

| Matrix code type                     | Maximum number of markers  | Number of bit errors that can be detected  | Number of bit errors that can be corrected |
| ------------------------------------ | -------------------------- | --------------------- | --------------------- |
| AR\_MATRIX\_CODE\_5x5\_BCH\_22\_7\_7 | 127                        | 6                     | 3                     |
| AR\_MATRIX\_CODE\_4x4\_BCH\_13\_5\_5 | 32                         | 4                     | 2                     |
| AR\_MATRIX\_CODE\_5x5\_22\_12\_5     | 4095                       | 4                     | 2                     |
| AR\_MATRIX\_CODE\_3x3\_HAMMING63     | 8                          | 2                     | 1                     |
| AR\_MATRIX\_CODE\_4x4\_BCH\_13\_9\_3 | 512                        | 2                     | 1                     |
| AR\_MATRIX\_CODE\_3x3\_PARITY65      | 32                         | 1                     | 0                     |
| AR\_MATRIX\_CODE\_3x3                | 64                         | 0                     | 0                     |
| AR\_MATRIX\_CODE\_4x4                | 8192                       | 0                     | 0                     |
| AR\_MATRIX\_CODE\_5x5                | 4194304                    | 0                     | 0                     |
| AR\_MATRIX\_CODE\_6x6                | 8589934592                 | 0                     | 0                     |

For example, the first row tells us that a 2D-barcode marker with a 5x5 matrix of squares yields 127 rotationally unique patterns that are associated with predetermined identifiers (IDs), and can detect up to 6 bits errors and correct 3 bit errors in the ID code.

In general, it is better to use the barcode type with the greatest possible Hamming distance, as this results in the lowest likelihood of one marker being misrecognized as a different marker.

# Generating the images of the barcode markers

An online marker generator allows complete customisation of barcode size, EDC type, and border width. It is available at http://au.gmented.com/app/marker/marker.php

Pre-generated images of some of the 2D barcode marker types are included in the artoolkitX distribution in the folder `Documentation/Square marker pattern images`.